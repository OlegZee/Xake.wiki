# What's new in 5.0

Xake 5.0.0 and Xake.Dotnet 5.0.0 were released on 2026-11-21. Xake 5.0 is a breaking release: paths
are compared as they are written, the database format changed, and file rules gained a header. This
page lists what changes and what to do about it. The authoritative notes are the release notes of
[Xake](https://github.com/OlegZee/Xake/blob/dev/docs/release-notes.md) and
[Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/release-notes.md).

```fsharp
#r "nuget: Xake, 5.0.0"
#r "nuget: Xake.Dotnet, 5.0.0"   // only for csc, fsc, msbuild, resgen and the hermetic library
```

## Paths and `File`

`File.Name` is the absolute path, with `/` separators on every OS. `File.make` normalises: a trailing
separator is dropped and, on Windows, `\` becomes `/`. The engine's own output (log, `--dump`) shows
paths relative to the project root.

| 4.0 | 5.0 |
|---|---|
| `File.undefined` | removed; use `File option` |
| `file.FullName`, `File.getFullName`, `getTargetFullName()` | deprecated (warning FS0044); use `File.getSysFileName file` for command lines and tools, `file.Name` for Xake's own form |
| a path string that Xake hands out, `ProjectRoot` included | always with `/` |

New: `File.display`, `File.comparer`, `File.getFileInfo` (a new `FileInfo` per call). See
[Built-in functions](Tasks-%7C-Inner-functions#gettargetfile-getsysfilename).

## Case rules

`File`, `Target` and rule matching are **ordinal** on every OS: on Linux `A.cs` and `a.cs` are two
files (they were one); on Windows and macOS rule masks become case-sensitive. **Filesets** ignore
case by default on every OS (so on Linux they become case-insensitive); `casesensitive` in
`fileset { }` restores a case-sensitive search. Two spellings of one file in a run are an error for
targets and a warning otherwise. See [Filesets](Reference-%7C-Filesets#case) and
[Patterns](Reference-%7C-Patterns#case).

## The rule header

A file rule's `recipe { }` may start with declarations that the engine reads when the script loads:

```fsharp
"out/(n:*).dll" ..> recipe {
    also  "out/(n:*).pdb"            // a side output of this rule
    needs "obj/(n:*).rsp"            // static input, built before the body
    requires cscLock                 // a lock held around the body
    let! m = matched
    do! need [ $"src/{m?n}.cs" ]     // a dynamic need, as before
}
```

`noContentCutoff` and `contentCutoff` set how the outputs take part in the
[content cut-off](Reference-%7C-Content-Cutoff). A header can be shared: `ruleHeader ["n"] { .. }` and
`including h`. Every file-rule form takes a header (`..>`, `*..>`, `..?>`, `target`, `targets`, typed
`X.rule`); phony rules do not. A rule with several outputs (`*..>`, `targets`, `also`) must write each of
them, or the build fails naming the missing one. Details: [Rule header](Reference-%7C-Rules#rule-header).

## `matched`

`let! m = matched` works in every recipe, then `m["n"]` or `m?n` (no quotes, so it fits inside
`$"src/{m?cfg}/{m?n}.cs"`). Unlike `getRuleMatch`, an unknown name fails the task and lists the
groups. `getRuleMatch` is obsolete; `getRuleMatches` is unchanged. `Xake.Typed.Matched` is now
`Xake.Matched`. See [Rules](Reference-%7C-Rules#named-capture-groups).

## Content cut-off

A file whose time moved but whose content did not is not a change: a target rebuilt to the same bytes
does not rerun its dependents, and a touched source or a restored `out/` folder costs no rebuild. It
is on by default. Outputs are hashed after every rule, sources when they move. Static `needs` are
built **before** the target is decided. `--content-cutoff=off` gives the 4.0 decisions.

Every run ends with a line like

```
Run summary: targets run 3, skipped 120, tasks 3, cut-off 1, files hashed 4 (12 ms), schedule critical-path
```

See [Content cut-off](Reference-%7C-Content-Cutoff).

## Scheduling and progress

- **Critical path.** When more tasks are ready than `-t` allows, the one with the longest expected
  remaining chain starts first (from the last run's times). `--schedule=as-requested` keeps the order
  of request. See [Command line](Reference-%7C-Command-Line#scheduling).
- **Step times.** Waiting for a resource (`requires`, `requiring`, `withResource`) is `WaitTime`, not
  `OwnTime`, so the sum of `OwnTime` shows the real parallelism.
- **Progress** names the target group (`[2/3 test]`), logs the time of each finished group, and a task
  skipped by content cut-off leaves the estimate.

## Database 0.7

Xake 4.x cannot read it. Databases 0.4-0.6 are upgraded when opened, and the first run after the upgrade
rebuilds nothing. Paths are stored relative to the project root, so a moved or copied project keeps its
database. A second Xake run on the same database waits up to 30 s and then fails ("another Xake run
uses this database (.xake.lock)"). `--dump` shows epochs. On Linux a fileset recorded by Xake 4.x is
rescanned ignoring case after the upgrade: where the disk has names differing only in case, its dependent
reruns once. See [Build database](Reference-%7C-Command-Line#build-database).

## Speed

A run where nothing changed is about as fast as on 4.x (a synthetic build of 1,188 targets: 0.2 s; 4.0:
0.6 s), and opening a large database takes a fraction of what the 5.0 previews needed.

## Other changes

- A statement with a value inside `recipe { }` is an error (it was warning FS0020): `need ["a"]` without
  `do!` built nothing.
- `FileRule` and `MultiFileRule` are one case, `FileRule (outputs, header, recipe)`. Scripts that use the
  operators and builders do not change; code that matches on the cases does.
- `Dependency`: `FileDep` and `TargetDep` carry no stamp, `ArtifactDep` and `ArtifactDep2` are removed.
- `Xake.Storage` is a namespace and the database is engine-internal; the read API is
  `Storage.DbReader.readRecords` / `readDatabase`.
- A recursive recipe may need a return type annotation (FS0041):

```fsharp
let rec f n : Recipe<ExecContext, unit> = recipe { if n < 3 then do! f (n + 1) }
```

## Xake.Dotnet 4.1 - 5.0

Xake.Dotnet versions follow the engine from 5.0. In short:

| Version | What | Page |
|---|---|---|
| 4.1 | WPF projects are recorded; the recorded BAML's references are checked | [Project descriptions](Tasks-%7C-Project-Descriptions) |
| 4.2 | the version as a token in a recorded lock (`VersionToken`, `VersionSuffixes`) | [.NET tasks](Tasks-%7C-Dotnet#hermetic-library) |
| 4.3 | `satellite { }` and recorded satellite assemblies | [Csc](Tasks-%7C-Csc#satellite) |
| 4.4 | legacy (non-SDK) projects through an import overlay; .NET Framework reference assemblies from a package on every OS; `deps.json` versions from the lock; source order independent of the OS | [.NET tasks](Tasks-%7C-Dotnet#hermetic-library) |
| 5.0 | runs on Xake 5; `Out` and `Doc` of the settings records are `File option`; tools get `File.getSysFileName` paths | [Csc](Tasks-%7C-Csc), [Fsc](Tasks-%7C-Fsc) |

The log of the .NET tasks names targets relative to the project root. Filesets of `csc`/`fsc` blocks ignore
case on Linux too. The full list is in the
[Xake.Dotnet release notes](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/release-notes.md).

## Migration checklist

1. Reference `Xake` 5.0.0, and `Xake.Dotnet` 5.0.0 if the script uses `csc`, `fsc` or `msbuild`.
2. Replace `FullName`, `File.getFullName` and `getTargetFullName()` with `File.getSysFileName` (a command
   line) or `Name`. Remove `File.undefined`.
3. Check the case of file names in rules, targets and `File.make`: they are ordinal now. Two spellings of one file
   are an error for targets.
4. Replace `getRuleMatch "n"` with `let! m = matched` and `m["n"]`.
5. Settings records of `Xake.Dotnet`: `Out = Some (File.make "a.dll")`; `None` for no `Out`.
6. A rule with several outputs must write every one; a `need ["a"]` without `do!` is an error now.
7. Add a return type to a recursive recipe if the compiler reports FS0041.
8. Do not run Xake 4.x on the same project folder after the first 5.0 run: it cannot read database 0.7 and
   would rebuild everything. Do not run two Xake builds on one project at the same time.
9. Code that matches on `FileRule`/`MultiFileRule`, `ArtifactDep`, `BuildLog` or `Storage.openDb` is changed (see the
   release notes).
