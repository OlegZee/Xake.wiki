# Dotnet frameworks — toolchain discovery

This page describes how the [.NET tasks](Tasks-%7C-Dotnet) find a compiler toolchain, which
runtimes they support, and how to switch between them.

It does **not** apply to `sh "dotnet build ..."` — shelling out to the SDK involves none of this
machinery. The discovery below exists for one purpose: compiling **.NET Framework** assemblies
by invoking a compiler directly.

## Three different things called "framework"

| | What it is | How it is chosen |
|---|---|---|
| **Host runtime** | The runtime the build script itself runs on — `dotnet fsi`, i.e. .NET 8 or newer | The `dotnet` on `PATH` |
| **Target framework** | What an assembly is compiled *against* — `net462`, `net40`, mono 4.5 | `targetfwk` on the task, or the `NETFX-TARGET` variable |
| **Toolchain** | The compiler binaries and reference assemblies actually invoked | Derived from the target framework, or overridden by `NETFX` |

The host runtime is always modern .NET. Nothing in Xake runs on the full framework any more —
full framework is only ever a compilation *target*.

## The three providers

### SDK compilers over NuGet reference assemblies — the default

This is what makes a full-framework build work on macOS or Linux with nothing installed but the
.NET SDK. Neither a Framework installation nor the Windows registry is consulted.

- **Compilers** come from the installed SDK: `csc` from `<sdk>/Roslyn/bincore`, and `fsc` from
  `<sdk>/FSharp/fsc.dll`. The latter is a managed dll and cannot be executed directly, so a
  tiny launcher script is generated in the temp directory that runs it through `dotnet`. The
  same applies to `dotnet msbuild`.
- **The SDK** is looked for in this order, taking the first directory containing an `sdk`
  subdirectory, then the highest version inside it: the directory of `DOTNET_HOST_PATH` (or of
  the current `dotnet` process), `DOTNET_ROOT`, `/usr/local/share/dotnet`, `/usr/share/dotnet`,
  `%ProgramFiles%\dotnet`. "Highest" is a numeric comparison, and a released version beats a
  preview.
- **Reference assemblies** come from the `Microsoft.NETFramework.ReferenceAssemblies.<moniker>`
  NuGet package, read from the package cache (`NUGET_PACKAGES`, or `~/.nuget/packages`). If the
  package is missing it is restored automatically through a throwaway project, so a clean
  machine needs no preparation — but the first full-framework compile needs network access.

Accepted names are anything that normalizes to one of `net20 net35 net40 net45 net451 net452
net46 net461 net462 net47 net471 net472 net48`. Normalization lowercases and strips `sdk-`,
`net-`, `net`, `-full`, dots and dashes, so `net-4.6.2`, `4.6.2`, `net462` and `sdk-net462` all
mean the same thing.

### A real .NET Framework installation, through the Windows registry

Windows only. Reads `HKLM\SOFTWARE\Microsoft\.NETFramework\InstallRoot` and maps a profile to a
framework directory:

| Profile | Version | Extra environment |
|---|---|---|
| `net-20`, `net-2.0`, `2.0` | `2.0.50727` | — |
| `net-35`, `net-3.5`, `3.5` | `3.5` | `COMPLUS_VERSION=v2.0.50727` |
| `net-40` … `4.5-full` | `4.0` | `COMPLUS_VERSION=v4.0.30319` |

`csc.exe` and `msbuild.exe` come from that directory; `fsc.exe` is located through
`HKLM\SOFTWARE\Wow6432Node\Microsoft\FSharp\<ver>\Runtime\v4.0`, trying `4.1`, `4.0`, `3.1`,
`3.0` in order unless a version is pinned with `fscver`/`FSCVER`.

### Mono

Legacy, kept as a fallback. Mono's prefix comes from `pkg-config`, or on Windows from
`HKLM\SOFTWARE\[Wow6432Node\]Novell\Mono`. The tools are `mcs` (`dmcs` below mono 3.0),
`fsharpc` and `xbuild`; assemblies are taken from `<libdir>/mono/<profile>` for profiles `2.0`,
`3.5`, `4.0` and `4.5`.

Accepted names: `mono-20`/`mono-2.0`/`2.0`, `mono-35`/`3.5`, `mono-40`/`4.0`, `mono-45`/`4.5`.

Mono requires `pkg-config` on `PATH`. On Linux `sudo apt-get install mono-complete` provides
both; on macOS `pkg-config` ships with mono but is not on `PATH` by default.

## Which provider is used

The provider is picked from the framework name and the host OS, with a fallback chain — if the
first choice fails for any reason, the second is tried and both errors are reported together:

| Condition | Provider chain |
|---|---|
| name starts with `mono-` | mono only |
| name starts with `sdk-` | SDK only |
| host is Linux or macOS | **SDK**, then mono |
| host is Windows running on mono | mono, then SDK |
| host is Windows | **registry**, then SDK |

The two prefixes are the explicit escape hatches: `mono-4.5` forces mono even where the SDK
would work, and `sdk-net462` forces the SDK path even on a Windows box with the Framework
installed.

When no framework is requested at all — no `targetfwk`, no `NETFX-TARGET`, no `NETFX`, which is
the case for a bare `msbuild` task — the profiles `4.0`, `3.5`, `3.0`, `2.0` are tried in that
order and the first that resolves wins.

Failure to resolve any provider is fatal.

## Switching

Per task, with `targetfwk` (and `cscpath` to bypass compiler discovery entirely):

```fsharp
"temp/helloworld.exe" ..> csc {
    targetfwk "net-4.6.2"
    src !!"helloworld.cs"
    grefs ["System.dll"]
}
```

Per script, with variables — see [Dotnet tasks](Tasks-%7C-Dotnet#script-variables) for the full
table:

```bash
dotnet fsi build.fsx -- -- build -d NETFX-TARGET:net-4.6.2
dotnet fsi build.fsx -- -- build -d NETFX:mono-4.5
dotnet fsi build.fsx -- -- build -d NETFX:sdk-net462
```

Relevant environment variables: `DOTNET_HOST_PATH` and `DOTNET_ROOT` (where the SDK is looked
for), `NUGET_PACKAGES` (where reference assemblies are read from and restored to).

## Support matrix

| Target | Linux / macOS | Windows |
|---|---|---|
| `csc` → net20…net48 | yes, SDK Roslyn + NuGet reference assemblies | yes, registry Framework first, SDK as fallback |
| `fsc` → net4x | **no** — see below | yes, when the Framework F# compiler is installed |
| `msbuild` | `dotnet msbuild` through a launcher | registry `msbuild.exe`, else `dotnet msbuild` |
| `resgen`, `.resx` embedded in `csc`/`fsc` | **no** — needs the full framework | yes, when Xake itself runs on net462 |
| mono profiles 2.0/3.5/4.0/4.5 | yes, with mono + `pkg-config` | yes, with mono installed |

`fsc` cannot target the full framework through the SDK because it needs a net462-compatible
`FSharp.Core`, and the SDK supplies only the netstandard2.0 one, which drags in a `netstandard`
facade the net4x reference-assembly packages do not carry.

## Troubleshooting

| Message | Cause |
|---|---|
| `the .NET SDK is not found, cannot locate the compilers` | `dotnet` is not on `PATH` and neither `DOTNET_HOST_PATH` nor `DOTNET_ROOT` points at an SDK |
| `reference assemblies for 'netXXX' are not available` | Restore of `Microsoft.NETFramework.ReferenceAssemblies.netXXX` failed — run it by hand to see why |
| `'X' is not a known .NET Framework profile` | The name did not normalize to a known moniker |
| `Failed to obtain mono framework` | `pkg-config` is missing from `PATH` |
| `error CS0518: Predefined type 'System.Object' is not defined` | `targetfwk` was not set, so no framework references were passed |

Compiler diagnostics are logged at `Warning`/`Error` and everything else at `Verbose`. Run with
`-ll Diag` (or `filelog "build.log" Verbosity.Diag`) to see the full command line, which is
traced at `Debug`.
