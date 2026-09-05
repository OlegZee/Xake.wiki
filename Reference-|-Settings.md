# Script settings

Settings are specified as operations inside the `xakeScript` computation expression.

```fsharp
do xakeScript {
    filelog "build.log" Diag
    consolelog Verbosity.Quiet
    var "VERSION" "1.0.0"
    want ["build"]

    "build" => trace Message "building"
}
```

Settings come first, then the rules — both live in the same script body.

## Operations

### rules, rule, phony

Older ways of adding rules, kept for compatibility. Rules can be written directly in the script
body instead — see [Rules](Reference-%7C-Rules).

```fsharp
rules [
    "main" <== ["build"]
    "clean" => rm {dir "out"}
]

rule ("clean" => rm {dir "out"})

phony "hello" (recipe { do! trace Message "Hi!" })
```

### want

Defines the default target list. Overridden by command-line targets if any are specified.

```fsharp
want ["main"]
```

### wantOverride

Sets the target list unconditionally, ignoring command-line targets.

```fsharp
wantOverride ["build"; "test"]
```

### var

Defines a script variable value.

```fsharp
var "VERSION" "1.0.0"
```

### varschema

Registers a typed variable schema for `--help` output and recipe binding. See [Variables](Reference-%7C-Variables).

```fsharp
varschema vars
```

### filelog

Sets the log file name and verbosity level. File logging is off unless this operation is used;
the level argument is optional and defaults to `Chatty`.

```fsharp
filelog "build.log" Diag
filelog "errors.log" Verbosity.Chatty
filelog "build.log"                     // Chatty
```

### consolelog

Sets the console output verbosity. Without this operation the console level is `Normal`; using
it with no argument selects `Chatty`.

```fsharp
consolelog Verbosity.Diag
consolelog Verbosity.Quiet
consolelog                              // Chatty
```

### rootdir

Sets the project root directory. All relative paths in rules and filesets resolve from this directory. Defaults to the current working directory.

```fsharp
rootdir "/tmp/build"
```

### dryrun

Enables dry-run mode — Xake displays the dependency graph and time estimates without executing rules. Same as `--dryrun` CLI flag.

```fsharp
dryrun
```

### noPersist

Disables the `.xake` build database. Every target always rebuilds. Useful for engine mode or CI builds where persistence is not needed.

```fsharp
noPersist
```

### teardown

Registers targets to execute during shutdown — after the build in `xakeScript` mode, during
`XakeEngine.StopAsync` in engine mode. See [Rules](Reference-%7C-Rules#teardown-rules) and
[Engine](Reference-%7C-Engine).

```fsharp
teardown ["cleanup"; "report"]
```

## Verbosity levels

Each level adds message kinds to the one above it:

| Level | Message kinds shown |
|-------|---------------------|
| `Silent` | nothing |
| `Quiet` | `Message`, `Error` |
| `Normal` | adds `Command` — this is the default |
| `Loud` | adds `Warning` |
| `Chatty` | adds `Info` |
| `Diag` | adds `Debug` and `Verbose` |

Note that warnings are **not** shown at `Normal`; `Loud` is the first level that includes them.