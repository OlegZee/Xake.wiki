# About

Xake is a build automation tool for .NET, using F# as a scripting language. It brings the full power of F# to your build definitions:

```fsharp
#r "nuget: Xake"

open Xake
open Xake.Tasks

do xakeScript {
    "main" <== ["build"; "test"]

    command "build" {
        do! sh "dotnet build src/core -c Release" { () }
    }

    command "test" {
        do! sh "dotnet test src/tests" { () }
    }

    "clean" => rm {dir "out"}
}
```

Rules are written directly in the body of `xakeScript` — no wrapper needed.

> This wiki describes **Xake 3.13**.

## What Xake is

Unlike many other tools, Xake takes a declarative approach. It internally tracks dependencies, which brings extra benefits:

* **Incremental builds** — only rebuild what changed
* **Progress estimation** — time remaining indicator
* **Parallel execution** — independent tasks run concurrently

A single `Xake` package carries both the engine (`Xake`, `Xake.Tasks`) and the .NET tasks
(`Xake.Dotnet` — [csc, fsc, msbuild, resgen](Tasks-%7C-Dotnet)), so one reference is enough.

* **Host:** the .NET SDK 8.0 or newer runs the script (`dotnet fsi build.fsx`).
* **Targets:** the .NET tasks compile for `netN.0` (by default the SDK's own .NET),
  `netstandard2.x` and the .NET Framework (`net4x`), from any host.

## Changed since 3.3

The previous edition of this wiki described Xake 3.3. These changes can alter what an existing
script does:

* **The most specific rule wins** (3.10.1). When several rules match a target, Xake no longer
  picks the last declared one but the most specific one. `ruleMatch LastDeclared` restores the
  old order (deprecated), `-d EXPLAIN_RULE=<target>` shows the choice. See
  [Rules](Reference-%7C-Rules#rule-selection).
* **`need` under a resource fails** (3.10). Inside `withResource`, and anywhere in a
  `requiring` rule, a `need` of a target that has a rule raises an error, because it could
  deadlock the build. Need first, then acquire. See [Resources](Reference-%7C-Resources#need-while-a-resource-is-held).
* **`rm` and `cp` take many targets** (3.10.1). `dir`, `file` and `files` may repeat in one block
  and apply in order; before, each one replaced the previous one. See [Rm](Tasks-%7C-Rm) and
  [Cp](Tasks-%7C-Cp).
* **A file log is written by default.** Every `xakeScript` run writes `build.log` at `Chatty`
  level in the current directory. See [Settings](Reference-%7C-Settings#logging).
* **Secret variables** (3.13). `Var.secret`, `|> secret` and `|> secretHashed` keep tokens out of
  the build database and mask them in every log. See [Variables](Reference-%7C-Variables#secret-variables).
* **msbuild and NuGet diagnostics** (3.13). `error CODE` lines of msbuild, NuGet and the compilers
  are logged as errors, and a failed task repeats the first errors at the end. See
  [Dotnet tasks](Tasks-%7C-Dotnet).
* **The .NET tasks** changed the most: a default target framework, `fsc` for the .NET Framework,
  `Csc.compile`/`Fsc.compile` in place of `Csc settings`/`Fsc settings`. Start from
  [Dotnet tasks](Tasks-%7C-Dotnet).

## Links

* [Introduction](Introduction) — first scripts
* [Rules](Reference-%7C-Rules), [Recipe](Reference-%7C-Recipe), [Command line](Reference-%7C-Command-Line)
* [Releases](https://github.com/OlegZee/Xake/releases) and the [NuGet package](https://www.nuget.org/packages/Xake)

> **\>\> Next \>\> [Introduction](Introduction)**
