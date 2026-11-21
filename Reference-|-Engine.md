# XakeEngine

`XakeEngine` provides a long-lived build engine for scenarios like watch mode or editor integrations. Unlike `xakeScript` which runs to completion, an engine stays alive and accepts on-demand build requests.

## Starting an engine

Use the `start` operation (or its other name, `engine`) at the end of `xakeEngine`:

```fsharp
let engine = xakeEngine {
    command "build" {
        do! sh "dotnet build src/core" { () }
    }
    command "test" {
        do! sh "dotnet test src/tests" { () }
    }
    start
}
```

Or start from an assembled `XakeScript`:

```fsharp
let engine = XakeEngine.Start(XakeScript(options, rules))
```

> `xakeEngine` ignores the command line, keeps no `.xake` database, shows no progress line and
> logs nothing by default — neither to the console nor to `build.log`. Add `consolelog` or
> `filelog` to the block to see the log.

## Demanding targets

Call `Demand` to build a target. It returns a `Task`:

```fsharp
async {
    do! engine.Demand("build") |> Async.AwaitTask
    do! engine.Demand("test") |> Async.AwaitTask
} |> Async.RunSynchronously
```

Pass extra variables per demand:

```fsharp
do! engine.Demand("build", vars = ["Config", "Release"]) |> Async.AwaitTask
```

Concurrent demands for the same target are serialized — if a build is already in flight, subsequent callers wait for it to finish and then re-evaluate.

## Stopping the engine

`StopAsync` waits for in-flight tasks to complete, runs any teardown targets, then releases resources:

```fsharp
do! engine.StopAsync() |> Async.AwaitTask
```

Always call it explicitly. `XakeEngine` does declare `IAsyncDisposable`, but only under
`#if NETSTANDARD2_1_OR_GREATER || NET5_0_OR_GREATER` — and the published assemblies target
`net462` and `netstandard2.0`, so the interface is **not** present in the shipped package and
`use engine = ...` will not stop the engine for you.

## Teardown targets

Register targets to run during shutdown:

```fsharp
let engine = xakeEngine {
    teardown ["cleanup"]

    command "cleanup" {
        do! trace Info "Cleaning up..."
    }
    start
}
```

## Run summary

*Since Xake 5.0*

After each run the engine keeps its [run summary](Reference-%7C-Content-Cutoff#run-summary) (targets run and skipped, tasks, cut-off, files
hashed): read it from `engine.LastSummary` (`RunSummary option`). The engine logs the summary line too when it has a logger.
