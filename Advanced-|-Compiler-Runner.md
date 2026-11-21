# Compiler runner — `resolve`, `Csc.run`, `Fsc.run`

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

*Since Xake 3.4 (csc) and Xake 3.5 (fsc)*

A `csc { }` or `fsc { }` block does two things: it **resolves** its settings into one record
that holds the exact compiler command line, and it **runs** that record. The two steps are
available on their own, so a script can look at a compilation, change it, or run it with
other options.

## `resolve`: the compilation without compiling

Put `resolve` last in the block. The block then returns a `Csc` (or `Fsc`) record instead of
compiling:

```fsharp
command "show" {
    let! c = csc { src !!"helloworld.cs"; out (File.make "temp/hw.exe"); resolve }
    do! trace Message "%s for %s: %s" c.Name c.Framework (String.concat " " c.Args)
}
```

- `resolve` must be the last operation; one after it does not compile.
- Inside a file rule, `out` is optional (the output is the rule's target). Outside one, set
  `out`.
- Record syntax: `Csc.ofSettings settings` and `Fsc.ofSettings settings` do the same.
  In the settings record `Out` is a `File option` since Xake.Dotnet 5.0.
- With `HERMETIC=on` the resolve step also checks that the compilation names only paths under the
  project root and the package folder ([Dotnet variables](Reference-%7C-Dotnet-Variables#hermetic)).
- A lock entry of the hermetic library is a `Csc` or `Fsc` as well, replayed by the same runner
  ([Hermetic library](Tasks-%7C-Dotnet#hermetic-library)).

## Running it: `Csc.run`, `Fsc.run`

`Csc.run options c` compiles a `Csc`. It is the only function that starts the C# compiler;
`csc { }` itself is `Csc.ofSettings` followed by `Csc.run`.

```fsharp
target "temp/hw.exe" {
    let! c = csc { src !!"helloworld.cs"; resolve }
    do! Csc.run RunOptions.Default c
}

target "out/hw.dll" {
    let! f = fsc { src !!"hw.fs"; resolve }
    do! Fsc.run FscRunOptions.Default f
}
```

What the runner does, in order:

1. fails if the compiler does not exist;
2. makes the compiler file a dependency, so an SDK or toolset update rebuilds;
3. writes back generated input files that are missing or differ;
4. creates the output directories;
5. compiles every `.resx` to its `.resources`;
6. makes every input the command line names a dependency (sources, references, resources),
   building those that have rules;
7. checks recorded SHA-256 hashes (below);
8. writes the arguments to a response file and starts the compiler, under the job limit;
9. writes the declared `runtimeconfig.json`, if any.

## The `Csc` record

| Field | Meaning |
|---|---|
| `Name` | assembly name |
| `Framework` | target framework (`net10.0`, `netstandard2.0`, `net472`, ...) |
| `Directory` | the compiler's working directory (the project root for a composed compilation) |
| `Options` | every switch that is not a source, reference, analyzer or define, paths absolute, with section markers (`@Sources`, `@References`, `@Analyzers`, `@Defines`) |
| `Defines` | conditional compilation symbols |
| `Sources` | source files, absolute |
| `Generated` | input files written before compiling, as `(path, content)` |
| `Resources` | `.resx` files as `(resx, .resources)` pairs |
| `RuntimeConfig` | the declared `<output>.runtimeconfig.json`, or `None` |
| `Dependencies` | the `Compiler` (tool, path, hash, version), the `References` and the `Analyzers` |

Members: `c.Args` is the exact command line rebuilt from the fields; `c.Output` is the `/out:`
path.

`Fsc` has the same fields (`Analyzers` is always empty) and fsc's own `--name:value` spelling.
Its labels equal `Csc`'s, so build one with qualified labels: `{ Fsc.Name = ...; ... }`, or
`{ f with Fsc.Defines = ... }`.

Helpers:

| Function | What it does |
|---|---|
| `Csc.ofArgs args` / `Fsc.ofArgs args` | build a record from a compiler command line |
| `Csc.args c` | the command line (`c.Args`) |
| `Csc.rehash c` / `Fsc.rehash f` | record the SHA-256 of the compiler, references and analyzers |
| `Csc.runOptions settings` / `Fsc.runOptions settings` | the run options a block would use, from settings |

### Hash check

A composed compilation records no hashes, so nothing is checked for it. When a record carries
hashes (`rehash`, or one built by hand), the runner compares each hashed reference, analyzer and
the compiler with the file on disk before starting the compiler. Every mismatch is reported at
once, one line per path (`<path>: expected <hash>, got <hash or missing>`), and fails the build
when `FailOnError` is set. An empty hash is not checked.

## `RunOptions` (csc)

| Field | Meaning | Default |
|---|---|---|
| `FailOnError` | a compile error fails the build | `true` |
| `CscPath` | compiler executable overriding the one the `Csc` names | `None` |
| `Server` | `Shared of keepAlive: int option` or `InProcess` | `Shared None` |
| `Environment` | environment variables of the compiler process | `[]` |
| `Throttle` | `(Resource * int) option`: the script's resource and units per compile, in place of `CSC_JOBS` (since Xake 3.10) | `None` |

```fsharp
do! Csc.run { RunOptions.Default with Server = InProcess; FailOnError = false } c
```

`RunOptions.Default` reads no variable; it does not read `CSC_SERVER` or `XAKE_CSC_SERVER`; `Csc.runOptions settings`
does, and also fills `Environment` for the mono and registry toolchains. Use it when running a
resolved compilation on those toolchains.

## `FscRunOptions` (fsc)

| Field | Meaning | Default |
|---|---|---|
| `FailOnError` | a compile error fails the build | `true` |
| `FscPath` | compiler executable overriding the one the `Fsc` names, run directly | `None` |
| `Environment` | environment variables of the compiler process | `[]` |
| `Throttle` | the script's resource and units per compile, in place of `FSC_JOBS` (since Xake 3.10) | `None` |

There is no compiler server for fsc. The labels overlap `RunOptions`', so write
`{ FscRunOptions.Default with FscRunOptions.FailOnError = false }`.

See also [Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs) for `Server` and
`Throttle`.
