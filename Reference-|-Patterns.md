# Patterns, masks and paths

Since Xake 4.0 the engine parses rule patterns and fileset masks with **one grammar** (the pattern module,
`Xake.PatternAst`). Always write `/` as the separator, on every OS. The full text is
[Patterns, masks and paths](https://github.com/OlegZee/Xake/blob/master/docs/overview.md#patterns-masks-and-paths).

| Kind | Where | Notes |
|---|---|---|
| rule pattern | `target "out/(name:*).o" { ... }`, `command`, [typed targets](Reference-%7C-Typed-Targets) | matches the whole target path; has named groups |
| fileset mask | `!!`, `ls`, `++`, `--`, `includes`, `excludes` ([Filesets](Reference-%7C-Filesets)) | walked over the file system; no groups; a trailing `/` selects directories |
| local path | `BaseDir`, `@@`, `ProjectRoot`, `</>` | a plain OS path, never a pattern |

## Elements

| Element | Meaning |
|---|---|
| `*` | any run of characters within one segment |
| `?` | exactly one character |
| `**` | as a whole segment: zero or more directories |
| `[abc]` `[a-z]` `[!abc]` | one character from the set, or not from it |
| `{a,b}` | one of the alternatives (may hold `/` and wildcards): `src/{core,tools}/*.cs` |
| `(name:body)` | rule patterns only: a named capture, read with `m["name"]` or `m?name` after `let! m = matched`, or as a typed field |
| `\(` `\)` `\[` `\]` `\{` `\}` `\|` | the literal character |

## Case

*Since Xake 5.0*

Rule patterns (and so targets) are matched **ordinally** on every OS: `out/*.DLL` does not match `out/a.dll`, also on Windows and macOS.
Fileset masks ignore case by default (`casesensitive` in `fileset { }` makes the search ordinal), and so does `Path.matches`. See
[Rules](Reference-%7C-Rules#case) and [Filesets](Reference-%7C-Filesets#case).

## What changed from 3.x

`( ) [ ] { } |` are **reserved**. A bad use is an error when the rule or fileset is created (usually as
the script loads), with a numbered code and the 4.0 spelling in the message:

```
Invalid pattern 'out/a(1).txt' (rule) at character 6: '(' is reserved (Xake 3.x: a regex group); write \( for a literal '(' [XP003]
```

| 3.x | 4.0 |
|---|---|
| `"(ext:dll\|exe)"` | `"(ext:{dll,exe})"` (braces; `|` is error XP003) |
| `"out/a(1).txt"` | `@"out/a\(1\).txt"` to name the file `a(1).txt` (use `@"..."`) |
| `!! "lib[x].dll"` (literal brackets) | a class; write `!! @"lib\[x\].dll"` for literal brackets |
| `**/*.dll` in a rule needed a directory | zero or more directories; `*/**/*.dll` requires one |
| `!! "dir/**"` listed directories | every file below `dir`; `dir/**/` for the directories |
| `-- "obj/"` removed nothing | removes everything below `obj` |
| `!! "*.*"` listed any name | names that contain a `.` |
| a group in a mask (`(x:*)`) | error XP008; use `*` |
| `\` as a separator | still works, warns XP110; write `/` |

`PatternAst.escapePath` turns a real path into a mask; `PatternAst.glob` turns a rule pattern into a
mask. `*`, `?` and `,` have no escape: use `[*]`, `[?]`, `[,]`. Codes `XP0nn` are errors, `XP1nn` are
warnings in the build log (once per pattern); the full tables are in the
[overview](https://github.com/OlegZee/Xake/blob/master/docs/overview.md#error-codes).

The migration table and every other breaking change are in
[What's new in 4.0](Whats-New-in-4.0).
