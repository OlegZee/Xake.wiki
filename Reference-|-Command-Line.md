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
dotnet fsi build.fsx -- -- build;test

# Pass variables
dotnet fsi build.fsx -- -- build -d Version=1.2.3

# Dry run
dotnet fsi build.fsx -- -- build --dryrun
```

## Options

| Flag | Description |
|------|-------------|
| `-h`, `--help` | Display help screen including typed variable schema. `/h`, `/help`, `/?` and `-?` also work |
| `-t <count>` | Number of parallel worker threads. Default: CPU core count |
| `-r <path>` | Override the project root path. Default: current directory |
| `-ll <level>` | Console log level |
| `-fl <path>` | Log file path |
| `-fll <level>` | Log file verbosity level |
| `-d <name>=<value>` | Define a script variable |
| `--dryrun`, `--dry-run` | Print dependency graph and time estimates without building |
| `--dump` | Print recorded dependency graph from last build |
| `--resetdb` | Reset the build database before starting |
| `--progress`, `-p` | Display progress indicator |
| `--noprogress`, `-p-` | Disable progress indicator |
| `-nologo` | Suppress the version banner |

Every short flag also accepts a `/` prefix (`/t`, `/r`, `/ll`, `/fl`, `/fll`, `/d`). An
unrecognized option is reported as `Option '<name>' is unrecognized` and then skipped — it does
not stop the build.

## Log levels

`Silent`, `Quiet`, `Normal`, `Loud`, `Chatty`, `Diag` — see
[Settings](Reference-%7C-Settings#verbosity-levels) for what each level shows. The names are
case-sensitive, and an unknown level aborts the run.

## Target execution order

Targets listed as separate arguments run sequentially:

```
dotnet fsi build.fsx -- -- build test deploy
```

Use semicolons to run targets in parallel:

```
dotnet fsi build.fsx -- -- build;test deploy
```

Here `build` and `test` run in parallel, then `deploy` runs after both complete. A `|` works as
a separator too, which is handy when the shell would eat the semicolon:

```
dotnet fsi build.fsx -- -- "build|test" deploy
```

When no target is given at all, Xake logs `No target(s) specified. Defaulting to 'main'` and
builds `main`. A `want` declared in the script supplies the default instead, but command-line
targets take precedence over it — unless the script uses `wantOverride`, which wins over both.

> If parallel targets have dependencies between them, Xake serializes the dependent ones automatically.

## Variables

Pass variables with `-d`:

```
dotnet fsi build.fsx -- -- build -d Version=1.2.3 -d Config=Release
```

Both `=` and `:` separators work: `-d Version=1.2.3` and `-d Version:1.2.3`.

When a script uses [typed variables](Reference-%7C-Variables) with `varschema`, `--help` lists all declared variables:

```
Script variables:
  -d Config=<value> [string], default: "Debug" — Build configuration
  -d Version=<value> [string] (required)
  $NUGET_KEY [string] — NuGet API key
```

## Build database

The `.xake` file in the project root stores the dependency graph and build state. It enables incremental builds by skipping targets whose dependencies have not changed.

* `--dryrun` — shows what would be rebuilt based on current state
* `--dump` — shows all recorded dependencies from the last build
* `--resetdb` — clears the database, forcing a full rebuild

> Delete `.xake` manually if you observe stale build behavior after changing your script.