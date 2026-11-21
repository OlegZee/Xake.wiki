# Csc — the C# compiler task

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

`csc { ... }` compiles C# sources into one assembly. It is part of
[.NET tasks](Tasks-%7C-Dotnet) (`open Xake.Dotnet`).

```fsharp
target "out/hello.dll" { do! csc { src !!"src/hello.cs" } }
```

With no `out`, the output is the rule's target. With no `targetfwk`, the target is the .NET
of the SDK the build runs on (`net10.0` on SDK 10.0.x), compiled against the SDK's own
targeting pack: nothing else is needed.

## Running the result: `runtimeconfig.json`

*Since Xake 3.6*

csc writes only the assembly. `dotnet out/hello.dll` also needs
`out/hello.runtimeconfig.json`. Xake writes it when, and only when, the rule declares it as a
target next to the output:

```fsharp
targets ["out/hello.dll"; "out/hello.runtimeconfig.json"] { do! csc { src !!"src/hello.cs" } }
```

The content is what `dotnet build` writes by default. Declaring it makes the compilation an
executable (`target Auto` with a `.dll` output included). It fails for a library target, for a
`netstandard` or .NET Framework target, and for a name that does not match the output. A
single-target rule writes none.

## Other target frameworks

```fsharp
// .NET Framework, on any OS: reference assemblies come from NuGet
target "out/legacy.exe" {
    do! csc {
        targetfwk "net-4.6.2"
        src !!"src/legacy.cs"
        grefs ["System.dll"; "System.Core.dll"]
        define ["TRACE"]
    }
}

// netstandard
target "out/netstandard2.0/Lib.dll" {
    do! csc {
        targetfwk "netstandard2.0"
        src !!"src/lib/*.cs"
        grefs ["netstandard.dll"]
    }
}
```

- For a .NET target (`net8.0`, `net10.0`, ...) the whole targeting pack is referenced, as
  `dotnet build` does. `grefs` is not needed.
- For netstandard and .NET Framework, only `mscorlib.dll` is referenced; add the rest by file
  name with `grefs`. A netstandard compile needs `grefs ["netstandard.dll"]`.
- On Windows a .NET Framework installation found through the registry is preferred for
  .NET Framework targets. Everywhere else, and as a fallback, the SDK's compiler compiles
  against the `Microsoft.NETFramework.ReferenceAssemblies` package.

Where each reference set comes from, and how to force a toolchain, is on
[Dotnet frameworks](Reference-%7C-Dotnet-Frameworks). `NETFX-TARGET` sets the default for the
whole script.

## Operations

| Operation | Argument | Effect |
|---|---|---|
| `src` | `Fileset` | source files (masks ignore case on every OS, Xake 5.0; `casesensitive` in the fileset opts out) |
| `out` | `File` | output file (default: the rule's target; the record's `Out` is a `File option`) |
| `target` | `TargetType` | `Auto` (default, from the output's extension), `Exe`, `Library`, `WinExe`, `Module`, `AppContainerExe`, `WinmdObj` |
| `platform` | `TargetPlatform` | `AnyCpu` (default), `AnyCpu32Preferred`, `X64`, `X86`, `ARM`, `Itanium` |
| `targetfwk` | `string` | framework to compile against: `net10.0`, `netstandard2.0`, `net-4.6.2`, ... (default: `NETFX-TARGET`, else the SDK's own .NET) |
| `ref` | `Fileset` | add references from files |
| `refif` | `bool * Fileset` | add references when the condition holds |
| `refs` | `Fileset` | replace the references |
| `grefs` | `string list` | framework assemblies by file name (`["System.dll"]`), resolved against the target framework's reference directory |
| `resources` / `resourceslist` | `ResourceFileset` / list | embedded resources; a `.resx` or `.restext` is compiled first (`.restext` since Xake.Dotnet 4.3; see [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources)) |
| `define` | `string list` | conditional compilation symbols |
| `unsafe` | `bool` | allow unsafe code |
| `args` | `string list` | extra compiler arguments, appended last |
| `nofailonerror` | — | a compile error does not fail the build |
| `cscpath` | `string` | run this compiler instead of the one discovered; overrides `toolset` |
| `toolset` | `string` (version) | take the compiler from the `Microsoft.Net.Compilers.Toolset` package of that version (below) (since Xake 3.4) |
| `noserver` | — | compile in a fresh process, not through the compiler server (since Xake 3.4) |
| `keepalive` | `int` (seconds) | idle time after which a compiler server this build starts exits (since Xake 3.4) |
| `throttle` | `Resource * int` | launch the compiler under the script's own resource, in place of `CSC_JOBS` (since Xake 3.10) |
| `project` | `string` | compose from a project description, see [Project descriptions](Tasks-%7C-Project-Descriptions) (since Xake 3.9) |
| `resolve` | — | return the resolved compilation instead of compiling; must be last (see [Compiler runner](Advanced-%7C-Compiler-Runner)) (since Xake 3.4) |

`noserver`, `keepalive` and `throttle` are covered on
[Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs).

`lock`, `config` and `packages` are not in the table: they come from the hermetic assembly
(`open Xake.Hermetic.Dotnet`), see [Hermetic library](Tasks-%7C-Dotnet#hermetic-library).

## A pinned compiler: `toolset`

*Since Xake 3.4*

By default the compiler is the SDK's own `csc.dll` (the SDK `global.json` selects, else the
newest installed). `toolset` takes it from the `Microsoft.Net.Compilers.Toolset` NuGet package
instead, restored into the package folder on first use:

```fsharp
target "temp/helloworld.exe" {
    do! csc {
        toolset "4.11.0"
        targetfwk "net-4.6.2"
        src !!"helloworld.cs"
        grefs ["System.dll"]
    }
}
```

The script variable `CSC_TOOLSET` does the same for every `csc` that names no `toolset`, so the
compiler version no longer depends on which SDK a machine has:

```fsharp
do xakeScript {
    var "CSC_TOOLSET" "4.12.0"
    // ...
}
```

Precedence: `cscpath`, then the block's `toolset`, then `CSC_TOOLSET`, then the SDK's
compiler. An empty `CSC_TOOLSET` counts as unset. Changing it rebuilds the targets that read
it. `toolset` replaces only the compiler; references and defines still come from the target
framework.

## Record syntax: `Csc.compile`

*Since Xake 3.4*

`Csc.compile` takes a `CscSettingsType` and returns the recipe that compiles. It is what
`csc { ... }` itself runs. `CscSettings` holds the defaults:

```fsharp
target "hw.exe" {
    do! Csc.compile { CscSettings with Src = !! "hw.cs" }
}
```

It replaces the 3.3 function `Csc settings`: `do! Csc settings` becomes
`do! Csc.compile settings`.

Since Xake.Dotnet 5.0 `Out` is a `File option`: `{ CscSettings with Out = Some (File.make "a.dll") }`,
and `None` (the default) takes the rule's target. `File.undefined` no longer exists.

## satellite

*Since Xake.Dotnet 4.3*

`satellite { }` builds a satellite assembly, `<culture>/<Asm>.resources.dll`, for an already built
main assembly (the `template`), with no project and no lock. The rule's target is the output and
its folder is the culture:

```fsharp
open Xake.Typed
type SatelliteG = { cfg: string; fwk: string; name: string; culture: string; asm: string }
let Satellite = Target<SatelliteG> "out/(cfg:*)/(fwk:*)/(name:*)/(culture:*)/(asm:*).resources.dll"

Satellite.Rule (fun m ->
    satellite {
        template $"out/{m.cfg}/{m.fwk}/{m.name}/{m.name}.dll"   // version, attributes, public key, framework
        keyfile "key.snk"                                       // or publicsign / delaysign; none for an unsigned template
        resources (resourceset { prefix "Lib"; basedir $"translations/{m.culture}"; includes "**/*.resx" })
    })
```

- The version, attributes, public key, target framework and the neutral resources' names are read
  from the template's metadata, so a satellite matches the main assembly on every OS. The template
  is a dependency; it need not be built by this script.
- `.resx` and `.restext` files are compiled, any other file is embedded as it is. The culture
  suffix of a file name is replaced by the target's culture (`Strings.ja.resx` in `ja/` becomes
  `Lib.Strings.ja.resources`).
- Checks: the culture's spelling (`zh-CN`), the public key token against the template's, and each
  `X.<culture>.resources` against its `X.resources` (a warning, or a failure with
  `neutralcheck NeutralCheck.Fail`).
- Other operations: `attribute name value` (replaces a read attribute), `targetfwk` (checked against
  the template's), `args`, `failonerror false`.

Which cultures to build is the script's: it `need`s the targets. Full reference:
[tasks.md](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/tasks.md#satellite). For satellites
from a recorded lock see [Hermetic library](Tasks-%7C-Dotnet#hermetic-library).

## Notes

- The output directory is created before compiling.
- The compiler and every other tool receive paths in the OS form (`File.getSysFileName`), as before; the log names targets relative to the project root (Xake 5.0).
- Every file the command line names (sources, references, resources, the framework's own
  references) becomes a dependency of the target.
- The arguments go into a response file. Paths with spaces, including an SDK under
  `C:\Program Files\dotnet`, are quoted by Xake (since Xake 3.11).
- Compiler errors and warnings are logged at `Error` and `Warning`. A failed compile repeats
  its first errors in the failure message. See
  [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources#how-tool-output-is-logged).
- Samples: `samples/gettingstarted.fsx`, `samples/fullframework.fsx`, `samples/toolset.fsx`.
