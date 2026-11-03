# Rm — delete files

Deletes files, directories, and filesets.

> `del` is an alias for `rm`.

## Delete a file

```fsharp
do! rm {file "output.txt"}
```

Delete by mask:

```fsharp
do! rm {file "temp*.txt"}
```

## Delete a directory

Removes a directory with all its contents:

```fsharp
do! rm {dir "out"}
```

## Delete a fileset

> Since Xake 4.0. A fileset or a mask string can stand on its own line in the block.

```fsharp
do! rm { !!"out/*.*" -- "out/keep.txt" }
```

A string entry is a file mask, like `file`; use `dir` for directories. Entries mix with the
operations in any order:

```fsharp
do! rm { dir "obj"; !!"out/**/*.cache"; "*.tmp"; verbose }
```

The longer form with `files` still works:

```fsharp
do! rm {
    files (fileset {
        basedir "out"
        includes "**/*.cache"
    })
}
```

## Several targets in one block

> Since Xake 3.10.1. Before, each `dir`/`file`/`files` replaced the previous one.

`dir`, `file` and `files` may repeat and combine. They are applied in the order written, and a
path an earlier target already removed is skipped:

```fsharp
command "clean" {
    do! rm {
        dir "out"
        dir "obj"
        file "*.tmp"
    }
}
```

## Verbose output

Log each deleted file:

```fsharp
do! rm {dir "out"; verbose}
```

## Operations

| Operation | Description |
|-----------|-------------|
| `file "mask"` | Delete files matching the mask |
| `dir "path"` | Delete a directory recursively (a mask selects several) |
| `files fileset` | Delete files from a fileset |
| `!!"mask" -- "mask"` (4.0) | A fileset on its own line: delete its files |
| `"mask"` (4.0) | A string on its own line: same as `file "mask"` |
| `verbose` | Log each deleted item |

Paths are relative to the project root.

## The settings record

Code that builds the settings as a record calls `Rm` with an `RmArgs`. Since 3.10.1 the targets
are one list:

```fsharp
do! Rm { RmArgs.Default with targets = [RmTarget.Dir "out"; RmTarget.File "*.tmp"] }
```

Qualify the cases (`RmTarget.Dir`): `Dir` and `File` are also cases of `CpSource`.
