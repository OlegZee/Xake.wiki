# Dotnet variables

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
| `CSC_TOOLSET` | `Microsoft.Net.Compilers.Toolset` version for every `csc` with no `toolset`; empty or unset: the SDK's compiler |
| `CSC_SERVER` | Roslyn compiler server for `csc`: `on`, `off`, or keepalive seconds; overridden by a target's `noserver`/`keepalive` |
| `CSC_JOBS` / `FSC_JOBS` | at most this many `csc` / `fsc` processes at once; `0` or unset: unlimited; not a dependency |

Details: [Csc](Tasks-%7C-Csc#a-pinned-compiler-toolset) and
[Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs).

## Reference packages

| Variable | Default | Effect |
|---|---|---|
| `NETCORE_REF_VERSION` | — | pins of `Microsoft.NETCore.App.Ref`, one per major.minor, e.g. `6.0.36;7.0.20` |
| `NETSTANDARD_LIBRARY_VERSION` | 2.0.3 | `NETStandard.Library` version for netstandard2.0 |
| `NETSTANDARD_LIBRARY_REF_VERSION` | 2.1.0 | `NETStandard.Library.Ref` version for netstandard2.1 |
| `NETFX_REFERENCE_ASSEMBLIES_VERSION` | 1.0.3 | `Microsoft.NETFramework.ReferenceAssemblies.*` version for .NET Framework |
| `FSHARP_CORE_VERSION` | 8.0.100 | `FSharp.Core` package fsc references; for a `netN.0` target only when set, else the SDK's own |

### `NETCORE_REF_VERSION`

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

Xake restores a few NuGet packages itself: the reference packages above, the `toolset`
compiler and fsc's default `FSharp.Core`. They go to, and are read from, one folder:

1. the script variable `NUGET_PACKAGES`, relative to the project root or absolute;
2. else the environment variable `NUGET_PACKAGES`;
3. else `~/.nuget/packages`.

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
`NUGET_PACKAGES` for those.

## Turning downloads off: `NUGET_FETCH`

```bash
dotnet fsi build.fsx -- -- build -d NUGET_FETCH:off
```

With `off` (also `false`, `no`, `0`) Xake downloads nothing into the package folder. A package
that is not there fails the build before the compiler runs, naming the package and version and
saying fetching is off. This suits CI with a warm cache. Any other value, or unset, leaves
fetching on.

## Environment variables

| Variable | Effect |
|---|---|
| `DOTNET_HOST_PATH`, `DOTNET_ROOT` | where the SDK is looked for |
| `NUGET_PACKAGES` | the package folder, unless the script variable says otherwise |
| `XAKE_CSC_SERVER` | `0`, `false`, `no`, `off` turn the csc compiler server off for the process |
| `XAKE_CSC_JOBS`, `XAKE_FSC_JOBS` | the job limits when the script variables are not set |
