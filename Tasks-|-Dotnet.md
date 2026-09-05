# Dotnet tasks — building for the full .NET Framework

`csc`, `fsc`, `msbuild`, `resgen` and `resourceset` compile assemblies for the **full .NET
Framework**. They ship in the same `Xake` package as the engine, so one reference is enough:

```fsharp
#r "nuget: Xake"

open Xake
open Xake.Dotnet
```

These tasks build full-framework binaries on any OS with nothing installed beyond the .NET SDK
— the compilers come from the SDK and the reference assemblies from NuGet. How the toolchain is
located, and how to point it somewhere else, is described in
[Dotnet frameworks](Reference-%7C-Dotnet-Frameworks).

> **Name collision.** `open Xake.Dotnet` brings `MsbVerbosity` into scope, whose cases
> `Quiet`, `Normal` and `Diag` shadow the same-named cases of the log `Verbosity`. After that
> open, `filelog "build.log" Diag` fails to compile. Qualify the log level —
> `filelog "build.log" Verbosity.Diag` — in any script that opens both namespaces.

## csc

With no `out`, the compiler writes to the rule's target file:

```fsharp
"helloworld.exe" ..> csc {
    targetfwk "net-4.6.2"
    src !!"helloworld.cs"
    grefs ["System.dll"]
}
```

**`targetfwk` is effectively required.** It selects the framework to compile against, and with
it the reference assemblies that `grefs` are resolved from. Without it the compiler is invoked
with no framework references at all; that only happens to work on Windows, where `csc.rsp`
supplies defaults.

Setting it also switches the compiler to `/nostdlib+ /noconfig` and adds `mscorlib.dll`.

| Operation | Description |
|-----------|-------------|
| `src fileset` | Source files |
| `out file` | Output file. Defaults to the rule's target |
| `targetfwk "net-4.6.2"` | Framework to compile against |
| `target` / `platform` | `Auto\|Exe\|Library\|Module\|WinExe\|...` and `AnyCpu\|X64\|X86\|...` |
| `ref` / `refs` / `refif` | Assembly references by file |
| `grefs ["System.dll"]` | Global references, resolved against the framework |
| `define ["TRACE"]` | Conditional compilation symbols |
| `resources` / `resourceslist` | Embedded resource sets, see below |
| `unsafe` | Allow unsafe code |
| `cscpath "path"` | Use a specific compiler, bypassing discovery |
| `args [...]` | Extra command-line arguments |
| `nofailonerror` | Do not fail the build on a non-zero exit code |

## fsc

Same shape as `csc`, plus `fscver`, `noframework` and `notailcalls`. There is no `fscpath`
counterpart to `cscpath` — pin the toolchain with `fscver` or the `NETFX` variable instead.

```fsharp
"app.exe" ..> fsc {
    src (fileset { includes "src/*.fs" })
    ref !!"bin/FSharp.Core.dll"
    grefs ["System.dll"; "System.Core.dll"]
    args ["--utf8output"]
}
```

> `fsc` cannot target the full framework through the SDK: it needs a net462-compatible
> `FSharp.Core`, and the SDK ships only the netstandard2.0 one. Reference an `FSharp.Core.dll`
> of your own, as `samples/features.fsx` does.

## msbuild

```fsharp
"build" => msbuild {
    buildfile "MySolution.sln"
    target "Rebuild"
    prop ("Configuration", "Release")
    maxcpu 0            // one process per processor
    verbosity Minimal
}
```

`target` and `prop` accumulate; `targets` and `props` set the whole list at once. Other
operations: `toolsversion`, `rspfile`, `nofailonerror`. Verbosity values are
`Quiet`, `Minimal`, `Normal`, `Detailed`, `Diag` — note these are `MsbVerbosity`, not the log
level (see the collision note above).

Unlike the compiler tasks, `msbuild` reads only the `NETFX` variable; it has no `targetfwk`.

## resourceset and resgen

`resourceset` describes a set of embedded resources and how they are named:

```fsharp
let strings = resourceset {
    prefix "Sample.Application"
    dynamic true        // derive the rest of the name from the file location
    files (fileset { includes "**/*.resx" })
}

"app.dll" ..> csc {
    targetfwk "net-4.6.2"
    src !!"src/*.cs"
    grefs ["System.dll"]
    resources strings
}
```

`resgen` compiles resx files to standalone `.resources`:

```fsharp
"resources" => resgen { resources strings; targetdir "out" }
```

> Compiling `.resx` requires `ResXResourceReader`, which lives in `System.Windows.Forms` and
> exists only on the full framework. The `netstandard2.0` build of the package fails with an
> explicit message — this works only when the build script itself runs on the full framework.

These are .NET *resource files*. For limiting how many rules run concurrently, see
[Resources](Reference-%7C-Resources).

## Script variables

| Variable | Effect |
|----------|--------|
| `NETFX` | Framework whose **tools** are used, overriding the target framework. The only framework selector `msbuild` reads |
| `NETFX-TARGET` | Default `targetfwk` for every compiler task that does not set its own |
| `FSCVER` | F# compiler version `fsc` asks for, when not set per task with `fscver` |

```bash
dotnet fsi build.fsx -- -- build -d NETFX-TARGET:net-4.6.2
dotnet fsi build.fsx -- -- build -d NETFX:mono-4.5
```

Precedence inside a task is `targetfwk` → `NETFX-TARGET` → none; the toolchain is then `NETFX`
if set, otherwise the resolved target framework.
