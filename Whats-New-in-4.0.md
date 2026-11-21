# What's new in 4.0

Xake 4.0 (released 2026-11-03) is a breaking release. This page lists what changed and what to do
about it. Xake 5.0 followed on 2026-11-21: see [What's new in 5.0](Whats-New-in-5.0). The authoritative notes are the
[release notes](https://github.com/OlegZee/Xake/blob/master/docs/release-notes.md) in the Xake repository.

```fsharp
#r "nuget: Xake, 4.0.0"
```

## Packages

`Xake` is the **engine alone**. The csc, fsc and msbuild tasks (`open Xake.Dotnet`) and the hermetic
library moved to the package `Xake.Dotnet`, developed in
[OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet). A script that uses them adds
`#r "nuget: Xake.Dotnet, 4.0.0"`. The [.NET task pages](Tasks-%7C-Dotnet) of this wiki describe the current behaviour
and point there.

## Patterns

Rule patterns and fileset masks follow one grammar: `{a,b}` alternatives replace `(a|b)`,
`[abc]` classes work in masks, `dir/**` is every file below `dir`, `**/` in a rule takes zero or more
directories, and `( ) [ ] { } |` are reserved and escaped with `\`. Invalid patterns fail with an
`XPnnn` code when the script loads. See [Patterns](Reference-%7C-Patterns).

| 3.x | 4.0 |
|---|---|
| `"(ext:dll\|exe)"` | `"(ext:{dll,exe})"` |
| `"out/a(1).txt"` | `@"out/a\(1\).txt"` |
| `!! "dir/**"` (directories) | every file; `dir/**/` for directories |
| `Path.matchesPattern`, `Fileset.toFileList1` | `Path.matches`, `Fileset.toFileList` |

## Variables

Variables are declared and evaluated once at launch: `var "N" [Env ...; Default ...; Cli ...]`,
`varschema` records, `XAKE__<KEY>` as the implicit environment source, secrets, and errors for a
missing required value, a wrong type or a name defined twice before any target runs. A `Var` read
needs a declaration; `getEnv` reads the live environment. See [Variables](Reference-%7C-Variables).

| 3.15 | 4.0 |
|---|---|
| a `Var.*` read without a declaration | declare the key in `varschema`, or use `getVar` / `getEnv` |
| `Var.string()` read `BUILD_CONFIG` | reads `XAKE__BUILD_CONFIG`, or `envVar = "BUILD_CONFIG"` |
| a second `var` replaced the first | a name defined twice stops the run |
| `ExecOptions.Vars` | `ExecOptions.ScriptVars` (and `CliVars` for `-d`) |
| the .NET tasks read `NUGET_PACKAGES`, `XAKE_CSC_JOBS`, ... | `var "NUGET_PACKAGES" [Env "NUGET_PACKAGES"]`, or `-d` |

## Typed targets

`Target<'G>`, `Target<'G, 'O>` and `Command<'G>` in `Xake.Typed`: rule patterns whose groups are the
fields of a record, with generated paths for `need`. See [Typed targets](Reference-%7C-Typed-Targets).

## `command`, `target` and `targets`

The rule builders `command`, `target` and `targets` are the way to write rules in 4.0:

```fsharp
command "clean" { do! rm { dir "out" } }           // older: "clean" => rm { dir "out" }
target "out/a.txt" { do! writeText "a" }           // older: "out/a.txt" ..> writeText "a"
targets ["out/a.o"; "out/a.d"] { do! cc() }        // older: [..] *..> cc()
command "main" { do! need ["a"; "b"] }             // older: "main" <== ["a"; "b"]
```

The operators `=>`, `..>`, `*..>`, `<==` and `<<<` still compile without a warning and are not
deprecated. One difference: `command` adds `AlwaysRerun`, a phony `=>` does not, so a rule that
relied on skipping stays a `=>` for now. See
[Typed targets](Reference-%7C-Typed-Targets#phony-command-and-the-older-).

## Shorter `rm` and `cp`

A fileset or a mask string can stand on its own line in `rm` and `cp`; the old forms still work.
See [Tasks | Rm](Tasks-%7C-Rm) and [Tasks | Cp](Tasks-%7C-Cp).

```fsharp
do! rm { !!"out/*.*" -- "out/keep.txt" }
do! cp { !!"bin/*.dll"; todir "deploy" }
```

## Migration checklist

1. Reference `Xake` 4.0.0, and `Xake.Dotnet` 4.0.0 if the script uses `csc`, `fsc` or `msbuild`.
2. Load the script and read the `XPnnn` errors: escape literal `( ) [ ] { } |`, spell alternatives
   `{a,b}`, and read the warnings in `build.log`.
3. Declare every key that a recipe reads through `Var.*`; pass credentials as `XAKE__<KEY>`, not `-d`.
4. Rename `ExecOptions.Vars` to `ScriptVars`, `toFileList1` to `toFileList`.
5. A target that read a `Var` or a secret rebuilds once; the database format is unchanged.
