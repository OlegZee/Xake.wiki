# Script settings

Settings are specified as operations inside the `xakeScript` computation expression.

```fsharp
do xakeScript {
    filelog "build.log" Diag
    consolelog Verbosity.Quiet
    var "VERSION" "1.0.0"
    want ["build"]

    command "build" { do! trace Message "building" }
}
```

Settings come first, then the rules — both live in the same script body.

The script's operations are applied on top of the [command line](Reference-%7C-Command-Line):
`consolelog` wins over `-ll`, `filelog` over `-fl`/`-fll`, `rootdir` over `-r` and `var` over a
`-d` of the same name. `want` is the exception: command-line targets win over it.

## Operations

### rules, rule, phony

Older ways of adding rules, kept for compatibility. Rules can be written directly in the script
body instead — see [Rules](Reference-%7C-Rules).

```fsharp
rules [
    command "main" { do! need ["build"] }
    command "clean" { do! rm {dir "out"} }
]

rule (command "clean" { do! rm {dir "out"} })

phony "hello" (recipe { do! trace Message "Hi!" })
```

### want

Defines the default target list. Command-line targets always replace it. Since 3.14 `want` also replaces `ExecOptions.Targets`
passed to `xake`/`xakeArgs`, and `wantOverride` (a list that ignored the command line) was removed: use `want`.

```fsharp
want ["main"]
```

### setup

*Since Xake 3.14*

Targets to run sequentially before the build. Several `setup` operations accumulate (a later `teardown` replaces the earlier one). See
[Rules](Reference-%7C-Rules#setup-and-teardown-rules).

```fsharp
setup ["login"]
```

### onSummary

*Since Xake 5.0*

Receives the [run summary](Reference-%7C-Content-Cutoff#run-summary) (targets run and skipped, tasks, cut-off, files hashed) of every run.
An engine has `LastSummary`.

```fsharp
onSummary (fun s -> printfn "%A" s)
```

### var

Defines a script variable: a constant, or a rule with sources (since 4.0). `-d` on the command line and
`XAKE__<NAME>` in the environment override a constant. A name may be defined only once in a script.

```fsharp
var "VERSION" "1.0.0"
var "OUT" [Cli "out"; Default "bin"]
```

See [Variables](Reference-%7C-Variables).

### varschema

*Since Xake 4.0*

Declares typed variables from a record: they are evaluated at launch, listed by `--help` and read in recipes. See [Variables](Reference-%7C-Variables).

```fsharp
varschema vars
```

### ruleMatch

*Since Xake 3.10.1*

Selects how Xake picks among several rules that match one target. The default, `MostSpecific`,
builds with the most specific rule. `LastDeclared` restores the order of Xake 3.10 and earlier and
is **deprecated**. See [Rule selection](Reference-%7C-Rules#rule-selection).

```fsharp
ruleMatch LastDeclared
```

### filelog

Sets the log file name and verbosity level. The level argument is optional and defaults to
`Chatty`. Without this operation the file log is still written: see [Logging](#logging).

```fsharp
filelog "build.log" Diag
filelog "errors.log" Verbosity.Chatty
filelog "build.log"                     // Chatty
filelog "build.log" Silent              // no file log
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
`XakeEngine.StopAsync` in engine mode. See [Rules](Reference-%7C-Rules#setup-and-teardown-rules) and
[Engine](Reference-%7C-Engine).

```fsharp
teardown ["cleanup"; "report"]
```

### start, engine

End an `xakeEngine` block and return a running engine. `engine` is another name for `start`. See
[Engine](Reference-%7C-Engine).

## Logging

A script run logs to two places:

| Log | Default | Change it with |
|-----|---------|----------------|
| Console | level `Normal` | `consolelog`, `-ll <level>` |
| File | `build.log` in the current directory, level `Chatty` | `filelog`, `-fl <path>`, `-fll <level>` |

The file log is **on by default**: every `xakeScript` run rewrites `build.log`. Turn it off with
`filelog "build.log" Silent` (or `-fll Silent`). Add `build.log` to `.gitignore`. An
`xakeEngine` logs nothing by default.

The file log keeps what the console hides at its default level, such as warnings and the
`Info` lines of tools. When a build fails with little on the console, read `build.log` first, or
rerun with `-ll Diag`.

Every logger masks the values of [secret variables](Reference-%7C-Variables#secret-variables)
as `***`, the console and the file log alike (since 3.13).

At the `Info` level every run logs a banner (since 3.14): version, mode, targets, root, database, threads, rule matching, scheduling
(since 5.0), log settings, setup and teardown and the script variables (secrets as `***`). It is in the default `build.log`, not on the
default console. The run ends with a [run summary](Reference-%7C-Content-Cutoff#run-summary) line.

### Progress

While a build runs in a terminal, the console shows a progress line: the percentage done, a
bar, the running tasks as coloured dots and the estimated time left. It is on by default;
`--noprogress` (`-p-`) turns it off. When a script has several target groups (`"build;test" deploy`), the status line names the group
(`[2/3 test]`), each finished group logs its time, and a task skipped by [content cut-off](Reference-%7C-Content-Cutoff) leaves the estimate
(since 5.0).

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
The file log's default, `Chatty`, includes them.
