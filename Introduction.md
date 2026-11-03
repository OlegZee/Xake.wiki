# Introduction

Xake needs .NET SDK 8.0 or newer and nothing else — the package comes from NuGet. (Scripts that compile with `csc` or `fsc` also reference `Xake.Dotnet`, see [.NET tasks](Tasks-%7C-Dotnet).) Save any of
the scripts below as `build.fsx` and run it with `dotnet fsi build.fsx`.

## 1. Hello world

The smallest useful script: one phony rule that prints a message. `main` is the default target,
so no arguments are needed.

```fsharp
#r "nuget: Xake, 4.0.0"

open Xake

do xakeScript {
    "main" => trace Message "Hello world!"
}
```

Here is what happens:

1. `#r "nuget: Xake, 4.0.0"` — references the Xake NuGet package
2. `open Xake` — brings core types and the `xakeScript`, `recipe` computation expressions into scope
3. `do xakeScript { ... }` — defines and runs the build script
4. `"main" => ...` — a phony rule: it produces no file and runs every time it is demanded

Rules are written directly in the body of `xakeScript`. There is no wrapper to put them in.

## 2. A rule that produces a file

`..>` declares a *file* target. The recipe writes the target file, and `main` demands it —
targets are built on demand, and only the ones that are actually needed.

```fsharp
#r "nuget: Xake, 4.0.0"

open Xake
open Xake.Tasks

do xakeScript {
    "main" => need ["out/hello.txt"]

    "out/hello.txt" ..> writeText "Hello world!"

    "clean" => rm { dir "out" }
}
```

```bash
dotnet fsi build.fsx            # builds "main"
dotnet fsi build.fsx -- -- clean
```

## 3. A recipe with dependencies

A `recipe { ... }` is a sequence of steps. Anything it reads through Xake — `readText` here —
is recorded as a dependency, so the target is rebuilt when, and only when, one of its inputs
changes.

```fsharp
#r "nuget: Xake, 4.0.0"

open Xake
open Xake.Tasks

do xakeScript {
    "main" => need ["out/hello.txt"]

    "out/hello.txt" ..> recipe {
        // records name.txt as a dependency of this target
        let! name = readText "name.txt"

        do! trace Info "greeting %s" (name.Trim())
        do! writeText $"Hello, {name.Trim()}!"
    }

    "clean" => rm { dir "out" }
}
```

Create `name.txt` next to the script and run it twice: the second run reports
`Skipped main (up to date)`. Change `name.txt` and it rebuilds.

## Running builds

Run the script with `dotnet fsi`:

```
dotnet fsi build.fsx
```

To specify targets and options, use a double `--` separator — once for `fsi` and once for Xake:

```
dotnet fsi build.fsx -- -- clean build test
```

Pass variables with `-d`:

```
dotnet fsi build.fsx -- -- build -d Version=1.2.3
```

See [Command Line](Reference-%7C-Command-Line) for the full list of options.

Each run also writes a detailed log to `build.log` in the current directory; see
[Settings](Reference-%7C-Settings#logging) to change or turn it off.

## Rules and recipes

A **rule** maps a target name or file pattern to a **recipe** — the block of code that builds it.

```fsharp
do xakeScript {
    // Phony rule: always runs, produces no file
    command "build" {
        do! sh "dotnet build src/core -c Release" { () }
    }

    // File rule: runs only when the target file is out of date
    "out/app.exe" ..> recipe {
        do! sh "dotnet publish -o out" { () }
    }

    // Dependency rule: demands other targets in parallel
    "main" <== ["build"; "test"]

    // Sequential dependency rule
    "deploy" <<< ["build"; "test"; "package"]
}
```

Recipes track dependencies automatically. When you call `need`, `getFiles`, `readText`,
`getVar`, or `getEnv` inside a recipe, Xake records these as dependencies and skips the target
on the next run if nothing changed.

Rules can also be generated, because the script body is ordinary F#:

```fsharp
do xakeScript {
    for fwk in ["net8.0"; "netstandard2.0"] do
        $"out/{fwk}/lib.dll" ..> recipe {
            do! sh $"dotnet build src/lib -f {fwk} -o out/{fwk}" { () }
        }
}
```

## Real-world example

Here is a simplified version of Xake's own `build.fsx`. Note the single pattern rule that
builds every library for every target framework — the target being built tells the recipe which
is which, through `getRuleMatch`:

```fsharp
#r "nuget: Xake, 4.0.0"

open Xake
open Xake.Tasks

let vars = {|
    Version = Var.string(description = "Package version") |> withDefault "0.0.1"
    TestFilter = Var.string(envVar = "FILTER", description = "Test filter clause")
|}

let frameworks = ["netstandard2.0"]
let libraries = ["Xake", "src/core"]

let dotnet arglist = sh "dotnet" { args arglist; failonerror }

do xakeScript {
    filelog "build.log" Diag
    varschema vars

    "main" <<< ["build"; "test"]
    "clean" => rm {dir "out"}

    "build" <== [ for fwk in frameworks do
                  for name, _ in libraries -> $"out/{fwk}/{name}.dll" ]

    command "test" {
        let! testFilter = vars.TestFilter
        let where = [ for f in Option.toList testFilter -> $"--filter Name~\"{f}\"" ]
        do! sh "dotnet test src/tests -c Release" { args where; failonerror }
    }

    // one rule builds them all: which library and which framework is asked for
    // is read off the target being built
    targets ["out/(fwk:*)/(lib:*).dll"; "out/(fwk:*)/(lib:*).xml"] {
        let! framework = getRuleMatch "fwk"
        let! name = getRuleMatch "lib"
        let dir = libraries |> List.find (fst >> (=) name) |> snd

        do! dependsOn <| fileset {
            basedir dir
            includes $"{name}.fsproj"
            includes "**/*.fs"
        }

        let! version = vars.Version
        do! dotnet [
            "build"; dir
            "/p:Version=" + version
            "--configuration"; "Release"
            "--framework"; framework
            "--output"; $"./out/{framework}"
        ]
    }
}
```

## Filesets

Filesets define patterns for collecting files. They are "materialized" on demand:

```fsharp
// Operator syntax
let refs = !! "lib/*.dll"
let src = !! "src/**/*.fs" @@ "src/core"

// Computation expression
let sourceFiles = fileset {
    basedir "src/core"
    includes "**/*.fs"
    excludes "**/obj/**"
}
```

See [Filesets](Reference-%7C-Filesets) for the full reference.

## Next steps

* [Rules](Reference-%7C-Rules) — all rule types and pattern matching
* [Recipe](Reference-%7C-Recipe) — the recipe computation expression
* [Variables](Reference-%7C-Variables) — declared variables, `-d` and `XAKE__` environment
* [Patterns](Reference-%7C-Patterns) and [Typed targets](Reference-%7C-Typed-Targets)
* [What's new in 4.0](Whats-New-in-4.0)
* [Settings](Reference-%7C-Settings) — script configuration options
* [Command Line](Reference-%7C-Command-Line) — CLI flags and options
* [Dotnet tasks](Tasks-%7C-Dotnet) — compiling C# and F# with `csc` and `fsc`, running `msbuild`
