# Cp — copy files

Copies files, directories, and filesets to another location.

> `copy` is an alias for `cp`.

## Copy files by mask

```fsharp
do! cp {file "bin/*.exe"; todir "deploy"}
```

> The `file` option accepts file masks. Files from a `file` source are always copied flat,
> into `todir` itself.

## Copy a directory

Recursively copies a directory and its contents, preserving folder structure:

```fsharp
do! cp {dir "bin"; todir "deploy"}
```

This creates `deploy/bin/...`.

## Flatten

Copies files without preserving directory structure:

```fsharp
do! cp {dir "bin"; todir "deploy"; flatten}
```

## Using filesets

> Since Xake 4.0. A fileset or a mask string can stand on its own line in the block.

```fsharp
do! cp { !!"bin/*.dll" -- "bin/*.Tests.dll"; "README.md"; todir "deploy" }
```

A fileset entry is the same as `files`, a string entry the same as `file` (flat). Entries mix
with the operations in any order. The longer form gives full control of the fileset:

```fsharp
do! cp {
    files (fileset {
        basedir "bin"
        includes "*.exe"
        includes "*.dll"
    })
    todir "deploy"
}
```

`cp` preserves directory structure relative to the fileset's `basedir`.

## Several sources in one block

> Since Xake 3.10.1. Before, each `dir`/`file`/`files` replaced the previous one.

`dir`, `file` and `files` may repeat and combine. Sources are copied in the order written, each
keeping its own path rule: a `file` source is flattened, `dir` and `files` keep their relative
paths unless `flatten` is set.

```fsharp
do! cp {
    dir "bin"
    dir "content"
    file "README.md"
    todir "deploy"
}
```

Existing files are not overwritten unless `overwrite` is given.

## Operations

| Operation | Description |
|-----------|-------------|
| `file "mask"` | Copy files matching the mask, flat |
| `dir "path"` | Copy a directory recursively |
| `files fileset` | Copy files from a fileset |
| `!!"mask" -- "mask"` (4.0) | A fileset on its own line, same as `files` |
| `"mask"` (4.0) | A string on its own line, same as `file "mask"` |
| `todir "path"` | Target directory |
| `flatten` | Do not preserve directory structure of `dir` and `files` sources |
| `verbose` | Log each copied file |
| `overwrite` | Overwrite existing files |
| `dryrun` | Log without copying |

Every copied file is recorded as a dependency of the target being built.

## The settings record

Code that builds the settings as a record calls `Cp` with a `CpArgs`. Since 3.10.1 the sources
are one list, `sources`, in place of the `dir`, `file` and `files` fields:

```fsharp
do! Cp { CpArgs.Default with sources = [CpSource.Dir "bin"; CpSource.File "README.md"]; todir = "deploy" }
```

Qualify the cases (`CpSource.Dir`): `Dir` and `File` are also cases of `RmTarget`.

## Other copy functions

### copyFile

Copies a single file to a specific path:

```fsharp
do! copyFile "src/App.config" "bin/App.exe.config"
```

### copyFrom

Copies a file to the current target:

```fsharp
target "bin/app.config" { do! copyFrom "src/App.config" }
```
