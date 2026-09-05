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

Unlike many other tools, Xake takes a declarative approach. It internally tracks dependencies, which brings extra benefits:

* **Incremental builds** — only rebuild what changed
* **Progress estimation** — time remaining indicator
* **Parallel execution** — independent tasks run concurrently

A single `Xake` package contains both the engine (`Xake`, `Xake.Tasks`) and the tasks for the full .NET Framework (`Xake.Dotnet` — [csc, fsc, msbuild, resgen](Tasks-%7C-Dotnet)), so one reference is enough.

**Requirements:** .NET SDK 8.0+

> **\>\> Next \>\> [Introduction](Introduction)**
