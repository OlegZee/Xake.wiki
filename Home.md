# About

Xake is a build automation tool for .NET, using F# as a scripting language. It brings the full power of F# to your build definitions:

```fsharp
#r "nuget: Xake, 5.0.0"

open Xake
open Xake.Tasks

do xakeScript {
    command "main" { do! need ["build"; "test"] }

    command "build" {
        do! sh "dotnet build src/core -c Release" { () }
    }

    command "test" {
        do! sh "dotnet test src/tests" { () }
    }

    command "clean" { do! rm {dir "out"} }
}
```

Rules are written directly in the body of `xakeScript` — no wrapper needed.

> This wiki describes **Xake 5.0** and **Xake.Dotnet 5.0** (both released 2026-11-21). Upgrading from 4.x? Read
> [What's new in 5.0](Whats-New-in-5.0). From 3.x, read [What's new in 4.0](Whats-New-in-4.0) first. A line such as *Since Xake 5.0*
> under a heading says when a feature appeared.

## What Xake is

Unlike many other tools, Xake takes a declarative approach. It internally tracks dependencies, which brings extra benefits:

* **Incremental builds** — only rebuild what changed
* **Progress estimation** — time remaining indicator
* **Parallel execution** — independent tasks run concurrently

The `Xake` package is the engine alone (`Xake`, `Xake.Tasks`). The .NET tasks (csc, fsc, msbuild,
resgen) and the hermetic library are in the package `Xake.Dotnet`,
[OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet); see [.NET tasks](Tasks-%7C-Dotnet).

* **Host:** the .NET SDK 8.0 or newer runs the script (`dotnet fsi build.fsx`).
* **Targets:** the .NET tasks compile for `netN.0` (by default the SDK's own .NET),
  `netstandard2.x` and the .NET Framework (`net4x`), from any host.

## Changed in 5.0

* **Paths and case.** `File.Name` is the absolute path; `File`, targets and rules compare paths ordinally on every OS, filesets ignore
  case unless `casesensitive`: [Rules](Reference-%7C-Rules#case), [Filesets](Reference-%7C-Filesets#case).
* **The rule header** — `also`, `needs`, `requires`, `noContentCutoff` at the start of a file rule's recipe:
  [Rule header](Reference-%7C-Rules#rule-header).
* **`matched`** — `let! m = matched`, then `m["n"]` or `m?n`: [Rules](Reference-%7C-Rules#named-capture-groups).
* **Content cut-off** — a file rebuilt to the same bytes is not a change; every run ends with a summary:
  [Content cut-off](Reference-%7C-Content-Cutoff).
* **Critical-path scheduling** (`--schedule`), **database 0.7**, a faster run when nothing changed:
  [Command line](Reference-%7C-Command-Line#scheduling).
* **Xake.Dotnet 4.1 - 5.0** — WPF, versions as tokens, satellite assemblies, legacy projects: [.NET tasks](Tasks-%7C-Dotnet).

Everything, with the migration checklist: [What's new in 5.0](Whats-New-in-5.0).

## Changed in 4.0

*Since Xake 4.0*

* **One pattern grammar** for rules and file masks, with `{a,b}`, classes and `\` escapes:
  [Patterns](Reference-%7C-Patterns).
* **Variables are declared** and evaluated at launch, with `XAKE__<KEY>` as the environment
  source: [Variables](Reference-%7C-Variables).
* **Typed targets** (`Xake.Typed`): [Typed targets](Reference-%7C-Typed-Targets).
* **`Xake` is the engine alone**; `Xake.Dotnet` is a separate package.

Everything, with the migration table: [What's new in 4.0](Whats-New-in-4.0).

## Changed in 3.x (since 3.3)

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
  `Csc.compile`/`Fsc.compile` in place of `Csc settings`/`Fsc settings`. They now live in
  `Xake.Dotnet`; start from [Dotnet tasks](Tasks-%7C-Dotnet).

## Links

* [Introduction](Introduction) — first scripts
* [What's new in 5.0](Whats-New-in-5.0), [What's new in 4.0](Whats-New-in-4.0)
* [Rules](Reference-%7C-Rules), [Recipe](Reference-%7C-Recipe), [Command line](Reference-%7C-Command-Line)
* [Content cut-off](Reference-%7C-Content-Cutoff), [Typed targets](Reference-%7C-Typed-Targets)
* [Releases](https://github.com/OlegZee/Xake/releases) and the [NuGet package](https://www.nuget.org/packages/Xake)

> **\>\> Next \>\> [Introduction](Introduction)**
