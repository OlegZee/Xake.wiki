# .NET tasks

`Xake.Dotnet` compiles .NET assemblies by calling the compilers directly: `csc` for C#, `fsc`
for F#, plus `satellite`, `msbuild`, `resourceset` and `resgen`. Since Xake 4.0 they are **not** part of the
`Xake` package (the engine alone): they ship in the package `Xake.Dotnet`, developed in
[OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet) together with the hermetic library
(see [Hermetic library](#hermetic-library)), so a script that uses them adds one reference:

```fsharp
#r "nuget: Xake.Dotnet, 5.0.0"

open Xake
open Xake.Dotnet
```

Out of the box the compilers target **the .NET of the SDK the build runs on** (`net10.0` on SDK
10.0.x), so a plain block needs nothing but the .NET SDK. `targetfwk` picks another target:
any `netN.0` the SDK knows, `netstandard2.0`/`2.1`, or a .NET Framework such as `net-4.6.2`.
Both `csc` and `fsc` compile for .NET Framework from Linux, macOS or Windows: the reference
assemblies are restored from NuGet on first use.

> This page describes Xake.Dotnet 5.0 (on Xake 5.0). It is the user guide; the repository above has the full reference. Before Xake 3.5 the compiler
> tasks were .NET Framework only and needed `targetfwk`. Both restrictions are gone.

## A first look

```fsharp
do xakeScript {
    command "main" { do! need ["out/hello.dll"; "out/legacy.exe"; "out/lib.dll"] }

    // C# for the SDK's own .NET; the runtimeconfig makes `dotnet out/hello.dll` start
    targets ["out/hello.dll"; "out/hello.runtimeconfig.json"] { do! csc { src !!"src/hello.cs" } }

    // C# for .NET Framework 4.6.2, on any OS
    target "out/legacy.exe" {
        do! csc {
            targetfwk "net-4.6.2"
            src !!"src/legacy.cs"
            grefs ["System.dll"]
        }
    }

    // F# library for the SDK's own .NET
    target "out/lib.dll" { do! fsc { src !!"src/lib.fs" } }
}
```

With no `out`, a compiler task writes the rule's target file.

## Pages

| Page | What it covers |
|---|---|
| [Csc](Tasks-%7C-Csc) | the C# task: every operation, record syntax `Csc.compile`, `toolset`, the runtimeconfig, `satellite` |
| [Fsc](Tasks-%7C-Fsc) | the F# task: implicit `FSharp.Core`, .NET Framework from any host, `Fsc.compile` |
| [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources) | `msbuild`, `resourceset`, `.resx` embedding, `resgen`, how tool output is logged |
| [Project descriptions](Tasks-%7C-Project-Descriptions) | `csc { project "xake.project.json" }`: sources, options and references from a JSON file |
| [Dotnet frameworks](Reference-%7C-Dotnet-Frameworks) | how the SDK, compilers and reference assemblies are found; providers; support matrix |
| [Dotnet variables](Reference-%7C-Dotnet-Variables) | every script variable the .NET tasks read, and where packages go |
| [Compiler runner](Advanced-%7C-Compiler-Runner) | `resolve`, the `Csc`/`Fsc` records, `Csc.run`/`Fsc.run` and their options |
| [Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs) | the Roslyn compiler server, `CSC_SERVER`, `CSC_JOBS`/`FSC_JOBS`, `throttle` |

## Choosing the target framework

The first one that is set wins:

1. `targetfwk` in the block;
2. the script variable `NETFX-TARGET`;
3. the .NET framework of the SDK the build runs on (the SDK a `global.json` in or above the
   project root selects).

```bash
dotnet fsi build.fsx -- -- build -d NETFX-TARGET:netstandard2.0
```

Details, including how to force a particular toolchain, are on
[Dotnet frameworks](Reference-%7C-Dotnet-Frameworks).

## `sh "dotnet build"` is still fine

None of this is needed to run the SDK yourself. `sh "dotnet build -c Release"` or
`msbuild { buildfile "My.sln" }` builds a project the usual way. The compiler tasks are for
builds that want Xake to track each assembly: one rule per output, incremental and parallel.

## Name collision: `MsbVerbosity`

`open Xake.Dotnet` brings `MsbVerbosity` into scope. Its cases `Quiet`, `Normal` and `Diag`
shadow the same-named cases of the log `Verbosity`, so after that open
`filelog "build.log" Diag` does not compile. Qualify the log level in any script that opens
both namespaces:

```fsharp
filelog "build.log" Verbosity.Diag
```

## Hermetic library

*Since Xake.Dotnet 4.0* (before that, the package `Xake.Hermetic.Dotnet` 0.x)

The package also holds `Xake.Hermetic.Dotnet` (`open Xake.Hermetic.Dotnet`): reproducible builds
from recorded **locks**. It is separate from the tasks above and is documented in the
repository; this is only a map. Its API is marked "API may change". The pages are under
[docs/hermetic](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/index.md):

- **Locks.** `Import.record` runs msbuild once and records each project's exact compiler command
  line with the hashes of everything it reads; `Lock.compile` replays it, and `csc { lock "app.json" }`
  gates a composed compile against a lock:
  [lock.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/lock.md),
  [workflows.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/workflows.md).
- **Building from locks.** `Locks.compile` and friends build every project of a recorded set,
  with `Locks.Settings` choosing roots and versions
  ([lock.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/lock.md)).
- **The version as a token** (Xake.Dotnet 4.2). `RecordOptions.VersionToken` keeps the version
  out of the lock, and `Locks.Settings.VersionSuffixes` stamps a CI suffix per build:
  [versioning.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/versioning.md).
- **Satellite assemblies** (4.3). The lock records culture resources and the build produces
  `<culture>/<Name>.resources.dll`; the standalone task is [`satellite`](Tasks-%7C-Csc#satellite).
- **WPF projects** (4.1). `Import.record` accepts projects with XAML; record them after their
  references: [workflows.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/workflows.md#wpf-projects).
- **Legacy (non-SDK) projects** (4.4). A csproj with `ToolsVersion` and no `Sdk` imports through an
  overlay targets file: [legacy-projects.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/legacy-projects.md).
- **.NET Framework reference assemblies from the package** (4.4). A `net4*` project is recorded
  against `Microsoft.NETFramework.ReferenceAssemblies` on every OS, so a lock recorded on Windows
  equals one recorded on macOS or Linux
  (`RecordOptions.NetFxReferenceAssemblies`, `NetFxReferenceAssembliesVersion`).
- **`deps.json` versions** (4.4). An application's `deps.json` takes its own and its referenced
  projects' versions from their locks (`Locks.Settings.LockOf`), not from the built file.
- **`XakeImport`** (4.4). `XakeImport=true` is a global property of every msbuild run of
  `Import.record`, so a project's own msbuild files can detect the import; `XakeImportInput` items
  declare extra inputs of a generated file.

`HERMETIC=on` (a script variable, since Xake 3.6) makes every composed `csc`/`fsc` compile name only
paths under the project root and the package folder; see
[Dotnet variables](Reference-%7C-Dotnet-Variables#hermetic).

## Breaking changes since 3.3

- `Csc settings` is now `Csc.compile settings` (3.4), and `Fsc settings` is now
  `Fsc.compile settings` (3.4).
- `CscSettingsType` gained `Toolset`, `Server`, `Project` and `Throttle`, and
  `FscSettingsType` gained `Project` and `Throttle`. Build them with `{ CscSettings with ... }`
  (`{ FscSettings with ... }`) and nothing breaks.
- Do not wrap a compile in `withResource` to limit concurrency. Since 3.10 a `need` inside it
  fails. Use `CSC_JOBS`/`FSC_JOBS` or `throttle`
  ([Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs)).
- Xake.Dotnet 4.0: the tasks read their variables only from the variable set, never from the
  environment on their own; the package folder defaults to `<project root>/.packages`; masks follow
  the Xake 4.0 pattern grammar ([Dotnet variables](Reference-%7C-Dotnet-Variables),
  [Patterns](Reference-%7C-Patterns)).
- Xake.Dotnet 5.0: it runs on Xake 5.
  - `CscSettingsType.Out`, `FscSettingsType.Out` and `FscSettingsType.Doc` are `File option`:
    `Out = Some (File.make "a.dll")`, `None` for the rule's target. `File.undefined` is gone. The
    operations `out` and `doc` still take a `File`.
  - The tools get paths from `File.getSysFileName`; `FullName` and `getTargetFullName` are
    deprecated.
  - Filesets, so the `src` masks of a block, ignore case on every OS; `casesensitive` opts out
    ([Filesets](Reference-%7C-Filesets#case)).
  - `getRuleMatch "n"` is obsolete: use `let! m = matched`, then `m["n"]` or `m?n`
    ([Rules](Reference-%7C-Rules)).
  - The log names targets relative to the project root.
  - Database 0.7: Xake 4 cannot read a database written by Xake 5.
  - Details: [What's new in 5.0](Whats-New-in-5.0).
