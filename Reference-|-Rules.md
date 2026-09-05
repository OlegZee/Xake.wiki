# Defining rules

Rules map targets to recipes. Write them directly in the body of `xakeScript` — no wrapper is
needed. The `"main"` target is the default entry point when no targets are specified on the
command line.

```fsharp
do xakeScript {
    "main" <== ["build"; "test"]

    command "build" {
        do! sh "dotnet build src/core -c Release" { () }
    }

    command "test" {
        do! sh "dotnet test src/tests" { () }
    }

    target "out/version.txt" {
        let! ver = getVar "VERSION"
        do! writeText (ver |> Option.defaultValue "0.0.0")
    }
}
```

> `getVar` returns `string option`, not `string` — see [Variables](Reference-%7C-Variables) for
> the typed alternative that removes the `Option.defaultValue` dance.

## Rule declaration order

Rules accumulate in reverse declaration order, so when two rules match the same target **the
last one declared wins**. This matters as soon as a script mixes concrete rules with wildcard
ones: a catch-all pattern declared *after* a concrete rule silently shadows it.

```fsharp
do xakeScript {
    // catch-all first...
    "(dir:*)/(file:*).(ext:c*)" ..> recipe { return () }

    // ...so that this concrete rule wins for its own target
    "temp/AssemblyInfo.cs" ..> writeText "[assembly: System.Reflection.AssemblyVersion(\"1.0.0\")]"
}
```

## Rule types

### `command` — phony commands

Creates a phony rule that always re-runs. `AlwaysRerun` is added automatically if the recipe does not already include it. Use for build, test, deploy, and clean actions.

```fsharp
command "build" {
    do! sh "dotnet build src/core" { () }
}

command "clean" {
    do! rm {dir "out"}
}
```

### `target` — file rules

Creates a rule that produces a single file. The recipe runs only when the file is missing or its dependencies have changed.

```fsharp
target "out/version.txt" {
    let! version = getVar "VERSION"
    do! writeText (version |> Option.defaultValue "0.0.0")
}
```

### `targets` — multi-file rules

Creates a rule that produces multiple files from a single recipe. The recipe runs once regardless of how many of its outputs are demanded.

```fsharp
targets ["out/netstandard2.0/Xake.dll"; "out/netstandard2.0/Xake.xml"] {
    do! sh "dotnet build src/core -o out/netstandard2.0" { () }
}
```

### Operator shorthands

The builder syntax shown above has equivalent operator forms:

| Builder | Operator | Rule type |
|---------|----------|-----------|
| `command "name" { ... }` | — | `PhonyRule` + `AlwaysRerun` |
| `target "pattern" { ... }` | `"pattern" ..> recipe { ... }` | `FileRule` |
| `targets ["a";"b"] { ... }` | `["a";"b"] *..> recipe { ... }` | `MultiFileRule` |
| — | `"name" => recipe { ... }` | `PhonyRule` without `AlwaysRerun` |

Note that `=>` creates a plain phony rule **without** `AlwaysRerun`, unlike `command` which adds it automatically. Use `=>` for one-off actions like `"clean" => rm {dir "out"}` where re-run tracking is not needed.

```fsharp
// operator examples
"out/app.dll" ..> recipe {
    do! sh "dotnet build -o out" { () }
}

["out/app.exe"; "out/app.xml"] *..> recipe {
    do! sh "dotnet publish -o out" { () }
}

"clean" => rm {dir "out"}
```

### Dependency rules — `<==` and `<<<`

Both create phony rules with `AlwaysRerun` that demand a list of targets.

`<==` demands targets in parallel (`<||` is an alias):

```fsharp
"main" <== ["build"; "test"]
```

`<<<` demands targets sequentially, one after another:

```fsharp
"deploy" <<< ["build"; "test"; "package"]
```

### Conditional file rule — `..?>`

Creates a file rule where the pattern is a predicate function instead of a glob:

```fsharp
(fun name -> name.EndsWith ".generated.cs") ..?> recipe {
    let! target = getTargetFullName()
    do! trace Info "Generating %s" target
}
```

## Generating rules

The script body is ordinary F#, so rules can be produced by a loop or spliced in from a list.

```fsharp
do xakeScript {
    "main" <== [ for fwk in ["net8.0"; "netstandard2.0"] -> $"out/{fwk}/lib.dll" ]

    // `for` generates one rule per item
    for fwk in ["net8.0"; "netstandard2.0"] do
        $"out/{fwk}/lib.dll" ..> recipe {
            do! sh $"dotnet build src/lib -f {fwk} -o out/{fwk}" { () }
        }

    // an existing list of rules can be yielded as a whole
    yield! [
        command "docs" { do! trace Message "building docs" }
        command "pack" { do! trace Message "packing" }
    ]
}
```

## File/rule name matching

Rules can use wildcard patterns in file names:

```fsharp
"*.dll" ..> recipe {
    let! target = getTargetFullName()
    do! trace Info "Building %s" target
}
```

Patterns can include path fragments: `"bin/*/app.exe"` matches both `bin/release/app.exe` and `bin/debug/app.exe`.

### Named capture groups

Wildcards can be named using parentheses to extract matched parts:

```fsharp
"bin/(config:*)/app.exe" ..> recipe {
    let! config = getRuleMatch "config"
    // config = "release" for target "bin/release/app.exe"
    do! sh "dotnet publish" {
        args ["-c"; config; "-o"; "bin/" + config]
    }
}
```

A more complex example with multiple groups:

```fsharp
"(dir:*)/(file:*).(ext:c*)" ..> recipe {
    let! dir = getRuleMatch "dir"
    let! file = getRuleMatch "file"
    let! ext = getRuleMatch "ext"
    // for "src/hello.cs": dir="src", file="hello", ext="cs"
    return ()
}
```

Groups can span multiple path elements: `"(src:a/**)/bin/*.exe"`.

> **Note:** `**` in rule patterns does not match an empty directory segment, unlike filesets.

## Teardown rules

The `teardown` custom operation specifies targets to run during shutdown. It accepts a list of target names that must be defined as regular rules in the same script.

### Script mode

In `xakeScript` mode, teardown targets run automatically once the build has finished —
whether it succeeded or failed. No extra call is needed:

```fsharp
do xakeScript {
    teardown ["cleanup"]

    "main" => trace Message "building"

    command "cleanup" {
        do! trace Message "Releasing resources..."
    }
}
```

If a teardown target itself fails, the message is logged and the process exits with code 2 even
when the build succeeded.

### Engine mode

In `xakeEngine` mode, teardown targets run sequentially during `StopAsync` after all in-flight tasks complete:

```fsharp
let engine = xakeEngine {
    command "cleanup" {
        do! trace Message "Releasing resources..."
    }
    teardown ["cleanup"]
    start
}

// ... use engine ...
do! engine.StopAsync()   // runs "cleanup" after in-flight work finishes
```

## Older syntax

The `rules`, `rule` and `phony` custom operations predate writing rules directly in the script
body. They still work, and can be mixed with the current form, but new scripts do not need them.

```fsharp
do xakeScript {
    // Single rule via custom operation
    rule ("build" => recipe { do! sh "dotnet build" { () } })

    // Phony shorthand
    phony "hello" (recipe { do! trace Message "Hi!" })

    // Multiple rules at once — the wrapper the current syntax replaces
    rules [
        "main" <== ["build"]
        "clean" => rm {dir "out"}
    ]
}
```
