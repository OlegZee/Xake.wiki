# Variables

Variables carry the knobs of a build: a configuration, a version, a token. Since Xake 4.0 a
script **declares** them, Xake computes every value **once at launch**, and recipes only read.
This page is the short version; the full reference (errors E-1 to E-12, the banner, tool-author
API) is [variables.md](https://github.com/OlegZee/Xake/blob/master/docs/variables.md).

## Example

```fsharp
open Xake

let vars = {|
    config = Var.string(cliArg = "config") |> withDefault "Debug"   // -d config=Release
    jobs   = Var.int()                                              // int option
    token  = Var.secret<string>() |> required                       // XAKE__TOKEN only, never logged
|}

do xakeScript {
    varschema vars                                          // declares the fields; --help lists them
    var "VERSION" "1.0.0"                                   // a constant
    var "OUT" [Cli "out"; Default "bin"]                    // -d out=..., else $XAKE__OUT, else "bin"
    var "FEED" [Env "ACME_FEED"; Default "https://feed.example/v3"]

    command "main" {
        let! config = vars.config                           // a Var read, by declaration
        let! version = getVar "VERSION"                     // the variable set, string option
        let! home = getEnv "HOME"                           // the live environment
        do! trace Message "%s %A %A" config version home
    }
}
```

```
dotnet fsi build.fsx -- -- main -d config=Release -d VERSION=2.0.0
XAKE__TOKEN=s3cret dotnet fsi build.fsx -- -- main
dotnet fsi build.fsx -- -- --help        # lists the fields and rules, evaluates nothing
```

## Two ways to declare

* **A constant**, `var "N" "v"`, is a value the script states.
* **A rule**, `var "N" [sources]`: the sources are tried in list order and the first defined wins.

| Source | Meaning |
|---|---|
| `Env "X"` | the environment variable `X`, when present |
| `Default "v"` | always defined |
| `Cli "ext"` | not a value: the command-line name is `ext` (`-d ext=...`) |
| `Secret` / `SecretHashed` | not a value: the name is a [secret](#secret-variables) |

**`varschema`** imports typed fields from a record or an anonymous record. It is the same record
that serves `--help`, the launch evaluation and the reads.

| Factory | Reads |
|---|---|
| `Var.string` / `int` / `bool` / `create<'t>` | `-d` and the environment |
| `Var.env<'t>(envVar = ...)` | the environment only; `-d` of it stops the run |
| `Var.arg<'t>(cliArg = ...)` | `-d` only, no environment source |
| `Var.secret<'t>(envVar = ...)` | the environment only, a secret |

All take the optional `name`, `cliArg`, `envVar` and `description` (`Var.env`, `Var.arg` and
`Var.secret` a subset). Modifiers: `required`, `withDefault v`, `describe "text"`, `secret`,
`secretHashed`. The type in a recipe is `'t option`, or `'t` after `required` or `withDefault`.

## The environment: `XAKE__<KEY>`

*Since Xake 4.0*

A declaration that names no environment variable of its own reads `XAKE__<KEY>` first, where
`<KEY>` is its key in UPPER_SNAKE case (`buildConfig` gives `XAKE__BUILD_CONFIG`, `CONFIG` gives
`XAKE__CONFIG`). An explicit `Env "X"` or `envVar = "X"` replaces it. Xake never scans the
environment: only declared names (and constants) are read, and a constant `var "N" "v"` is
overridden by `XAKE__N`. Two keys with the same implicit name stop the run (E-12).

## Value order

1. per-demand values of the engine (`Demand(target, vars)`);
2. `-d NAME=value` (the last wins);
3. the script's one definition (a constant), unless `XAKE__N` is set;
4. the declaration's sources in list order.

Every error (a required value missing, a wrong type, a name defined twice, `-d` of a secret) is
collected and printed before any target runs; the exit code is 2.

## Reading

| Read | Gives | Recorded dependency |
|---|---|---|
| `getVar "N"` | the value from the variable set, `string option` | `Var` |
| `getEnv "X"` | the live environment variable | `EnvVar` |
| `let! v = vars.field` | the typed value of a declared field | `Var` (a secret: `SecretDep`) |
| `Var.read<'t> "N"` | the value of a name, for library code | as `getVar` |

A `Var` read needs a declaration of its key; an undeclared key fails the target (E-8). A read
records the **final value**, never the source, so moving an equal value between `XAKE__N`, `-d`
and `var` rebuilds nothing, and a changed value rebuilds the targets that read it.

## Secret variables

*Since Xake 3.13*

Mark a name secret with `Var.secret`, `|> secret` or `|> secretHashed` on a field, or `Secret` /
`SecretHashed` in a rule. The value comes only from its own sources, usually `XAKE__<KEY>`; `-d` of
a secret stops the run. Every logger replaces a secret value of 4 or more characters with `***`,
`--help` shows "(secret)" and no default. The build database keeps only whether the variable was
set (`secret`: a rotated token rebuilds nothing) or a salted HMAC-SHA256 (`secretHashed`: a changed
value rebuilds the readers). Children inherit the environment, so prefer it to command-line
arguments. Details: [variables.md#secrets](https://github.com/OlegZee/Xake/blob/master/docs/variables.md#secrets).

## Help output

`--help` lists the declared fields and rules with their `-d` name, environment name, type, default
and description, and evaluates nothing:

```
Script variables:
  -d Config=<value> [string], env: XAKE__CONFIG, default: "Debug" — Build configuration
  -d Version=<value> [string] (required), env: XAKE__VERSION
```

## Changed in 4.0

* A `Var.*` read needs a declaration of its key (use `getEnv` for the environment).
* The key of a field is its `name`, else its field name; `cliArg` is only the `-d` name.
* A field without `envVar` reads `XAKE__<KEY>`, no longer the plain name (`BUILD_CONFIG`): keep the old
  name with `envVar = "BUILD_CONFIG"`.
* A name defined twice in the script stops the run; `-d` of a secret or of a `Var.env` field stops it.
* `ExecOptions.Vars` is `ScriptVars`; the `-d` pairs are in `ExecOptions.CliVars`.
* The .NET tasks read their variables only from the variable set (see
  [Dotnet variables](Reference-%7C-Dotnet-Variables)).

The full table is in [variables.md](https://github.com/OlegZee/Xake/blob/master/docs/variables.md#breaking-changes-since-315).
