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

*Since Xake 4.0*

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

*Since Xake 4.0*

Creates a rule that produces a single file. The recipe runs only when the file is missing or its dependencies have changed.

```fsharp
target "out/version.txt" {
    let! version = getVar "VERSION"
    do! writeText (version |> Option.defaultValue "0.0.0")
}
```

### `targets` — multi-file rules

*Since Xake 4.0*

Creates a rule that produces multiple files from a single recipe. The recipe runs once regardless of how many of its outputs are demanded.
Since Xake 5.0 the recipe must write **every** output: one it did not write fails the build, naming it (in 4.0 the rule silently
reran every time). When an output of a rule is also built by another rule, the build fails naming both.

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
| `targets ["a";"b"] { ... }` | `["a";"b"] *..> recipe { ... }` | `FileRule` with several outputs |
| — | `"name" => recipe { ... }` | `PhonyRule` without `AlwaysRerun` |

Since Xake 5.0 `FileRule` and `MultiFileRule` are one case, `FileRule (outputs, header, recipe)`. Scripts that use the operators and builders
do not change. The operators `..>`, `*..>` and `..?>` take a recipe with or without a [header](#rule-header); a wrong right-hand side reads
"No overloads match for method 'op_Dollar'".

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

Creates a file rule where the pattern is a predicate function instead of a glob. The predicate gets the target's OS path
(`File.getSysFileName`):

```fsharp
(fun name -> name.EndsWith ".generated.cs") ..?> recipe {
    let! file = getTargetFile()
    do! trace Info "Generating %s" (File.getSysFileName file)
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
    let! file = getTargetFile()
    do! trace Info "Building %s" (File.getSysFileName file)
}
```

Patterns follow the [pattern grammar](Reference-%7C-Patterns): `{a,b}` alternatives, `[a-z]`
classes, `\` escapes for the reserved `( ) [ ] { } |`. Rules can also be declared with typed
groups: [Typed targets](Reference-%7C-Typed-Targets).

Patterns can include path fragments: `"bin/*/app.exe"` matches both `bin/release/app.exe` and `bin/debug/app.exe`.

### Named capture groups

Wildcards can be named using parentheses to extract matched parts:

```fsharp
target "bin/(config:*)/app.exe" {
    let! m = matched
    // m["config"] = "release" for target "bin/release/app.exe"
    do! sh "dotnet publish" {
        args ["-c"; m["config"]; "-o"; $"bin/{m?config}"]
    }
}
```

A more complex example with multiple groups:

```fsharp
target "(dir:*)/(file:*).(ext:c*)" {
    let! m = matched
    // for "src/hello.cs": m["dir"]="src", m["file"]="hello", m["ext"]="cs"
    do! trace Info "%s/%s.%s" m?dir m?file m?ext
}
```

Groups can span multiple path elements: `"(src:a/**)/bin/*.exe"`.

*`matched` and `m?name`: since Xake 5.0.* `let! m = matched` works in every recipe (`..>`, `*..>`, `=>`, `target`, `targets`, `command`,
also after a header). `m["n"]` and `m?n` (no quotes, so it fits inside `$"src/{m?cfg}/{m?n}.cs"`) are strict: an unknown name fails the
task and lists the groups (`no group 'x' in the rule match (groups: cfg, n)`). `m.TryFind "n"` returns an option, `m.Names` the group
names. `getRuleMatch "n"` is obsolete (it returns `""` for an unknown name); `getRuleMatches` is unchanged. In a typed `X.rule { }`
`matched` gives the typed record.

### Case

*Since Xake 5.0*

Rule patterns, targets and `File` compare paths **ordinally** on every OS: `out/A.dll` and `out/a.dll` are two targets, also on Windows
and macOS, and a rule mask `out/*.DLL` does not match `out/a.dll`. There is no option to change it. [Filesets](Reference-%7C-Filesets#case) ignore case
by default. Two spellings of one file in a run are an error for targets and a warning otherwise.

> **Changed in 4.0:** `**/` in a rule takes zero or more directories, as in filesets, so `**/*.dll`
> also matches `a.dll` in the root. Write `*/**/*.dll` to require a directory.

Alternatives go inside the group: `"out/(fwk:*)/(ext:{dll,xml})"` (3.x spelled it `(ext:dll|xml)`, now
error XP003). A literal `(` in a path is written `\(`.

Patterns may point outside the project root with `..`, for example `"../sibling/(name:*).dll"`.

Phony rules take patterns too: `command "test:(suite:*)" { ... }` serves `test:unit`,
`test:integration` and so on, and `m["suite"]` (after `let! m = matched`) returns the matched part.

## Rule header

*Since Xake 5.0*

A file rule may start with a **header**: declarations the engine reads when the script loads, without running the rule's body. The
header says what else the rule writes (`also`), what it always needs (`needs`), which lock it takes (`requires`) and how its outputs take
part in [content cut-off](Reference-%7C-Content-Cutoff) (`noContentCutoff`). The body after it is the recipe as before.

```fsharp
"out/(n:*).dll" ..> recipe {
    also  "out/(n:*).pdb"                // a side output of this rule
    needs "obj/(n:*).rsp"                // always needed: built before the body starts
    needs ["src/(n:*)/**/*.cs"; "obj/(n:*).res"]
    requires cscLock                     // taken by the engine around the body
    // ---- the body, as before
    let! m = matched
    do! need [ ... ]                     // a dynamic need: still allowed
}
```

Every file-rule form takes a header: `..>`, `*..>`, `..?>`, `target`, `targets` and the typed `X.rule { }` (the typed function form
takes a `ruleHeader` value: `X.RuleWith h <| fun m -> ..`, see [Typed targets](Reference-%7C-Typed-Targets#rule-header)). Phony rules
(`=>`, `command`, `Command<_>`) and `X.Rule <| fun m -> ..` take none: it is a compile error.

| Operation | Meaning |
|---|---|
| `also "pattern"` | another output of the rule, besides the main one |
| `needs "pattern"`, `needs ["p1"; "p2"]` | inputs every run needs, built before the body |
| `requires lock`, `requires (lock, n)` | a resource the engine holds while the body runs |
| `noContentCutoff` | its outputs are never hashed; every rebuild is a change for their dependents |
| `contentCutoff` | the default; exists for symmetry |
| `including h` | the items of a shared header `h` |

The operations are keywords at the start of a statement inside `recipe { }`, and they come **before** the body: one after `do!` is
compile error FS3095, after `let!` or `let` error FS0001, after `if`, `match`, `try`, `for` error FS3086. A plain statement before the
header is allowed and runs when the script loads.

A header pattern uses the groups of the rule's main pattern (`obj/(n:*).rsp` is `obj/Core.rsp` for `out/Core.dll`); another name is an error
when the script loads. A header is evaluated at load time, so a value known only from the match (`m["n"]`) is not available there: that stays
a `need` in the body. A condition rule (`..?>`) has no groups: its `needs` are plain paths and it cannot have an `also`. A file rule needs a
body that writes its target: a header and nothing else is an error when the script loads.

### Static needs: `needs`

- All `needs` of a rule are **one set**, requested together before the body starts. Their order and how they are split into lines does not
  matter.
- A pattern with wildcards is a fileset (an empty one is fine), matched against the files **on disk** when the rule runs. A pattern
  without wildcards is one target, resolved like `need`: a rule, a phony target or an existing file. To depend on generated files, name them
  (`needs "gen/(n:*).cs"`).
- A failure of a static need is an ordinary build error; the body does not run. Static needs are recorded first, before everything the body
  records.
- The target is out of date when its static set differs from the recorded one. A target built by Xake 4.x has none recorded, so a rule with
  `needs` reruns once.

A `need` anywhere in the body, also inside a helper recipe, is dynamic: it runs when the body reaches it, as in 4.0.

### Side outputs: `also`

`also "out/(n:*).pdb"` declares another output of the rule, with the same groups as the main pattern. `need ["out/A.pdb"]` builds the rule of
`out/(n:*).dll` for `out/A.dll`: both are written by one run. The rule is out of date when any of its current outputs is missing (an `also`
added since the last run included). The body must write every declared output, or the build fails naming it. When an output is also built by
another rule, the build fails naming both. A rule cannot need its own outputs. `also` and `*..>` are the same thing: a rule with several
outputs, the first one main.

### Locks: `requires`

`requires lock` holds one unit of the resource while the body runs; `requires (lock, n)` holds `n`. The engine first decides whether the target
is up to date (an up-to-date target never takes the lock), builds the static `needs` without the lock, then takes the lock, runs the body and
releases it, also on failure. Several locks are taken in one order for the whole build, so two rules cannot deadlock. A rule names each
resource once; a repeat is an error when the script loads. `rule |> requiring lock` on a file rule is `requires lock`; on a phony rule it
locks the whole recipe. See [Resources](Reference-%7C-Resources).

### Shared headers: `ruleHeader` and `including`

```fsharp
let cscHeader = ruleHeader ["n"] {
    needs "obj/(n:*).rsp"
    requires cscLock
}

"out/(n:*).dll" ..> recipe {
    including cscHeader
    also "out/(n:*).pdb"
    let! m = matched
    do! cscBody m["n"]
}
```

`ruleHeader ["n"]` lists the groups of the **including rule** that the header uses. Both sides are checked when the script loads: every group a
pattern uses is declared, and the including rule has every declared group. `including` comes before the body, may repeat, and merges in place
(lists append, a later cut-off setting wins).

A recipe that has a header is a rule body only: using it inside another recipe (`do!`, `let!`) does not compile. To share such a body between
rules, write its type: `let compile : Headed<ExecContext> = recipe { needs "obj/(n:*).rsp"; ... }`.

## Rule selection

*Since Xake 3.10.1*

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

*Since Xake 3.10.1*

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

*Since Xake 3.10.1*

A script that relied on declaration order can restore it for a while:

```fsharp
do xakeScript {
    ruleMatch LastDeclared      // deprecated: the last declared matching rule wins
    // ... rules ...
}
```

It is a migration aid and is **deprecated**. Make the intended rule more specific instead. The
default is `ruleMatch MostSpecific`.

## Setup and teardown rules

*`setup`: since Xake 3.14*

`setup ["a"; "b"]` runs the targets sequentially before the build (command line: after options and variables are final; engine: once at
start). Several `setup` operations accumulate, a later `teardown` replaces the earlier one. A setup failure is logged, skips the build, still
runs teardown and fails the run (exit code 2). `--dump` and `--dryrun` do not run setup. Declare setup targets that must run every time with
`command`.

```fsharp
do xakeScript {
    setup ["banner"]
    teardown ["cleanup"]
    command "banner" { do! trace Message "start" }
    command "cleanup" { do! trace Message "end" }
}
```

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
