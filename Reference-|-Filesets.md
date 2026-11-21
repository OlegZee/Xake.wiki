# Working with filesets

A fileset represents rules for collecting a list of files. Filesets are "materialized" on demand — paths are resolved relative to the project root folder.

## Computation expression

The `fileset` builder is the most flexible way to define a fileset:

```fsharp
let sourceFiles = fileset {
    basedir "src"
    includes "**/*.fs"
    includes "**/*.fsx"
    excludes "**/obj/**"
    excludes "**/bin/**"

    // conditional include
    includesif includeTests "test/**/*.fs"

    // fail if no files match
    failonempty true

    // join another fileset
    join commonFiles
}
```

## Operators

```fsharp
// Create a fileset from a pattern
let src = !! "src/*.fs"
// Equivalent
let src' = ls "src/*.fs"

// Add patterns
let allSrc = !! "src/*.fs" + "common/*.fs"

// Exclude patterns
let filtered = !! "src/**/*.fs" - "**/tests.fs"

// Set base directory
let rooted = !! "**/*.fs" @@ "src/core"

// Conditional add
let withTests = !! "src/**/*.fs" +? (includeTests, "test/**/*.fs")

// Combine two filesets
let everything = src + rooted

// Create empty fileset with basedir
let empty = +"src"
```

### Operator summary

| Operator | Description |
| :--- | :--- |
| `!! "pattern"` | Create a fileset from a file mask |
| `ls "pattern"` | Same as `!!` |
| `fs + "pattern"` | Add an include pattern |
| `fs - "pattern"` | Add an exclude pattern |
| `fs ++ "pattern"` | Same as `+` with a pattern |
| `fs -- "pattern"` | Same as `-` with a pattern |
| `fs1 + fs2` | Combine two filesets |
| `fs @@ "dir"` | Set the base directory |
| `fs +? (cond, "pattern")` | Conditional include (also `fs +? (cond, otherFileset)`) |
| `fs -? (cond, "pattern")` | Conditional exclude |
| `+"dir"` | Empty fileset with a base directory |

`++` and `--` take a pattern string, not another fileset. To combine two filesets use `+`, or
`join` in the builder.

The builder operations mirror these: `includes`, `excludes`, `basedir`, `join`, `includefile`,
`excludefile`, `failonempty`, and the conditional pair. Note the two conditionals are **not**
symmetric — `includesif` takes the condition and the pattern as two arguments, while
`excludesif` takes them as a tuple:

```fsharp
fileset {
    basedir "src"
    includesif includeTests "test/**/*.fs"
    excludesif (skipGenerated, "**/*.g.fs")
}
```

## Using in recipes

### getFiles

Evaluates a fileset and records a dependency on the resulting file list. The target will rerun if files are added or removed.

```fsharp
let! files = getFiles <| fileset {
    basedir "src/core"
    includes "**/*.fs"
}
```

### needFiles

Demands files from a file list — the target rebuilds if any file's content changes.

```fsharp
do! needFiles files
```

### dependsOn

Combines `getFiles` and `needFiles` in a single call:

```fsharp
do! dependsOn !! "src/**/*.fs"

do! dependsOn <| fileset {
    basedir "src/core"
    includes "**/*.fs"
}
```

## Pattern syntax

Masks follow the [pattern grammar](Reference-%7C-Patterns). In short:

| Pattern | Matches |
| :--- | :--- |
| `*.fs` | All `.fs` files in the base directory |
| `**/*.fs` | All `.fs` files recursively |
| `src/*/main.fs` | `main.fs` in any immediate subdirectory of `src` |
| `src/**` | every file below `src` (since 4.0; in 3.x it listed directories) |
| `src/**/` | the directories below `src` |
| `src/{core,tools}/*.cs` | alternatives |
| `lib[0-9].dll` | a character class (since 4.0: also in masks) |
| `obj/` as an exclude | everything below `obj` (since 4.0) |
| `..` | Parent directory |

> Write `/` on every OS. `\` as a separator still works but warns (XP110). `( ) [ ] { } |` are
> reserved: escape a literal one with `\`, for example `!! @"src/a\[test.c"`, or build the mask with
> `PatternAst.escapePath`. A mask that does not parse raises an error with an `XPnnn` code when it
> is created. Results of a scan are ordered and free of duplicates; `**` does not follow directory
> symlinks.

## Fileset builder operations

| Operation | Description |
| :--- | :--- |
| `basedir "dir"` | Set the base directory for all patterns |
| `includes "pattern"` | Add an include pattern |
| `excludes "pattern"` | Add an exclude pattern |
| `includesif cond "pattern"` | Conditional include |
| `excludesif (cond, "pattern")` | Conditional exclude |
| `join otherFileset` | Merge another fileset |
| `includefile fileInfo` | Read patterns from a file as includes |
| `excludefile fileInfo` | Read patterns from a file as excludes |
| `failonempty true` | Fail if no files match |
| `casesensitive` | *Since 5.0.* Search case-sensitively (`FilesetOptions.CaseSensitive`) |

## Case

*Since Xake 5.0*

Filesets **ignore case by default on every OS**: `!! "src/*.CS"` also lists `a.cs`. On Windows and macOS this is as before; on Linux
filesets become case-insensitive. Add `casesensitive` to search with ordinal comparison:

```fsharp
let exact = fileset {
    casesensitive
    includes "src/**/*.cs"
}
```

`Path.matches` ignores case on every OS as well. [Rules](Reference-%7C-Rules#case), targets and `File` do not: they are ordinal everywhere, with
no option, so on Linux `A.cs` and `a.cs` are two files. Two spellings of one file in a run are an error for targets and a warning otherwise.