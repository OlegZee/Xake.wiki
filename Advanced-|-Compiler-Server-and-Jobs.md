# Compiler server and jobs

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

Two knobs for builds with many assemblies: the Roslyn **compiler server**, which saves the C#
compiler's startup on every compile, and **job limits**, which cap how many compiler processes
run at once.

## The compiler server

*Since Xake 3.4*

`csc` compiles through the Roslyn compiler server (`VBCSCompiler`) by default. Xake passes
`/shared` to `csc.dll`, which then acts as a thin client: it connects to the server next to
it, starting one if none is running, and compiles in-process if no server can be reached. A
warm server makes a small compile several times faster.

The server is shared with `dotnet build`: for the same compiler both use the same pipe, so a
server one of them started serves the other. Another SDK or another `toolset` version gets a
server of its own. The output is the same with or without the server.

### Turning it off or tuning it

The first that is set wins:

1. the target's `noserver` or `keepalive <seconds>`;
2. the script variable `CSC_SERVER`: `on`, `off`, or a number of keepalive seconds
   (case-insensitive; an empty value is unset; anything else fails the target);
3. the script variable `XAKE_CSC_SERVER`: `on` or `off` (also `true`/`yes`/`1`, `false`/`no`/`0`;
   anything else fails the target);
4. the server, with Roslyn's own keepalive of 600 seconds.

```fsharp
target "out/a.dll" { do! csc { src !!"a.cs"; noserver } }        // fresh process
target "out/b.dll" { do! csc { src !!"b.cs"; keepalive 30 } }    // server exits after 30 s idle
```

```bash
dotnet fsi build.fsx -- -- build -d CSC_SERVER:off    # whole script
```

Since Xake.Dotnet 4.0 both are read from the variable set only, not from the environment. To take
`XAKE_CSC_SERVER` from the environment (a CI switch), say so in the script:
`var "XAKE_CSC_SERVER" [Env "XAKE_CSC_SERVER"]`.

`CSC_SERVER` is read like any variable, so changing it rebuilds the targets that read it.
For `Csc.run`, the same choice is `RunOptions.Server` (see
[Compiler runner](Advanced-%7C-Compiler-Runner)).

### When the server is not used

The compile runs in-process, without `/shared`, when:

- no `VBCSCompiler.dll` sits next to the compiler: the legacy `csc.exe` of a .NET Framework
  installation, mono's `mcs`, an arbitrary `cscpath`;
- the toolchain needs environment variables (the mono and registry providers);
- the compiler is under the temp directory.

fsc has no compiler server.

### Stopping a server

A server the build starts exits after its keepalive. It does not block `dotnet test` or the
build from finishing. To stop it earlier:

```bash
dotnet build-server shutdown                        # the current SDK's compiler
dotnet <dir>/VBCSCompiler.dll -shutdown             # the server of any compiler directory
```

## Limiting concurrent compiles: `CSC_JOBS`, `FSC_JOBS`

*Since Xake 3.10*

`-t` caps every running recipe. `CSC_JOBS` caps only the csc processes below that, and
`FSC_JOBS` the fsc ones, so restores, copies and other work still use every slot. Useful when
compilers use a lot of memory.

| Where | Value |
|---|---|
| script variable `CSC_JOBS` / `FSC_JOBS` (`var` or `-d`) | a positive integer; `0` or empty is unlimited |
| default | unlimited |

```bash
dotnet fsi build.fsx -- -- build -d CSC_JOBS:6
dotnet fsi build.fsx -- -- build -d FSC_JOBS:2   # or in the script: var "FSC_JOBS" [Env "XAKE_FSC_JOBS"]
```

- The limit is taken around the compiler process only, after every input is built. It is
  never held across a `need`.
- It is one budget per tool for the whole process.
- It is not a dependency: changing it rebuilds nothing.
- A value that is not a non-negative integer logs a warning and counts as unlimited.
- With the server on, the limited processes are the thin clients. The server compiles one
  request per client, so the limit still bounds concurrent compilations.

## Your own budget: `throttle`

*Since Xake 3.10*

To share one limit between csc, fsc and other heavy work, or size it from the machine, give a
compilation the script's own [resource](Reference-%7C-Resources):

```fsharp
let heavy = Resource.newResource "heavy" 4

do xakeScript {
    target "(n:*).dll" {
        let! m = matched
        let n = m["n"]
        do! csc { src !!(n + ".cs"); throttle (heavy, 1) }
    }
}
```

The compiler launch then acquires `heavy`, one unit per compile, at the same place, and
`CSC_JOBS`/`FSC_JOBS` are not read for that compilation. `throttle` works the same in
`fsc { }`, and as `Throttle = Some (heavy, 1)` in `RunOptions`/`FscRunOptions`.

## Do not wrap compiles in `withResource`

*Since Xake 3.10*

A `need` of a rule target inside `withResource` fails, because it could deadlock
the build. A compile needs its sources and references, so a `withResource` around a compile
recipe hits that check. Use `CSC_JOBS`/`FSC_JOBS` or `throttle`: they acquire only around the
compiler process, after every input is built. If the script takes the same resource elsewhere,
it still must not `need` inside that `withResource` (see [Resources](Reference-%7C-Resources)).
