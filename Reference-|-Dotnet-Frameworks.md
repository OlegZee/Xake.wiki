# Dotnet frameworks — toolchain discovery

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

How the [.NET tasks](Tasks-%7C-Dotnet) find the .NET SDK, the compilers and the reference
assemblies, which targets work on which OS, and how to switch. None of this applies to
`sh "dotnet build ..."`, which runs the SDK the usual way.

## Three things called "framework"

| | What it is | How it is chosen |
|---|---|---|
| **Host runtime** | the runtime the build script runs on: `dotnet fsi`, .NET 8 or newer | the `dotnet` on `PATH`, constrained by `global.json` |
| **Target framework** | what an assembly is compiled against: `net10.0`, `netstandard2.0`, `net462`, mono 4.5, ... | `targetfwk`, else `NETFX-TARGET`, else the SDK's own .NET |
| **Toolchain** | the compiler binaries and reference assemblies actually used | derived from the target framework, or forced with `NETFX` |

The host is always modern .NET. .NET Framework and mono are only ever compilation targets.

## The default target framework

*Since Xake 3.5*

With no `targetfwk` in the block and no `NETFX-TARGET` variable, `csc` and `fsc` target the
.NET of the SDK the build runs on: `net10.0` when `dotnet --version` in the project root prints
10.0.x. It comes from the SDK's own `Microsoft.NETCoreSdk.BundledVersions.props`, so a
`global.json` that selects SDK 8 gives `net8.0`. Only when no SDK can be found does a compile
fail asking for a target framework.

## Accepted names

| Kind | Names |
|---|---|
| .NET | `net5.0` and later, as far as the SDK knows them: `net6.0`, `net8.0`, `net10.0`; also `sdk-net10.0`. A platform moniker such as `net8.0-windows` compiles against its base framework's pack (since Xake 3.8) |
| netstandard | `netstandard2.0`, `netstandard2.1` |
| .NET Framework | `net20 net35 net40 net45 net451 net452 net46 net461 net462 net47 net471 net472 net48`, in many spellings: `net-4.6.2`, `4.6.2`, `net462` and `sdk-net462` are the same |
| mono | `mono-20`, `mono-35`, `mono-40`, `mono-45` (also `mono-4.5`, ...) |

.NET Framework names are normalized: lowercased, with `sdk-`, `net-`, `net`, `-full`, dots and
dashes stripped. So `4.5-full`, `4.5` and `net-4.5` all mean `net45`. .NET and netstandard
names take no abbreviation beyond the `sdk-` prefix.

## Providers

### The .NET SDK (the default)

Compilers from the installed SDK, reference assemblies from targeting packs or NuGet. Neither
a .NET Framework installation nor the Windows registry is consulted. This is what makes a
.NET Framework build work on Linux and macOS with only the SDK installed.

**Where the SDK is found.** The first directory with an `sdk` subdirectory, in this order:

1. the directory of `DOTNET_HOST_PATH`, or of the running `dotnet` process;
2. `DOTNET_ROOT`;
3. `/usr/local/share/dotnet`;
4. `/usr/share/dotnet`;
5. `%ProgramFiles%\dotnet`.

Inside it, the SDK is the one `dotnet --version` reports in the project root, so a
`global.json` in the project root or above it applies, `rollForward` included (since Xake 3.4). With no
`global.json` that is the newest SDK. If the pinned SDK is not installed, the newest one is
used and a warning names the version `global.json` asked for. The probe runs once per project
root per process.

**Compilers.** `csc` is `<sdk>/Roslyn/bincore/csc.dll`, unless `toolset`/`CSC_TOOLSET` picks a
NuGet compiler. `fsc` is `<sdk>/FSharp/fsc.dll`. Both run through `dotnet`. `msbuild` is
`dotnet msbuild`.

**Reference assemblies.** Each target has its own source. All NuGet packages are read from the
build's package folder (see [Dotnet variables](Reference-%7C-Dotnet-Variables#where-packages-go))
and restored there on first use:

| Target | Reference assemblies | Version |
|---|---|---|
| `net5.0` and later | the targeting pack installed with the SDK, `<dotnet>/packs/Microsoft.NETCore.App.Ref/<v>/ref/<tfm>`; when none is installed, the NuGet package `Microsoft.NETCore.App.Ref` | the version the SDK names for that framework; `NETCORE_REF_VERSION` pins it to a NuGet version (since Xake 3.6) |
| `netstandard2.0` | NuGet `NETStandard.Library`, `build/netstandard2.0/ref` | 2.0.3, or `NETSTANDARD_LIBRARY_VERSION` |
| `netstandard2.1` | NuGet `NETStandard.Library.Ref`, `ref/netstandard2.1` | 2.1.0, or `NETSTANDARD_LIBRARY_REF_VERSION` (since Xake 3.6) |
| .NET Framework | NuGet `Microsoft.NETFramework.ReferenceAssemblies.<moniker>`, `build/.NETFramework/<v>` and its `Facades` | 1.0.3, or `NETFX_REFERENCE_ASSEMBLIES_VERSION` |

- Versions are exact. Another version that happens to be in the package folder is not used.
- For a .NET target, every assembly of the pack is referenced, as `dotnet build` does. For the
  others, `mscorlib.dll` (fsc: `netstandard.dll` for netstandard) plus what `grefs` names.
- A .NET framework newer than the SDK (`net99.0`) fails: `the SDK <v> does not know target
  framework 'net99.0'`. A `NETCORE_REF_VERSION` entry makes it usable.
- **Restore.** A missing package is fetched through a generated project under
  `obj/xake/restore/`, so the repository's `nuget.config` and private feeds apply. The first
  build on a clean machine therefore needs network access, or a feed. `NUGET_FETCH=off` turns
  downloading off (since Xake 3.6).

**Hermetic imports.** `Import.record` of the hermetic library takes .NET Framework reference assemblies from the same package on every OS, even on Windows with a targeting pack installed (since Xake.Dotnet 4.4; see [Hermetic library](Tasks-%7C-Dotnet#hermetic-library)). The compiler tasks above still prefer the installed Framework on Windows.

**fsc extras.** fsc also gets an `FSharp.Core` and, for .NET Framework, a `netstandard.dll`
facade. See [Fsc](Tasks-%7C-Fsc#net-framework-and-netstandard-from-any-host).

### A .NET Framework installation, through the Windows registry

Windows only. Reads `HKLM\SOFTWARE\Microsoft\.NETFramework\InstallRoot`:

| Profile | Version | Extra environment |
|---|---|---|
| `net-20`, `net-2.0`, `2.0` | `2.0.50727` | — |
| `net-35`, `net-3.5`, `3.5` | `3.5` | `COMPLUS_VERSION=v2.0.50727` |
| `net-40` … `4.5-full` | `4.0` | `COMPLUS_VERSION=v4.0.30319` |

`csc.exe` and `msbuild.exe` come from that directory. `fsc.exe` is located through
`HKLM\SOFTWARE\Wow6432Node\Microsoft\FSharp\<ver>\Runtime\v4.0`, trying `4.1`, `4.0`, `3.1`,
`3.0` unless `fscver`/`FSCVER` pins one. This path is lightly tested.

### Mono

Legacy, kept as a fallback. The prefix comes from `pkg-config`, or on Windows from the
registry key `HKLM\SOFTWARE\[Wow6432Node\]Novell\Mono`. The tools are `mcs` (`dmcs` below
mono 3.0), `fsharpc` and `xbuild`. Assemblies come from `<libdir>/mono/<profile>`.

Mono needs `pkg-config` on `PATH`. On Linux `sudo apt-get install mono-complete` provides both.
On macOS `pkg-config` ships with mono but is not on `PATH` by default. There is no CI coverage
for mono.

## Which provider is used

The provider is picked from the framework name and the host OS. When the first choice fails,
the next is tried, and if all fail the errors are reported together:

| Condition | Provider chain |
|---|---|
| name starts with `mono-` | mono only |
| name starts with `sdk-`, or is a .NET name (`net8.0`) | SDK only |
| host is Linux or macOS | **SDK**, then mono |
| host is Windows running on mono | mono, then SDK |
| host is Windows | **registry**, then SDK |

The prefixes are the escape hatches: `mono-4.5` forces mono, and `sdk-net462` forces the SDK
on a Windows machine that has the Framework installed.

A bare `msbuild` with no `NETFX` requests no framework. Then the profiles `4.0`, `3.5`, `3.0`,
`2.0` are tried in order. `csc` and `fsc` always request one.

## Switching

Per task:

```fsharp
target "temp/helloworld.exe" {
    do! csc {
        targetfwk "net-4.6.2"
        src !!"helloworld.cs"
        grefs ["System.dll"]
    }
}
```

`cscpath` bypasses compiler discovery for csc. fsc has no equivalent.

Per script, with variables (full table on [Dotnet variables](Reference-%7C-Dotnet-Variables)):

```bash
dotnet fsi build.fsx -- -- build -d NETFX-TARGET:net-4.6.2   # default target framework
dotnet fsi build.fsx -- -- build -d NETFX:sdk-net462         # force the SDK toolchain
dotnet fsi build.fsx -- -- build -d NETFX:mono-4.5           # force mono
```

Precedence inside a task: `targetfwk`, then `NETFX-TARGET`, then the SDK's own .NET. The
toolchain is then `NETFX` if set, otherwise the resolved target framework.

## Support matrix

| Target | Linux / macOS | Windows |
|---|---|---|
| `csc`, `fsc` → `net5.0` and later (the default) | yes, the SDK's targeting pack | yes, the SDK's targeting pack |
| `csc`, `fsc` → netstandard2.0/2.1 | yes, NuGet reference packages | yes |
| `csc` → net20…net48 | yes, SDK compiler + NuGet reference assemblies | yes, registry Framework first, SDK as fallback |
| `fsc` → net4x | yes, SDK fsc + NuGet reference assemblies, `FSharp.Core` package and a `netstandard` facade | yes, the same; an installed `fsc.exe` when the registry knows the profile |
| `.resx` embedded in `csc`/`fsc` | yes (since 3.8) | yes |
| `resgen` | yes | yes |
| `msbuild` | `dotnet msbuild` | registry `msbuild.exe`, else `dotnet msbuild` |
| mono profiles 2.0/3.5/4.0/4.5 | with mono and `pkg-config` | with mono installed |

## Known limitations

- An fsc exe for .NET Framework below 4.7.2 needs a `netstandard.dll` next to it at run time.
  Xake does not copy it.
- The first build on a clean machine needs the network to restore reference packages.
- The registry and mono paths are lightly exercised; the SDK path is what the tests cover.

## Troubleshooting

| Message | Cause |
|---|---|
| `the .NET SDK is not found, cannot locate the compilers` | `dotnet` is not on `PATH` and neither `DOTNET_HOST_PATH` nor `DOTNET_ROOT` points at an SDK |
| `reference assemblies for 'netXXX' are not available` | the restore of the reference package failed; the error lines of `dotnet restore` are in the log |
| `restoring 1 package(s) into '<folder>' failed ...` | the same, with the package and version; check the feed and `nuget.config` |
| `... fetching packages is off (NUGET_FETCH=off)` | a package is missing and `NUGET_FETCH` is `off` |
| `'X' is not a known .NET Framework profile` | the name did not normalize to a known moniker |
| `reference assemblies for 'netN.0' are not available: the SDK <v> does not know target framework ...` | the framework is newer than the SDK; use a newer SDK or pin it with `NETCORE_REF_VERSION` |
| `Failed to obtain mono framework` | `pkg-config` is missing from `PATH` |
| `csc needs a target framework` | no SDK could be found to take the default from; set `targetfwk` |

Compiler, msbuild and NuGet output is classified into `Error`, `Warning`, `Info` and `Verbose`
lines; see [MSBuild and resources](Tasks-%7C-MSBuild-and-Resources#how-tool-output-is-logged).
Run with `-ll Diag` (or `filelog "build.log" Verbosity.Diag`) to see the full command line,
which is traced at `Debug`.
