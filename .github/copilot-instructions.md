# GoogleTestAdapter — Copilot Context

## Project Overview
Legacy VS Test Adapter for Google Test. Originally built with VS 2017 (solution format 15.0.26730.16).
Currently being modernized to compile with **Visual Studio 2026 (VS 18 Insiders)**.

## Modernization Pattern Applied So Far
The following C# projects have been converted to **SDK-style** (`<Project Sdk="Microsoft.NET.Sdk">`):
- `Common` ✅ — done; outdated references replaced with `System.ServiceModel`
- `Common.Dynamic.GTA` ✅ — done
- `Common.Dynamic.TAfGT` ✅ — done
- `Core` ✅ — done

Still using old-style `ToolsVersion="12.0"` with explicit `<Compile>` items:
- `TestAdapter` ❌
- `VsPackage.GTA` ❌

## DiaResolver — Current Status: BROKEN (in progress)
Build errors: `CS0234 Microsoft.Dia does not exist`, `CS0246 IDiaDataSource/IDiaSession/IStream/etc`.

**Root cause**: Three gitignored binary files are absent on a clean clone:
1. `DiaResolver/dia2/dia2.dll` — COM interop assembly for DIA SDK (compile-time dep)
2. `DiaResolver/x86/msdia140.dll` — native x86 DIA runtime
3. `DiaResolver/x64/msdia140.dll` — native x64 DIA runtime

**How they are produced**:
- `dia2.dll`: run `DiaResolver/dia2/compile_typelib.ps1` in a VS Developer Command Prompt — runs `midl` on `$(VSINSTALLDIR)\DIA SDK\idl\dia2.idl`, then `tlbimp`
- `msdia140.dll`: copy from `$(VSINSTALLDIR)\Common7\IDE\Extensions\julayeqk.r5q\x86\` and `\x64\` (confirmed present in VS 18 Insiders)

**Decision**: Keep DIA-based implementation as-is (DIA is still the right API for C++ PDB enumeration; Microsoft.DiaSymReader is not a drop-in). Modernize build mechanics to auto-generate these files.

**Agreed fix plan**:
1. Add `<Target Name="GenerateDia2Interop" BeforeTargets="ResolveAssemblyReferences" Condition="!Exists(...)">` in `DiaResolver.csproj` to auto-run midl+tlbimp
2. Add `<Target Name="CopyMsdia140" BeforeTargets="Build">` to copy native DLLs from VS install
3. Fix `DiaFactory.cs`: replace deprecated `Assembly.GetExecutingAssembly().CodeBase` + `UriBuilder` with `Path.GetDirectoryName(Assembly.GetExecutingAssembly().Location)`

**VS 18 Insiders msdia140.dll locations** (confirmed on this machine):
- x86: `C:\Program Files\Microsoft Visual Studio\18\Insiders\Common7\IDE\Extensions\julayeqk.r5q\x86\msdia140.dll`
- x64: `C:\Program Files\Microsoft Visual Studio\18\Insiders\Common7\IDE\Extensions\julayeqk.r5q\x64\msdia140.dll`

## Key Project Facts
- All modernized projects target `net48`, `GenerateAssemblyInfo=false` (manual `Properties/AssemblyInfo.cs`)
- Assembly signing: `RealSign != 'True'` → copies `Keys/Key_Debug.snk` → `Key.snk` via PreBuildEvent
- `dia2.dll` uses `EmbedInteropTypes=True` so it is not needed at runtime
- `NuGet.config` present at repo root; `packages.config` only in old-style projects
- NU1900 NuGet vulnerability-feed warnings are network-only noise, not build blockers
