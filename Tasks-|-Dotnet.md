# .NET tasks

`Xake.Dotnet` compiles .NET assemblies by calling the compilers directly: `csc` for C#, `fsc`
for F#, plus `msbuild`, `resourceset` and `resgen`. Since Xake 4.0 they are **not** part of the
`Xake` package (the engine alone): they ship in the package `Xake.Dotnet`, developed in
[OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet) together with the hermetic library
(see that repository for it), so a script that uses them adds one reference:

```fsharp
#r "nuget: Xake.Dotnet, 4.0.0"

open Xake
open Xake.Dotnet
```

Out of the box the compilers target **the .NET of the SDK the build runs on** (`net10.0` on SDK
10.0.x), so a plain block needs nothing but the .NET SDK. `targetfwk` picks another target:
any `netN.0` the SDK knows, `netstandard2.0`/`2.1`, or a .NET Framework such as `net-4.6.2`.
Both `csc` and `fsc` compile for .NET Framework from Linux, macOS or Windows: the reference
assemblies are restored from NuGet on first use.

> This page describes Xake.Dotnet as of Xake 3.13; the repository above has the current text. Before 3.5 the compiler tasks were .NET Framework only and
> needed `targetfwk`. Both restrictions are gone.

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
| [Csc](Tasks-%7C-Csc) | the C# task: every operation, record syntax `Csc.compile`, `toolset`, the runtimeconfig |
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

## Breaking changes since 3.3

- `Csc settings` is now `Csc.compile settings` (3.4), and `Fsc settings` is now
  `Fsc.compile settings` (3.5).
- `CscSettingsType` gained `Toolset`, `Server`, `Project` and `Throttle`, and
  `FscSettingsType` gained `Project` and `Throttle`. Build them with `{ CscSettings with ... }`
  (`{ FscSettings with ... }`) and nothing breaks.
- Do not wrap a compile in `withResource` to limit concurrency. Since 3.10 a `need` inside it
  fails. Use `CSC_JOBS`/`FSC_JOBS` or `throttle`
  ([Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs)).
