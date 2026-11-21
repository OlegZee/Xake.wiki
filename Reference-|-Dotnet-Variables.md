# Dotnet variables

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

The script variables the [.NET tasks](Tasks-%7C-Dotnet) read. Set them in the script or on the
command line, like any [variable](Reference-%7C-Variables):

```fsharp
do xakeScript {
    var "NETFX-TARGET" "net8.0"
    var "NUGET_PACKAGES" ".nuget/packages"
    var "CSC_TOOLSET" "4.12.0"
    // ...
}
```

```bash
dotnet fsi build.fsx -- -- build -d NETFX-TARGET:net-4.6.2 -d CSC_SERVER:off
```

*Since Xake.Dotnet 4.0:* the tasks read these names only from the variable set, never from the process
environment on their own. To take one from the environment, say so in the script, for example
`var "NUGET_PACKAGES" [Env "NUGET_PACKAGES"]` or `var "CSC_JOBS" [Env "XAKE_CSC_JOBS"]`; `-d` works
as before. A switch with a bogus value (`NUGET_FETCH`, `CSC_SERVER`) now fails the target that
reads it. `varschema DotNetVars.Default` lists the names in `--help`. See
[Variables](Reference-%7C-Variables).

A task that reads a variable records it as a dependency, so changing the value rebuilds the
targets that read it. `CSC_JOBS` and `FSC_JOBS` are the exception: concurrency changes no
output.

## Framework and toolchain

| Variable | Effect |
|---|---|
| `NETFX-TARGET` | default `targetfwk` for every `csc`/`fsc` that sets none; unset, they target the SDK's own .NET |
| `NETFX` | framework whose **tools** are used, overriding the target (`sdk-net462`, `mono-4.5`); the only framework selector `msbuild` reads |
| `FSCVER` | F# compiler version for the Windows registry provider only; per task: `fscver` |

See [Dotnet frameworks](Reference-%7C-Dotnet-Frameworks) for names and providers.

## Compilers

| Variable | Effect |
|---|---|
| `CSC_TOOLSET` | `Microsoft.Net.Compilers.Toolset` version for every `csc` with no `toolset`; empty or unset: the SDK's compiler (since Xake 3.4) |
| `CSC_SERVER` | Roslyn compiler server for `csc`: `on`, `off`, or keepalive seconds; overridden by a target's `noserver`/`keepalive` (since Xake 3.4) |
| `XAKE_CSC_SERVER` | the same switch when `CSC_SERVER` is unset: `on` or `off` (also `true`/`yes`/`1`, `false`/`no`/`0`); default `on`. A build variable: the environment counts only through `var "XAKE_CSC_SERVER" [Env "XAKE_CSC_SERVER"]` |
| `CSC_JOBS` / `FSC_JOBS` | at most this many `csc` / `fsc` processes at once; `0` or unset: unlimited; not a dependency (since Xake 3.10) |

Details: [Csc](Tasks-%7C-Csc#a-pinned-compiler-toolset) and
[Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs).

## Reference packages

| Variable | Default | Effect |
|---|---|---|
| `NETCORE_REF_VERSION` | — | pins of `Microsoft.NETCore.App.Ref`, one per major.minor, e.g. `6.0.36;7.0.20` (since Xake 3.6) |
| `NETSTANDARD_LIBRARY_VERSION` | 2.0.3 | `NETStandard.Library` version for netstandard2.0 |
| `NETSTANDARD_LIBRARY_REF_VERSION` | 2.1.0 | `NETStandard.Library.Ref` version for netstandard2.1 (since Xake 3.6) |
| `NETFX_REFERENCE_ASSEMBLIES_VERSION` | 1.0.3 | `Microsoft.NETFramework.ReferenceAssemblies.*` version for .NET Framework |
| `FSHARP_CORE_VERSION` | 8.0.100 | `FSharp.Core` package fsc references; for a `netN.0` target only when set, else the SDK's own |

### `NETCORE_REF_VERSION`

*Since Xake 3.6*

Without it, a `netN.0` target compiles against the targeting pack installed with the SDK, at
the version the SDK names, and downloads the NuGet package only when no pack is installed. The
result can differ between machines with different SDKs.

With an entry for the framework's major.minor, that framework always compiles against the
NuGet package `Microsoft.NETCore.App.Ref` at exactly that version, never an installed pack:

```fsharp
var "NETCORE_REF_VERSION" "8.0.11;10.0.12"    // pins net8.0 and net10.0
```

- Entries are separated by `;`, `,` or whitespace.
- A framework without an entry follows the default rule.
- Two entries for one major.minor, or an entry that is not a three-part version, fail with a
  message naming the variable.
- A pin also makes a framework the SDK does not know usable.

## Where packages go

*`NUGET_PACKAGES` since Xake 3.6*

Xake restores a few NuGet packages itself: the reference packages above, the `toolset`
compiler and fsc's default `FSharp.Core`. They go to, and are read from, one folder:

1. the variable `NUGET_PACKAGES`, relative to the project root or absolute;
2. else `<project root>/.packages` (4.0; before, the environment variable `NUGET_PACKAGES`, then
   `~/.nuget/packages`).

```fsharp
do xakeScript {
    var "NUGET_PACKAGES" ".nuget/packages"     // a package folder of the build's own
    // ...
}
```

The `dotnet restore` Xake runs gets the folder as the environment variable, so NuGet puts the
packages there. Restores go through a generated project under `obj/xake/restore/`, so the
repository's `nuget.config` and private feeds apply.

The packages the script itself references with `#r "nuget: ..."` are restored by `dotnet fsi`
before Xake starts, so the script variable cannot reach them. Set the environment variable
`NUGET_PACKAGES` for those (and `var "NUGET_PACKAGES" [Env "NUGET_PACKAGES"]` to share the folder).

## Turning downloads off: `NUGET_FETCH`

*Since Xake 3.6*

```bash
dotnet fsi build.fsx -- -- build -d NUGET_FETCH:off
```

With `off` (also `false`, `no`, `0`) Xake downloads nothing into the package folder. A package
that is not there fails the build before the compiler runs, naming the package and version and
saying fetching is off. This suits CI with a warm cache. Any other value, or unset, leaves
fetching on.

## `HERMETIC`

*Since Xake 3.6*

```bash
dotnet fsi build.fsx -- -- build -d HERMETIC:on
```

With `on` (also `true`, `yes`, `1`; default `off`; any other value fails the target) every composed
`csc`/`fsc` compilation must name only paths under the project root and the build's package folder.
A violation fails at resolve time, one line per path, naming the variable or pin that fixes it:
`CSC_TOOLSET` for the C# compiler, `NETCORE_REF_VERSION` for every `netN.0` target,
`FSHARP_CORE_VERSION` for fsc on a `netN.0` target (the SDK's `FSharp.Core.dll` cannot be restored).
fsc's compiler is the one exception: it may come from an SDK that `global.json` pins exactly
(`rollForward: disable`). There is no environment fallback. `HERMETIC` is independent of `CI` and
`NUGET_FETCH`; `HERMETIC=on` with `NUGET_FETCH=off` and a warm package folder is the offline build.
See [hermetic-mode in the repository](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/hermetic/hermetic-mode.md).

## The schema `DotNetVars`

*Since Xake.Dotnet 4.0*

`varschema DotNetVars.Default` declares `NUGET_PACKAGES`, `NUGET_FETCH`, `HERMETIC`, `CSC_SERVER`,
`XAKE_CSC_SERVER`, `CSC_JOBS` and `FSC_JOBS`, so `--help` and the run banner list them. It is
optional. To feed one from the environment, copy and update it:

```fsharp
do xakeScript {
    varschema { DotNetVars.Default with NUGET_PACKAGES = Var.string(envVar = "NUGET_PACKAGES") |> withDefault ".packages" }
    // ...
}
```

Without `envVar` a field reads `XAKE__<NAME>`. See [Variables](Reference-%7C-Variables).

## Environment variables

| Variable | Effect |
|---|---|
| `DOTNET_HOST_PATH`, `DOTNET_ROOT` | where the SDK is looked for |

Before Xake.Dotnet 4.0 the tasks also read `NUGET_PACKAGES`, `XAKE_CSC_SERVER`, `XAKE_CSC_JOBS` and
`XAKE_FSC_JOBS` from the environment themselves. They no longer do: map them with
`var "NAME" [Env "..."]` (see above). `XAKE_CSC_SERVER` remains a script variable, as the table shows;
`XAKE_CSC_JOBS` and `XAKE_FSC_JOBS` are gone, use `CSC_JOBS`/`FSC_JOBS`.
