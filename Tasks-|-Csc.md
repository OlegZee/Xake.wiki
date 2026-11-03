# Csc — the C# compiler task

> **Xake.Dotnet.** From Xake 4.0 these tasks are not in the `Xake` package. They ship in the package `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 4.0.0"`; its repository is the home of their documentation. This page is kept for the 3.x behaviour and may be behind it.

`csc { ... }` compiles C# sources into one assembly. It is part of
[.NET tasks](Tasks-%7C-Dotnet) (`open Xake.Dotnet`).

```fsharp
target "out/hello.dll" { do! csc { src !!"src/hello.cs" } }
```

With no `out`, the output is the rule's target. With no `targetfwk`, the target is the .NET
of the SDK the build runs on (`net10.0` on SDK 10.0.x), compiled against the SDK's own
targeting pack: nothing else is needed.

## Running the result: `runtimeconfig.json`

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
| `src` | `Fileset` | source files |
| `out` | `File` | output file (default: the rule's target) |
| `target` | `TargetType` | `Auto` (default, from the output's extension), `Exe`, `Library`, `WinExe`, `Module`, `AppContainerExe`, `WinmdObj` |
| `platform` | `TargetPlatform` | `AnyCpu` (default), `AnyCpu32Preferred`, `X64`, `X86`, `ARM`, `Itanium` |
| `targetfwk` | `string` | framework to compile against: `net10.0`, `netstandard2.0`, `net-4.6.2`, ... (default: `NETFX-TARGET`, else the SDK's own .NET) |
| `ref` | `Fileset` | add references from files |
| `refif` | `bool * Fileset` | add references when the condition holds |
| `refs` | `Fileset` | replace the references |
| `grefs` | `string list` | framework assemblies by file name (`["System.dll"]`), resolved against the target framework's reference directory |
| `resources` / `resourceslist` | `ResourceFileset` / list | embedded resources; a `.resx` is compiled first (see [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources)) |
| `define` | `string list` | conditional compilation symbols |
| `unsafe` | `bool` | allow unsafe code |
| `args` | `string list` | extra compiler arguments, appended last |
| `nofailonerror` | — | a compile error does not fail the build |
| `cscpath` | `string` | run this compiler instead of the one discovered; overrides `toolset` |
| `toolset` | `string` (version) | take the compiler from the `Microsoft.Net.Compilers.Toolset` package of that version (below) |
| `noserver` | — | compile in a fresh process, not through the compiler server |
| `keepalive` | `int` (seconds) | idle time after which a compiler server this build starts exits |
| `throttle` | `Resource * int` | launch the compiler under the script's own resource, in place of `CSC_JOBS` |
| `project` | `string` | compose from a project description, see [Project descriptions](Tasks-%7C-Project-Descriptions) |
| `resolve` | — | return the resolved compilation instead of compiling; must be last (see [Compiler runner](Advanced-%7C-Compiler-Runner)) |

`noserver`, `keepalive` and `throttle` are covered on
[Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs).

## A pinned compiler: `toolset`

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

`Csc.compile` takes a `CscSettingsType` and returns the recipe that compiles. It is what
`csc { ... }` itself runs. `CscSettings` holds the defaults:

```fsharp
target "hw.exe" {
    do! Csc.compile { CscSettings with Src = !! "hw.cs" }
}
```

It replaces the 3.3 function `Csc settings`: `do! Csc settings` becomes
`do! Csc.compile settings`.

## Notes

- The output directory is created before compiling.
- Every file the command line names (sources, references, resources, the framework's own
  references) becomes a dependency of the target.
- The arguments go into a response file. Paths with spaces, including an SDK under
  `C:\Program Files\dotnet`, are quoted by Xake.
- Compiler errors and warnings are logged at `Error` and `Warning`. A failed compile repeats
  its first errors in the failure message. See
  [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources#how-tool-output-is-logged).
- Samples: `samples/gettingstarted.fsx`, `samples/fullframework.fsx`, `samples/toolset.fsx`.
