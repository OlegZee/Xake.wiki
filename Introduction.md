# Introduction

## Creating a script

Save the following as `build.fsx`:

```fsharp
#r "nuget: Xake, 3.0.0"

open Xake
open Xake.Tasks

do xakeScript {
    rules [
        "main" <== ["hello"]

        command "hello" {
            do! trace Message "Hello from Xake!"
        }
    ]
}
```

Here is what happens:

1. `#r "nuget: Xake, 3.0.0"` — references the Xake NuGet package
2. `open Xake` — brings core types and the `xakeScript`, `recipe` computation expressions into scope
3. `do xakeScript { ... }` — defines and runs the build script
4. `"main" <== ["hello"]` — declares the default target that demands `hello`
5. `command "hello" { ... }` — a phony rule that runs every time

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

## Rules and recipes

A **rule** maps a target name or file pattern to a **recipe** — the block of code that builds it.

```fsharp
rules [
    // Phony rule: always runs, produces no file
    command "build" {
        do! sh "dotnet build src/core -c Release" {}
    }

    // File rule: runs only when the target file is out of date
    "out/app.exe" ..> recipe {
        do! sh "dotnet publish -o out" {}
    }

    // Dependency rule: demands other targets in parallel
    "main" <== ["build"; "test"]

    // Sequential dependency rule
    "deploy" <<< ["build"; "test"; "package"]
]
```

Recipes track dependencies automatically. When you call `need`, `getFiles`, `getVar`, or `getEnv` inside a recipe, Xake records these as dependencies and skips the target on the next run if nothing changed.

## Real-world example

Here is a simplified version of Xake's own `build.fsx`:

```fsharp
#r "nuget: Xake, 3.0.0"

open Xake
open Xake.Tasks

let vars = {|
    Version = Var.string(description = "Package version") |> withDefault "0.0.1"
    TestFilter = Var.string(envVar = "FILTER", description = "Test filter clause")
|}

let dotnet arglist = sh "dotnet" { args arglist; failonerror }

do xakeScript {
    filelog "build.log" Diag
    varschema vars

    rules [
        "main" <<< ["build"; "test"]
        "build" <== ["out/netstandard2.0/Xake.dll"]
        "clean" => rm {dir "out"}

        command "test" {
            let! testFilter = vars.TestFilter
            let where =
                match testFilter with
                | Some clause -> ["--filter"; $"Name~\"{clause}\""]
                | None -> []
            do! dotnet <| ["test"; "src/tests"; "-c"; "Release"] @ where
        }

        "out/netstandard2.0/Xake.dll" ..> recipe {
            do! dependsOn <| fileset {
                basedir "src/core"
                includes "Xake.fsproj"
                includes "**/*.fs"
            }
            let! version = vars.Version
            do! dotnet [
                "build"; "src/core"
                "/p:Version=" + version
                "--configuration"; "Release"
                "--framework"; "netstandard2.0"
                "--output"; "./out/netstandard2.0"
            ]
        }
    ]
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
* [Variables](Reference-%7C-Variables) — typed variables for CLI args and environment
* [Settings](Reference-%7C-Settings) — script configuration options
* [Command Line](Reference-%7C-Command-Line) — CLI flags and options