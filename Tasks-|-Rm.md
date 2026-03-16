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

```fsharp
do! rm {
    files (fileset {
        includes "samplefile*"
    })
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
| `dir "path"` | Delete a directory recursively |
| `files fileset` | Delete files from a fileset |
| `verbose` | Log each deleted item |