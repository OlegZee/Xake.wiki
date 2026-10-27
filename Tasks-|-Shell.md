# Shell — execute system commands

Xake provides three builders for running shell commands, each with different defaults.

## Builders

### sh — recommended

Fails on non-zero exit code by default. Returns `unit` for simple `do!` usage.

```fsharp
do! sh "dotnet build -c Release" { () }

do! sh "dotnet" {
    args ["build"; "src/core"; "-c"; "Release"]
    workdir "src"
}
```

`{ () }` is the empty settings block. The shorter `{}` also works, but only from F# 9 onward;
`{ () }` compiles on every SDK the package supports.

### shellCmd — returns the exit code

Same operations as `sh`, but it does **not** fail on a non-zero exit code — it returns the code
for the caller to inspect.

```fsharp
let! exitCode = shellCmd "dotnet" { args ["sdk"; "check"] }
if exitCode <> 0 then
    do! trace Warning "sdk check reported %i" exitCode
```

### shell — the command is an operation

The command itself is given by the `cmd` operation rather than as an argument. Like `shellCmd`
it returns the exit code and does not fail by default.

```fsharp
let! exitCode = shell {
    cmd "make"
    args ["-j4"]
    workdir "native"
}
```

## Operations

| Operation | Description |
|-----------|-------------|
| `cmd "command"` | Set the command to execute |
| `args ["a"; "b"]` | Append a list of arguments |
| `arg "value"` | Append a single argument |
| `workdir "path"` | Set the working directory |
| `failonerror` | Fail the build on non-zero exit code |
| `useclr` | Run under mono on non-Windows platforms |
| `logprefix "prefix"` | Set a prefix for log messages |
| `stdout handler` | Attach an additional stdout line handler |
| `stderr handler` | Attach an additional stderr line handler |
| `env ("NAME", "value")` / `envs [..]` | Set one or several environment variables |
| `stdoutlevel f` | Choose the log `Level` for each stdout line |
| `erroutlevel f` | Choose the log `Level` for each stderr line |
| `captureOutput dest` | Route output to a file, the log, or a handler (see below) |

### Arguments are not quoted

`args` and `arg` are joined with a space as they are; Xake adds no quotes. An argument that
contains spaces, such as a path, needs quotes from the script:

```fsharp
let file = "My Documents/report.txt"
do! sh "cat" { arg $"\"{file}\"" }
```

### Secrets in the settings

The settings of a command, including `args` and `env`, are logged at `Debug` level. The values of
[secret variables](Reference-%7C-Variables#secret-variables) are masked as `***` there and in the
tool's output. Pass secrets through `env`/`envs` rather than `args`: the tool itself may echo its
arguments in a form Xake does not recognise.

## Capturing output

### result — exit code

Use `result` to explicitly get the exit code from `sh` or `shellCmd`:

```fsharp
let! exitCode = sh "dotnet --version" { result }
```

### output — stdout lines

Capture stdout as a `string list`:

```fsharp
let! lines = sh "dotnet --list-sdks" { output }
for line in lines do
    do! trace Info "SDK: %s" line
```

### result + output

Capture both exit code and stdout:

```fsharp
let! exitCode, lines = sh "git status --porcelain" { result; output }
// or equivalently:
let! exitCode, lines = sh "git status --porcelain" { resultAndOutput }
```

### captureOutput — routing output

`captureOutput` routes the process output to explicit destinations. Multiple calls accumulate,
and a list can be passed to add several at once.

```fsharp
type CaptureStream = Stdout | Stderr | Both

type OutputDest =
    | ToLog        of CaptureStream * (string -> Level)   // reroute to the Xake log
    | ToFile       of CaptureStream * string              // write to a file (overwrite)
    | ToFileAppend of CaptureStream * string              // write to a file (append)
    | ToHandler    of CaptureStream * (string -> unit)    // call a handler per line
```

```fsharp
// stdout to a file, stderr still goes to the log
do! sh "dotnet build" {
    captureOutput (ToFile (Stdout, "out/dotnet-build.txt"))
}

// both streams appended to one file
do! sh "dotnet test" {
    captureOutput (ToFileAppend (Both, "out/ci.txt"))
}

// a handler per line, and several destinations at once
do! sh "dotnet --list-sdks" {
    captureOutput [ToHandler (Stdout, printfn "SDK: %s"); ToLog (Stderr, fun _ -> Warning)]
}
```

Routing a stream with `ToLog` replaces its default logging rather than duplicating it.
`ToFile`, `ToFileAppend` and `ToHandler` only add a destination. `ToFile` truncates the file,
`ToFileAppend` appends to it; the file is closed when the process exits. Do not name the file
`build.log`: that is the default [file log](Reference-%7C-Settings#logging).

## Defining reusable commands

```fsharp
let dotnet arglist = sh "dotnet" { args arglist; failonerror }

// Usage:
do! dotnet ["build"; "src/core"; "-c"; "Release"]
do! dotnet ["test"; "src/tests"]
```

## Platform behavior

On Windows, commands that are not `.exe` files are automatically wrapped with `cmd.exe /c`. The `useclr` operation prefixes the command with `mono` on non-Windows platforms.

## Error handling

`sh` fails on non-zero exit code by default. `shell` and `shellCmd` do not — use `failonerror` to opt in, or check the exit code manually:

```fsharp
// Simplest: let the task fail
do! shell {cmd "make"; failonerror} |> Recipe.Ignore

// Explicit check; FailWhen passes the exit code through, so bind it with let!
let! code = shell {cmd "make"} |> FailWhen Not0 "make failed"

// or discard it
do! shell {cmd "make"} |> CheckErrorLevel |> Recipe.Ignore
```

`shell` and `shellCmd` return the exit code, so `do!` needs `Recipe.Ignore` after them.