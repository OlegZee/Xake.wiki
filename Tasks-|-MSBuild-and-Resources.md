# MSBuild and resources

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

The `msbuild`, `resourceset` and `resgen` tasks, and how Xake logs the output of the .NET
tools. Part of [.NET tasks](Tasks-%7C-Dotnet) (`open Xake.Dotnet`).

## msbuild

Builds a project or a solution:

```fsharp
command "build" {
    do! msbuild {
        buildfile "MySolution.sln"
        target "Rebuild"
        prop ("Configuration", "Release")
        maxcpu 0            // one process per processor
        verbosity Minimal
    }
}
```

| Operation | Argument | Effect |
|---|---|---|
| `buildfile` | `string` | project or solution file |
| `target` | `string` | add a target (`/t:`) |
| `targets` | `string list` | set the whole target list |
| `prop` | `string * string` | add a property (`/property:`) |
| `props` | `(string * string) list` | add several properties |
| `maxcpu` | `int` | `/m:<n>`; `0` means one process per processor (`/m`) |
| `toolsversion` | `string` | `/toolsversion:` |
| `verbosity` | `MsbVerbosity` | `Quiet`, `Minimal`, `Normal` (default), `Detailed`, `Diag` |
| `rspfile` | `string` | insert settings from a response file (`@file`) |
| `nofailonerror` | — | a non-zero exit code does not fail the build |

- The tool is `dotnet msbuild` from the SDK, or on Windows an `msbuild.exe` found through the
  registry. The `NETFX` script variable is the only framework selector `msbuild` reads; it has
  no `targetfwk`. See [Dotnet frameworks](Reference-%7C-Dotnet-Frameworks).
- A build file or property value with a space is quoted for you, unless you quoted it yourself.
- When the build runs under a parent that set `MSBuildSDKsPath`, `MSBuildExtensionsPath` or `MSBUILD_EXE_PATH` (for example `dotnet test` on another SDK), the `msbuild` child gets them pointing at its own SDK (since Xake.Dotnet 4.4).
- Build file paths reach the tool in the OS form (`File.getSysFileName`); the log shows targets relative to the project root (Xake 5.0).
- `verbosity` takes `MsbVerbosity`, not the log level. Its cases shadow `Quiet`, `Normal` and
  `Diag` of the log `Verbosity`; see the
  [name collision note](Tasks-%7C-Dotnet#name-collision-msbverbosity).
- `msbuild` is a recipe like any other. Xake does not know which files msbuild reads or writes,
  so use it in a phony rule, or declare the dependencies yourself.

## How tool output is logged

*Since Xake 3.13*

`msbuild`, `csc`, `fsc` and the `dotnet restore` Xake runs for reference packs all classify
each line of tool output:

| Line | Log level |
|---|---|
| `a.cs(1,1): error CS0103: ...` (positioned) | `Error` |
| `error FS0084: ...`, `error NU1301: ...` (no position) | `Error` |
| `MSBUILD : error MSB1001: ...`, `/p/a.csproj : error NU1101: ...` (msbuild's origin shape) | `Error` |
| `a.cs(1,1): warning CS0168: ...`, `warning FS0064: ...` (compiler warnings) | `Warning` |
| `/p/a.csproj : warning NU1603: ...`, `warning NU1701: ...` (msbuild and NuGet warnings) | `Info` |
| anything else | `Verbose` |

- An identical warning line is logged once per tool run. A large solution repeats the same
  NuGet and SDK warnings for every project; they appear once.
- A failed run fails the build with the first 5 distinct errors in the message, then
  `+N more, see the log`:

  ```
  Exiting due to FailOnError set on 'MySolution.sln'
    /p/a.csproj : error NU1101: Unable to find package Foo. No packages exist with this id ...
    MSBUILD : error MSB1009: Project file does not exist.
  ```

- At the default console level (`Normal`) only errors show. Warnings show with `-ll Loud`,
  msbuild/NuGet warnings with `-ll Chatty`. The default `build.log` is written at `Chatty`, so
  it has both.
- To see every line and the full command line, run with `-ll Diag`, or set
  `filelog "build.log" Verbosity.Diag`.

Before 3.13, msbuild's own errors were logged at `Verbose`, so a failing `msbuild` looked
silent at the default verbosity.

## resourceset

`resourceset` describes embedded resources and how they are named:

```fsharp
let strings = resourceset {
    prefix "Sample.Application"
    dynamic true        // derive the rest of the name from the file location
    files (fileset { includes "**/*.resx" })
}

target "app.dll" { do! csc { src !!"src/*.cs"; resources strings } }
```

| Operation | Effect |
|---|---|
| `prefix "Ns"` | resource name prefix |
| `dynamic true` | add the file's folder to the name (default `true`) |
| `files fileset` | the files |
| `basedir`, `includes`, `excludes` | the same as on a fileset |

Pass it to `csc`/`fsc` with `resources`, or several with `resourceslist`.

## Embedded `.resx` on any host

*Since Xake 3.8*

A `.resx` among the resources of `csc` or `fsc` is compiled to a `.resources` file first, at
`obj/xake/<assembly name>/<manifest name>`, and that file is embedded. This works on every OS: Xake has its own resx compiler and does not need `System.Windows.Forms`.

- The output is what the .NET SDK's `GenerateResource` writes, byte for byte. Strings, typed
  values, `ResXNullRef`, `ResXFileRef` and base64 payloads are all supported.
- A resx of strings compiles to the classic format. Anything else makes it the preserialized
  format, and the assembly then needs `System.Resources.Extensions` at run time (part of
  .NET 5+, a package on .NET Framework).
- A `.restext` file is compiled the same way (since Xake.Dotnet 4.3), as msbuild's `GenerateResource` does.
- The resx is a dependency of the target, so editing it rebuilds the assembly. The
  `.resources` file is rewritten only when its bytes change.

## resgen

`resgen` compiles resx files to standalone `.resources` files:

```fsharp
command "resources" { do! resgen { resources strings; targetdir "out" } }
```

| Operation | Effect |
|---|---|
| `resources` / `resourceslist` | resource sets to compile |
| `targetdir "dir"` | where the `.resources` files go (default: the current directory) |
| `nosourcepath` | do not resolve relative paths inside a resx against the resx's folder (full framework only) |

Under `dotnet fsi` it uses the same resx compiler as the embedded resources above. When the
script itself runs on .NET Framework, it uses `ResXResourceReader`. These are .NET
*resource files*; for limiting how many rules run at once, see
[Resources](Reference-%7C-Resources).
