# Typed targets

*New in Xake 4.0.* `open Xake.Typed` (after `open Xake`) lets a rule declare its pattern once, with
its groups as the fields of an F# record. The rule reads them as `m.fwk` instead of
`getRuleMatch "fwk"`, and the same value generates the paths other rules `need`. A misspelt group is
a compile error, and a record that disagrees with the pattern fails when the script starts. The
string API (`target`, `command`, `getRuleMatch`, and the older operators `..>` and `=>`) is not
deprecated and keeps working.

```fsharp
open Xake
open Xake.Typed

type AsmG = { cfg: string; fwk: string; name: string }
let Asm = Target<AsmG> "out/(cfg:*)/(fwk:*)/(name:*).dll"

type PackG = { lib: string; ver: string }
let Pack = Command<PackG> "pack::(lib:*)::(ver:*)"

do xakeScript {
    Asm.Rule <| fun m -> recipe {
        do! trace Message "building %s for %s" m.name m.fwk
    }
    Pack.Rule <| fun m -> recipe {
        do! need [ Asm.Format { cfg = "Release"; fwk = "net8.0"; name = m.lib } ]
    }
}
```

* `Target<'G>` is a file rule; `Target<'G, 'O>` has several labelled outputs (`Make` gives the
  record of paths); `Command<'G>` is the phony kind and **always runs**.
* `'G` is a record, an anonymous record, `string` (one group) or `unit` (none). Group fields are
  `string`; bare wildcards are the fields `_1`, `_2`, ...
* `Format`, `Paths`, `For` and `Glob` generate paths and filesets from the groups.
* `open Xake.Typed` goes second: `open Xake` brings the logging level `Command` into scope, and
  only the later open makes `Command<_>` the typed command.

Full guide, with all forms, error messages and the migration from the string API:
[typed-targets.md](https://github.com/OlegZee/Xake/blob/dev/docs/typed-targets.md).

## Phony `Command` and the older `=>`

`Command` (the typed `Command<'G>`, or the string `command "name" { }`) is the phony rule of 4.0.
Not a deprecation of the operator: in 4.0 `=>` compiles without a warning and behaves as before.
Moving a `=>` rule to a command **adds `AlwaysRerun`**, so a rule that relied on skipping stays a
`=>` for now.
