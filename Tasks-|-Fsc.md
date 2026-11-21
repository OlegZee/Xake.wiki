# Fsc — the F# compiler task

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

`fsc { ... }` compiles F# sources into one assembly. It has the same shape as
[Csc](Tasks-%7C-Csc) and is part of [.NET tasks](Tasks-%7C-Dotnet) (`open Xake.Dotnet`).

```fsharp
target "out/app.dll" {
    do! fsc {
        src (fileset { includes "src/*.fs" })
        args ["--utf8output"]
    }
}
```

With no `targetfwk`, the target is the .NET of the SDK the build runs on (`net10.0` on SDK
10.0.x), and the SDK's own `FSharp.Core.dll` is referenced. This needs nothing but the SDK.

F# compiles sources in the order they are passed. When the order matters, list the files
explicitly rather than with a mask: `src (!!"src/Types.fs" + "src/Logic.fs" + "src/Program.fs")`.

## .NET Framework and netstandard, from any host

*Since Xake 3.5*

fsc compiles for .NET Framework on Linux and macOS as well as Windows:

```fsharp
target "out/app.exe" {
    do! fsc {
        targetfwk "net-4.6.2"
        src (fileset { includes "src/*.fs" })
        grefs ["System.dll"; "System.Core.dll"]
    }
}
```

What Xake adds by itself:

- **`FSharp.Core`.** Unless a `ref` already names an `FSharp.Core.dll`, the `FSharp.Core` NuGet
  package is referenced: version 8.0.100, or the `FSHARP_CORE_VERSION` script variable. Its
  `lib/netstandard2.0` build is used (`lib/netstandard2.1` for netstandard2.1). It is restored
  into the package folder on first use. For a .NET (`netN.0`) target the SDK's `FSharp.Core.dll`
  is used instead, unless `FSHARP_CORE_VERSION` is set.
- **A `netstandard.dll` facade** for .NET Framework targets, because the package's
  `FSharp.Core` references `netstandard 2.0.0.0`. From 4.7.1 on it is the reference assemblies'
  own `Facades/netstandard.dll`; below that, the one from the `Microsoft.NET.Build.Extensions`
  package. A `ref` that names a `netstandard.dll` replaces it.
- **The framework's references.** For .NET, every assembly of the targeting pack plus
  `--targetprofile:netcore`. For netstandard, `netstandard.dll` plus
  `--targetprofile:netstandard`. For .NET Framework, `mscorlib.dll` and the facade. `--noframework`
  is always passed.

At run time:

- fsc copies the referenced `FSharp.Core.dll` next to the output. Pass
  `args ["--nocopyfsharpcore"]` to turn that off.
- An fsc-built exe for .NET Framework **below 4.7.2** needs a `netstandard.dll` next to it.
  From 4.7.2 the runtime has one. Xake does not copy the facade (msbuild does).

## Operations

| Operation | Argument | Effect |
|---|---|---|
| `src` | `Fileset` | sources, in compile order |
| `out` | `File` | output (default: the rule's target; the record's `Out` is a `File option`) |
| `target` | `TargetType` | `Auto` (default, from the extension), `Library`, `Exe`, `WinExe`, ... |
| `targetfwk` | `string` | `net10.0`, `netstandard2.0`, `net-4.6.2`, ... (default: `NETFX-TARGET`, else the SDK's own .NET) |
| `ref` / `refif` / `refs` | `Fileset` | add / add when / replace references (`-r:`) |
| `grefs` | `string list` | framework assemblies by file name, resolved against the target framework's reference directory |
| `resources` / `resourceslist` | `ResourceFileset` | embedded resources; a `.resx` is compiled to `obj/xake/<name>/*.resources` |
| `define` | `string list` | conditional compilation symbols, one `--define:` each |
| `doc` | `File` | XML documentation file (the record's `Doc` is a `File option`) |
| `notailcalls` | — | `--tailcalls-` |
| `noframework` | — | kept for compatibility; `--noframework` is always passed |
| `fscver` | `string` | compiler version; read by the Windows registry provider only (also `FSCVER`) |
| `platform` | `TargetPlatform` | recorded, not passed to fsc |
| `args` | `string list` | extra arguments, appended last |
| `nofailonerror` | — | a compile error does not fail the build |
| `throttle` | `Resource * int` | launch the compiler under the script's own resource, in place of `FSC_JOBS` (since Xake 3.10) |
| `project` | `string` | compose from a project description, see [Project descriptions](Tasks-%7C-Project-Descriptions) (since Xake 3.9) |
| `resolve` | — | return the resolved `Fsc` instead of compiling; must be last (see [Compiler runner](Advanced-%7C-Compiler-Runner)) (since Xake 3.5) |

*A `.runtimeconfig.json` declared next to the output: since Xake 3.6.* It is written as for csc:

```fsharp
targets ["out/hw.dll"; "out/hw.runtimeconfig.json"] { do! fsc { src !!"hw.fs" } }
```

## The compiler

The compiler is the SDK's `<sdk>/FSharp/fsc.dll`, started as `dotnet fsc.dll`. The SDK is the
one a `global.json` in or above the project root selects. There is no `fscpath` and no
`toolset` for fsc, and no compiler server. `fscver`/`FSCVER` only matter for an installed
full-framework `fsc.exe` found through the Windows registry.

Arguments use fsc's own `--name:value` form on every OS. They go into a response file; paths
with spaces are handled.

## Record syntax: `Fsc.compile`

*Since Xake 3.4*

```fsharp
targets ["temp/app.dll"; "temp/app.xml"] {
    let! files = getTargetFiles()
    let appfile, xmlfile = files.[0], files.[1]
    do! Fsc.compile {
        FscSettings with
            Src = !! "temp/hello.fs"
            Out = Some appfile
            Doc = Some xmlfile
            CommandArgs = ["--utf8output"]
    }
}
```

`Fsc.compile` replaces the function `Fsc settings`: `do! Fsc settings` becomes
`do! Fsc.compile settings`. Since Xake.Dotnet 5.0 `Out` and `Doc` are `File option`
(`None` takes the rule's target, and no documentation file); `File.undefined` no longer exists.

## Notes

- Source masks ignore case on every OS (Xake 5.0); `casesensitive` in the fileset opts out.
- `define` emits one `--define:` per symbol: fsc reads `--define:A;B` as a single symbol
  named `A;B`.
- fsc creates the directory of the output, and the task creates that of `doc`.
- Compiler diagnostics are classified like csc's; see
  [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources#how-tool-output-is-logged).
