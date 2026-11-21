# Built-in functions

These functions are available inside `recipe { ... }` blocks. All require `do!` or `let!` syntax.

## trace

Writes a message to the build log at the specified level.

```fsharp
do! trace Message "Build started"
do! trace Info "Compiling %s v%s" name version
do! trace Error "Failed: %s" errorMessage
```

Levels: `Message`, `Error`, `Command`, `Warning`, `Info`, `Debug`, `Verbose`, `Never`.

## need

Demands targets to be built. Pauses execution until all are ready. Records dependencies.

```fsharp
do! need ["lib.dll"; "utils.dll"]
```

## needFiles

Same as `need` but accepts a `Filelist` instead of strings.

```fsharp
let! files = getFiles !! "src/**/*.fs"
do! needFiles files
```

## needSequentially

Demands targets one at a time, waiting for each to complete before starting the next.

```fsharp
do! needSequentially ["build"; "test"; "deploy"]
```

## getFiles

Evaluates a fileset to a file list and records a dependency on the result. The target reruns when files are added or removed.

```fsharp
let! files = getFiles <| fileset {
    basedir "src"
    includes "**/*.fs"
}
```

## dependsOn

Combines `getFiles` and `needFiles` — evaluates the fileset and demands all matching files.

```fsharp
do! dependsOn !! "src/**/*.fs"
```

## getTargetFile

Get the current target's file. Only works for file rules. `Name` is the absolute path with `/` separators on every OS (Xake's own form);
`File.getSysFileName` gives the OS form (`\` on Windows) for command lines and tools.

```fsharp
let! file = getTargetFile()                 // File
let name = file.Name                        // "/work/proj/out/a.dll"
let osPath = File.getSysFileName file       // "C:\work\proj\out\a.dll" on Windows
```

*Since Xake 5.0:* `getTargetFullName()`, `File.getFullName` and the `FullName` property are deprecated aliases of `File.getSysFileName` and
produce warning FS0044; they will be removed in a later release. `File.undefined` is removed (use `File option`). `File.display`,
`File.comparer` and `File.getFileInfo` (a new `FileInfo` per call) are new. `File.make` normalises its argument: a trailing separator is dropped
and, on Windows, `\` becomes `/`. Files compare ordinally ([Rules](Reference-%7C-Rules#case)).

## getTargetFiles

Get all target files for multi-file rules. It returns a `File list`, so destructure it with a
`match` — the terse `let! [a; b] = ...` form compiles but warns about an incomplete pattern.

```fsharp
let! files = getTargetFiles()
match files with
| [exeFile; xmlFile] ->
    do! trace Info "building %s and %s" exeFile.Name xmlFile.Name
| _ ->
    failwith "expected exactly two targets"
```

## matched, getRuleMatches

*`matched` since Xake 5.0*

Extract named capture groups from the rule pattern. They work for file and phony rules alike. `m["name"]` and `m?name` fail the task when the
pattern has no group of that name, listing the groups it has.

```fsharp
target "(dir:*)/(file:*).fs" {
    let! m = matched
    let! allMatches = getRuleMatches()  // Map<string,string>
    do! trace Info "%s/%s.fs (%i matches)" m?dir m["file"] allMatches.Count
}
```

`m.TryFind "name"` returns an option and `m.Names` lists the groups. `getRuleMatch "name"` is **obsolete** since 5.0 (it returns `""` for an
unknown name): use `matched`.

## hasRule

*Since Xake 4.0*

Whether a rule would build a target (resolved as `need` resolves it), without building it.

```fsharp
let! known = hasRule "out/a.dll"
```

## getVar

Gets a script variable value and records a dependency.

```fsharp
let! version = getVar "VERSION"  // string option
```

> For new code, prefer [typed variables](Reference-%7C-Variables) over `getVar`.

## getEnv

Gets an environment variable value and records a dependency.

```fsharp
let! user = getEnv "USERNAME"  // string option
```

> For new code, prefer [typed variables](Reference-%7C-Variables) with `Var.env`. A name
> declared secret is recorded and masked as a
> [secret](Reference-%7C-Variables#secret-variables) even when read with `getEnv` or `getVar`.

## getCtxOptions

Gets the script execution options.

```fsharp
let! opts = getCtxOptions()
let root = opts.ProjectRoot
```

## alwaysRerun

Forces the target to rebuild regardless of dependencies.

```fsharp
do! alwaysRerun()
```

## withResource, allowNeed, runDetached

Concurrency helpers, described on [Resources](Reference-%7C-Resources) and
[Delegated](Reference-%7C-Delegated):

```fsharp
do! withResource downloads 1 (recipe { do! sh "curl -O https://example.com/a.zip" { () } })
do! runDetached (recipe { do! awaitRemoteResult() })
```

`need` of a rule target inside `withResource` fails; `allowNeed` lifts that check for a block.