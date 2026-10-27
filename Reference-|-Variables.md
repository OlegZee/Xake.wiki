# Typed Variables

Xake provides a typed variable system for passing values into recipes from CLI arguments or environment variables. Variables are declared as an anonymous record, registered with `varschema`, and bound in recipes with `let!`.

## Quick example

```fsharp
let vars = {|
    Config  = Var.string(description = "Build configuration") |> withDefault "Debug"
    Version = Var.string() |> required
    Threads = Var.int() |> withDefault 4
    Verbose = Var.bool()
|}

do xakeScript {
    varschema vars

    command "build" {
        let! config  = vars.Config    // string
        let! version = vars.Version   // string
        let! threads = vars.Threads   // int
        let! verbose = vars.Verbose   // bool option
        do! trace Info "Building %s v%s" config version
    }
}
```

```
dotnet fsi build.fsx -- -- build -d Config=Release -d Version=1.0.0
```

## Factory methods

| Method | Returns | Notes |
|--------|---------|-------|
| `Var.create<'t>` | `OptionalVar<'t>` | Generic factory |
| `Var.string` | `OptionalVar<string>` | Shorthand |
| `Var.int` | `OptionalVar<int>` | Shorthand |
| `Var.bool` | `OptionalVar<bool>` | Shorthand |
| `Var.env<'t>` | `OptionalVar<'t>` | Environment variable only |
| `Var.arg<'t>` | `OptionalVar<'t>` | CLI argument only |
| `Var.secret<'t>` | `OptionalVar<'t>` | Environment only, secret — see [Secret variables](#secret-variables) |

All factories accept optional named parameters: `?name`, `?cliArg`, `?envVar`, `?description`.

`Var.env` and `Var.secret` accept only `?envVar` and `?description`. `Var.arg` accepts only `?cliArg` and `?description`.

## Resolution order

Each variable declared with `Var.create` or a typed shorthand resolves from two sources in priority order:

1. **Script variable** — `-d <name>=<value>` on the command line, or `var` in the script
2. **Environment variable** — name auto-derived as `UPPER_SNAKE_CASE`

Auto-derived env var names:

```
buildConfig → BUILD_CONFIG
apiKey      → API_KEY
threads     → THREADS
```

### Name resolution

| Parameters supplied | CLI lookup key | Env var derived from |
|--------------------|---------------|----------------------|
| neither `name` nor `cliArg` | field name | field name |
| `name` only | `name` value | `name` value |
| `cliArg` only | `cliArg` value | field name |
| `name` + `cliArg` | `cliArg` value | `name` value |

The `envVar` parameter overrides auto-derivation when specified explicitly.

## Scoped lookup

### Var.env — environment only

CLI args are never consulted.

```fsharp
let vars = {|
    PackageFeed = Var.env<string>(envVar = "PACKAGE_FEED", description = "Package feed URL")
|}
```

A `Var.env` value is still recorded in the build database in clear text, so that a change
rebuilds the targets that read it. For tokens, keys and passwords use
[`Var.secret`](#secret-variables).

### Var.arg — CLI only

Environment variables are never consulted. Useful for explicit build-time overrides.

```fsharp
let vars = {|
    OutputPath = Var.arg<string>(cliArg = "output") |> withDefault "out"
|}
```

## Optional vs required

The result type in a recipe depends on how the variable is declared:

| Declaration | Result type |
|------------|-------------|
| `Var.string()` | `string option` |
| `Var.string() \|> required` | `string` |
| `Var.string() \|> withDefault "Debug"` | `string` |
| `Var.int() \|> withDefault 4` | `int` |
| `Var.bool()` | `bool option` |

## Combinators

| Combinator | Purpose |
|-----------|---------|
| `describe "text"` | Add a description shown in `--help` output |
| `required` | Throw at runtime if no value found |
| `withDefault value` | Use fallback when CLI and env are absent |
| `secret` | Keep the value out of the database and the logs |
| `secretHashed` | Like `secret`, but rebuild when the value changes |

The `description` named parameter on factory methods is equivalent to piping through `describe`.

```fsharp
// These are equivalent:
Var.string(description = "Build configuration")
Var.string() |> describe "Build configuration"
```

## Registering with varschema

Register the variable record with `varschema` inside `xakeScript`:

```fsharp
let vars = {|
    Config = Var.string(description = "Build configuration") |> withDefault "Debug"
|}

do xakeScript {
    varschema vars

    command "build" {
        let! config = vars.Config
        do! trace Info "Building %s" config
    }
}
```

This enables `--help` output listing all declared variables.

## Help output

Running with `--help` lists all declared variables, sorted by name. For the quick example above:

```
Script variables:
  -d Config=<value> [string], env: CONFIG, default: "Debug" — Build configuration
  -d Threads=<value> [int32], env: THREADS, default: 4
  -d Verbose=<value> [boolean], env: VERBOSE
  -d Version=<value> [string] (required), env: VERSION
```

An environment-only variable is listed by its environment name, `$PACKAGE_FEED [string]`. A
secret variable is marked "(secret)" and shows no default.

## Dependency tracking

Variable reads are recorded as dependencies. If a variable's value changes between builds, targets using it will be rebuilt — just like file dependencies.

## Secret variables

> Available since Xake 3.13

A token or a license key must not end up in the build database (`.xake`) or in a log. Mark the
variable secret:

```fsharp
let vars = {|
    AcmeApiToken = Var.secret<string>(envVar = "ACME_API_TOKEN", description = "API token") |> required
    LicenseKey   = Var.string(cliArg = "licenseKey", envVar = "LICENSE_KEY") |> secret
    DeployKey    = Var.env<string>(envVar = "DEPLOY_KEY") |> secretHashed
|}

do xakeScript {
    varschema vars

    command "publish" {
        let! token = vars.AcmeApiToken
        do! sh "tool" { env ("ACME_API_TOKEN", token) }
    }
}
```

* `Var.secret<'t>(envVar = ...)` reads the environment only. `|> secret` works on any variable,
  before or after `required`/`withDefault`. How the value is resolved does not change.
* **What the database keeps.** With `secret`, only whether the variable was set, never the value:
  a rotated token rebuilds nothing, while unset to set (or back) rebuilds. With `secretHashed`,
  a salted hash (HMAC-SHA256) of the value, so a changed value rebuilds the targets that read it.
  The rebuild reason names the variable only, for example "Secret variable ACME_API_TOKEN changed".
* **Masking.** Every logger replaces each secret value of 4 characters or more with `***`: the
  console, the file log, `--dryrun`, `--dump`, tool output and error messages. Values shorter than
  4 characters are not masked, and a value a tool transforms (base64, URL-encoded) is not
  recognised.
* **`--help`** lists a secret with "(secret)", its name, type and description, never a default.
* **`-d` is refused** for a `Var.secret`: secret variables come from the environment. For another
  variable marked `secret`, `-d` is accepted with a warning, because the value is visible in the
  process list and the shell history.
* **The name decides.** Once a name is declared secret, a plain `getEnv "ACME_API_TOKEN"` is
  recorded and masked as a secret too. Declare secrets in `varschema`, so that a clear value an
  older Xake recorded under that name is replaced by a digest when the database is opened.
* **Child processes** inherit the environment, so an environment secret reaches tools as it is.
  A `-d` value reaches a tool only when the script passes it, as with `env` above. Prefer the
  environment over command-line arguments or msbuild `-p:` properties, which tools echo in their
  output.
