# Defining rules

Rules map targets to recipes. Write them directly in the body of `xakeScript` — no wrapper is
needed. The `"main"` target is the default entry point when no targets are specified on the
command line.

```fsharp
do xakeScript {
    command "main" { do! need ["build"; "test"] }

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

A target is built at most once per run, however many rules or command-line arguments ask for it.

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

Note that `=>` creates a plain phony rule **without** `AlwaysRerun`, unlike `command` which adds it automatically. A phony `=>` rule that wrote nothing to the dependency record could be skipped on a later run; a `command` never is. Keep `=>` only where a rule must be allowed to skip.

> **Direction (4.0).** `=>` still compiles without a warning, but `command` (and the typed
> `Command<'G>`, see [Typed targets](Reference-%7C-Typed-Targets#phony-command-and-the-older-)) is meant to
> replace phony rules. Moving a `=>` rule to a command adds `AlwaysRerun`.

The operator forms are still supported and are not deprecated. The older equivalents of the rules above:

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

### Dependency rules

A command whose body only demands other targets is a dependency rule. `need` demands them in
parallel, `needSequentially` one after another:

```fsharp
command "main" { do! need ["build"; "test"] }

command "deploy" { do! needSequentially ["build"; "test"; "package"] }
```

The older operators `<==` (parallel, `<||` is an alias) and `<<<` (sequential) still work and are
not deprecated. Both create phony rules with `AlwaysRerun`, so they behave exactly like the
commands above:

```fsharp
"main" <== ["build"; "test"]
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
    command "main" { do! need [ for fwk in ["net8.0"; "netstandard2.0"] -> $"out/{fwk}/lib.dll" ] }

    // `for` generates one rule per item
    for fwk in ["net8.0"; "netstandard2.0"] do
        target $"out/{fwk}/lib.dll" {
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
target "*.dll" {
    let! target = getTargetFullName()
    do! trace Info "Building %s" target
}
```

Patterns follow the 4.0 [pattern grammar](Reference-%7C-Patterns): `{a,b}` alternatives, `[a-z]`
classes, `\` escapes for the reserved `( ) [ ] { } |`. Rules can also be declared with typed
groups: [Typed targets](Reference-%7C-Typed-Targets).

Patterns can include path fragments: `"bin/*/app.exe"` matches both `bin/release/app.exe` and `bin/debug/app.exe`.

### Named capture groups

Wildcards can be named using parentheses to extract matched parts:

```fsharp
target "bin/(config:*)/app.exe" {
    let! config = getRuleMatch "config"
    // config = "release" for target "bin/release/app.exe"
    do! sh "dotnet publish" {
        args ["-c"; config; "-o"; "bin/" + config]
    }
}
```

A more complex example with multiple groups:

```fsharp
target "(dir:*)/(file:*).(ext:c*)" {
    let! dir = getRuleMatch "dir"
    let! file = getRuleMatch "file"
    let! ext = getRuleMatch "ext"
    // for "src/hello.cs": dir="src", file="hello", ext="cs"
    return ()
}
```

Groups can span multiple path elements: `"(src:a/**)/bin/*.exe"`.

> **Changed in 4.0:** `**/` in a rule takes zero or more directories, as in filesets, so `**/*.dll`
> also matches `a.dll` in the root. Write `*/**/*.dll` to require a directory.

Alternatives go inside the group: `"out/(fwk:*)/(ext:{dll,xml})"` (3.x spelled it `(ext:dll|xml)`, now
error XP003). A literal `(` in a path is written `\(`.

Patterns may point outside the project root with `..`, for example `"../sibling/(name:*).dll"`.

Phony rules take patterns too: `command "test:(suite:*)" { ... }` serves `test:unit`,
`test:integration` and so on, and `getRuleMatch "suite"` returns the matched part.

## Rule selection

> Changed in Xake 3.10.1. Before, the last declared matching rule won.

When more than one rule matches a target, Xake builds it with the **most specific** one.
Declaration order does not matter, so a general rule may come before or after a concrete one:

```fsharp
do xakeScript {
    command "main" { do! need ["out/release/app.txt"; "out/obf/app.txt"] }

    // the general rule...
    target "out/(cfg:*)/(name:*).txt" { do! writeText "general" }
    // ...and the concrete one: it wins for out/obf/*.txt, wherever it is declared
    target "out/obf/(name:*).txt"     { do! writeText "obfuscated" }
}
```

The winner is chosen by comparing, in order:

1. **Literal characters** — characters that are neither a wildcard nor named-group syntax
   (`/`, dots, fixed names like `obf`). More literal text wins.
2. **Fewer `**`** — `**` crosses `/`, so a pattern that uses it is less specific.
3. **Fewer and tighter wildcards** — `?` (one character) is tighter than `*`. A named group
   `(name:*)` counts exactly like the bare `*` inside it.

Examples: `out/(b:*)/obf/...` beats `out/(b:*)/(cfg:*)/...` (more literals); `a/*/x.dll` beats
`a/**/x.dll` (no `**`); `a/?.dll` beats `a/*.dll` (`?` is tighter). A conditional rule (`..?>`)
has no pattern to measure and loses to every pattern rule that matches.

### Ties

When two *different* patterns tie on all three counts, the **last declared** one wins and Xake
logs a warning naming both patterns:

```
[WARN] Ambiguous rules for '.../out/x/a.dat': 'out/x/*.dat' and 'out/*/a.dat' have equal specificity ...
```

The warning is logged at `Warning` level, which the console does not show at the default `Normal`
level. Look for it in `build.log`, or run with `-ll Loud`.

Two rules with the *same* pattern string are the ordinary override idiom: the last one wins
silently.

### Explaining the choice

`-d EXPLAIN_RULE=<target>` prints every rule that matches that target, with its specificity and
the winner marked:

```
dotnet fsi build.fsx -- -- -d EXPLAIN_RULE=out/obf/app.txt
```

```
Rule candidates for '/home/me/proj/out/obf/app.txt' (most specific wins):
  -> out/obf/(name:*).txt                             {lit=12, **=0, wc=2}
     out/(cfg:*)/(name:*).txt                         {lit=9, **=0, wc=4}
```

The value may be the target name, its full path or the end of its path.

### The old order: `ruleMatch LastDeclared`

A script that relied on declaration order can restore it for a while:

```fsharp
do xakeScript {
    ruleMatch LastDeclared      // deprecated: the last declared matching rule wins
    // ... rules ...
}
```

It is a migration aid and is **deprecated**. Make the intended rule more specific instead. The
default is `ruleMatch MostSpecific`.

## Teardown rules

The `teardown` custom operation specifies targets to run during shutdown. It accepts a list of target names that must be defined as regular rules in the same script.

### Script mode

In `xakeScript` mode, teardown targets run automatically once the build has finished —
whether it succeeded or failed. No extra call is needed:

```fsharp
do xakeScript {
    teardown ["cleanup"]

    command "main" { do! trace Message "building" }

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
do! engine.StopAsync() |> Async.AwaitTask   // runs "cleanup" after in-flight work finishes
```

## Older syntax

The `rules`, `rule` and `phony` custom operations predate writing rules directly in the script
body. They still work, and can be mixed with the current form, but new scripts do not need them.

```fsharp
do xakeScript {
    // Single rule via custom operation
    rule (command "build" { do! sh "dotnet build" { () } })

    // Phony shorthand
    phony "hello" (recipe { do! trace Message "Hi!" })

    // Multiple rules at once — the wrapper the current syntax replaces
    rules [
        command "main" { do! need ["build"] }
        command "clean" { do! rm {dir "out"} }
    ]
}
```
