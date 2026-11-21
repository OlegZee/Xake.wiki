# Command-line interface

Xake scripts accept arguments after a double `--` separator — once for `dotnet fsi` and once for Xake:

```
dotnet fsi build.fsx -- -- [options] [targets...]
```

## Examples

```bash
# Run default target
dotnet fsi build.fsx

# Run specific targets sequentially
dotnet fsi build.fsx -- -- clean build test

# Run targets in parallel using semicolons
dotnet fsi build.fsx -- -- "build;test"

# Pass variables
dotnet fsi build.fsx -- -- build -d Version=1.2.3

# Dry run
dotnet fsi build.fsx -- -- build --dryrun

# Why does this rule build that file?
dotnet fsi build.fsx -- -- -d EXPLAIN_RULE=out/app.dll
```

## Options

| Flag | Description |
|------|-------------|
| `-h`, `--help` | Display help screen including typed variable schema. `/h`, `/help`, `/?` and `-?` also work |
| `-t <count>` | Number of parallel worker threads. Default: CPU core count |
| `-r <path>` | Override the project root path. Default: current directory |
| `-ll <level>` | Console log level. Default: `Normal` |
| `-fl <path>` | Log file path. Default: `build.log` |
| `-fll <level>` | Log file verbosity level. Default: `Chatty` |
| `-d <name>=<value>` | Define a script variable |
| `--dryrun`, `--dry-run` | Print dependency graph and time estimates without building |
| `--dump` | Print recorded dependency graph from last build |
| `--resetdb` | Reset the build database before starting |
| `--progress`, `-p` | Display progress indicator (the default) |
| `--noprogress`, `-p-` | Disable progress indicator |
| `-nologo` | Suppress the version banner |
| `--content-cutoff=off` | *Since 5.0.* Decide as Xake 4.0 does: a moved file time is a change, nothing is hashed. See [Content cut-off](Reference-%7C-Content-Cutoff) |
| `--schedule=as-requested` | *Since 5.0.* Start ready tasks in the order of request, not the longest chain first. See [Scheduling](#scheduling) |

Option names are not case-sensitive (`-LL` works as `-ll`). Every short flag also accepts a `/`
prefix (`/t`, `/r`, `/ll`, `/fl`, `/fll`, `/d`). An unrecognized option is reported as
`Option '<name>' is unrecognized` and then skipped — it does not stop the build.

Operations in the script win over these options: `consolelog` over `-ll`, `filelog` over
`-fl`/`-fll`, `rootdir` over `-r`, `var` over `-d`. See [Settings](Reference-%7C-Settings).

## Log levels

`Silent`, `Quiet`, `Normal`, `Loud`, `Chatty`, `Diag` — see
[Settings](Reference-%7C-Settings#verbosity-levels) for what each level shows. The level names
are case-sensitive. An unknown level does not stop the run: Xake prints

```
Failed to parse 'console verbosity' due to invalid verbosity: diag. Expected one of Silent | Quiet | Normal | Loud | Chatty | Diag
```

and keeps the previous level.

## Target execution order

Targets listed as separate arguments run sequentially:

```
dotnet fsi build.fsx -- -- build test deploy
```

Use semicolons to run targets in parallel:

```
dotnet fsi build.fsx -- -- "build;test" deploy
```

Here `build` and `test` run in parallel, then `deploy` runs after both complete. Quote the group,
because most shells treat `;` as the end of a command. A `|` works as a separator too:

```
dotnet fsi build.fsx -- -- "build|test" deploy
```

When no target is given at all, Xake logs `No target(s) specified. Defaulting to 'main'` and
builds `main`. A `want` declared in the script supplies the default instead, but command-line
targets always take precedence over it (since 3.14 there is no `wantOverride`: it was removed).

> If parallel targets have dependencies between them, Xake serializes the dependent ones
> automatically, and a target asked for twice is built once.

## Variables

Pass variables with `-d`:

```
dotnet fsi build.fsx -- -- build -d Version=1.2.3 -d Config=Release
```

Both `=` and `:` separators work: `-d Version=1.2.3` and `-d Version:1.2.3`. Variable names are
case-sensitive. Since 4.0 `-d` names the variable's command-line name (`cliArg`, else its key); a
variable can also come from the environment as `XAKE__<KEY>`, see
[Variables](Reference-%7C-Variables).

When a script uses [typed variables](Reference-%7C-Variables) with `varschema`, `--help` lists all declared variables:

```
Script variables:
  $ACME_API_TOKEN [string] (required) (secret) — API token
  -d Config=<value> [string], env: XAKE__CONFIG, default: "Debug" — Build configuration
  $NUGET_KEY [string] — NuGet API key
  -d Version=<value> [string] (required), env: XAKE__VERSION
```

A secret variable shows "(secret)" and never a default. A `-d` for a secret variable stops the run
(4.0; it was a warning), because secrets come from the environment as `XAKE__<KEY>`. See
[Secret variables](Reference-%7C-Variables#secret-variables).

### Variables Xake reads itself

| Variable | Effect |
|----------|--------|
| `-d EXPLAIN_RULE=<target>` | Print the rules that match the target, their specificity and the winner. See [Rule selection](Reference-%7C-Rules#explaining-the-choice) |

The .NET tasks read more variables; see [Dotnet variables](Reference-%7C-Dotnet-Variables).

## Scheduling

*Since Xake 5.0*

With `-t <count>` workers, more tasks can be ready than may run. Xake starts first the one with the **longest expected remaining chain**: its
own time plus the longest chain of its dependents, from the times of the last run. The same order applies to tasks waiting for a
[resource](Reference-%7C-Resources) and to the targets of one `need [..]`. Without history (a first build) the order is the order of request.

```
dotnet fsi build.fsx -- -- --schedule=as-requested
```

`--schedule=as-requested` (`ExecOptions.Schedule = AsRequested`) keeps the order of request. The banner and the
[run summary](Reference-%7C-Content-Cutoff#run-summary) name the mode (`critical-path` or `as-requested`).

## Build database

The `.xake` file in the project root stores the dependency graph and build state. It enables incremental builds by skipping targets whose dependencies have not changed.

* `--dryrun` — shows what would be rebuilt based on current state
* `--dump` — shows all recorded dependencies from the last build, with epochs (since 5.0)
* `--resetdb` — clears the database, forcing a full rebuild; it runs under the database lock (since 5.0)

`--dump` and `--dryrun` append nothing to the database.

Neither `--dump` nor `--dryrun` shows the values of secret variables: the database holds only
whether a secret is set, or a salted hash of it.

The database format is `0.7` since Xake 5.0 (`0.6` from 3.13). Databases of formats `0.4` to `0.6`, written by earlier
releases, are read and upgraded when opened (a run with no change after the upgrade rebuilds nothing); older ones are discarded.
Xake 4.x cannot read a `0.7` database: it recreates it and rebuilds everything. The legacy reader for `0.4`-`0.6` will be removed in a
later release.

Since 5.0:

* The database stores paths relative to the project root, so a moved or copied project folder keeps its database.
* A second Xake run on the same database waits up to 30 s, then fails: "another Xake run uses this database (.xake.lock)". The same
  holds for a recipe that starts Xake on the project root of the running build.
* On Linux a fileset recorded by Xake 4.x is rescanned ignoring case after the upgrade ([case rules](Reference-%7C-Filesets#case)): where
  the disk has names differing only in case, its dependent reruns once.

> Do not commit `.xake`. Delete it, or run with `--resetdb`, if you observe stale build behavior
> after changing your script.
