# Resources

*Since Xake 3.2*

> Not to be confused with .NET *resource files* (`.resx`) — those are handled by the
> [resgen and resourceset tasks](Tasks-%7C-MSBuild-and-Resources).

Resources limit how many rules can use a shared capability at the same time. A bounded resource permits at most N units concurrently; waiters are served FIFO so no rule starves.

Typical uses: throttling network downloads, serializing `dotnet restore` calls, limiting concurrent database writes.

## Creating resources

```fsharp
let downloads = Resource.newResource "net:download" 3   // at most 3 concurrent
let restore   = Resource.newResource "dotnet:restore" 1  // mutual exclusion
let dbWrite   = Resource.newResource "db:write" 1
```

`Resource.newUnbounded "name"` creates a resource that never blocks — useful as a no-op placeholder.

## Using resources in rules

### `requiring` — rule-level decorator

The simplest way to attach a resource to a rule. The resource is acquired before the recipe runs and released when it finishes, even on exception. Always acquires 1 unit.

```fsharp
command "restore:(project:*)" {
    let! m = matched
    do! sh (sprintf "dotnet restore %s" m?project) { () }
} |> requiring restore
```

`requiring` transforms a `Rule -> Rule`, so it works with any rule syntax:

```fsharp
// with command
command "deploy" { ... } |> requiring deployLock

// with target
target "out/schema.sql" {
    ...
} |> requiring dbWrite
```

No extra parentheses needed around the rule before `|>`. A `command` rule always reruns, so a `requiring` command takes its resource every time it is demanded.

The whole recipe holds the unit, so a `requiring` rule must not `need` other rule targets; see
[Need while a resource is held](#need-while-a-resource-is-held).

### `withResource` — recipe-level bracket

When only part of a recipe needs the resource, or when you need more than 1 unit, use `withResource` inside the recipe body:

```fsharp
command "download:(pkg:*)" {
    let! m = matched
    // only the download itself is throttled, not the checksum verification after it
    do! withResource downloads 1 (recipe {
        do! sh (sprintf "curl -O https://example.com/%s.tar.gz" m?pkg) { () }
    })
    do! sh (sprintf "sha256sum -c %s.tar.gz.sha256" m?pkg) { () }
}
```

`withResource` yields the CPU slot while waiting, so blocked rules do not pin worker threads.

### `requires` — in the rule header

*Since Xake 5.0*

A file rule takes a resource in its [header](Reference-%7C-Rules#rule-header). Unlike `requiring`, the engine takes the lock around the **body
only**, after the rule's static `needs` are built, so the rule can depend on other rules:

```fsharp
target "out/schema.sql" {
    needs "src/schema.json"          // built first, without the lock
    requires dbWrite                 // held while the body runs; requires (dbWrite, 2) takes two units
    do! sh "gen-schema" { () }
}
```

`rule |> requiring lock` on a file rule means `requires lock`; on a phony rule it still locks the whole recipe. A rule names a resource once
(`requires` and `requiring` of the same one is an error when the script loads). An up-to-date target never takes its lock.

## Waiting and scheduling

*Since Xake 5.0*

Time spent waiting for a resource (`requires`, `requiring`, `withResource`, and so the `CSC_JOBS` limit of the .NET tasks) is reported as
`WaitTime`, not `OwnTime`, so the sum of `OwnTime` shows the real parallelism. Waiters of a resource are served by their critical-path key (the
task with the longest expected remaining chain first), FIFO among equal keys and with `--schedule=as-requested`; see
[Scheduling](Reference-%7C-Command-Line#scheduling).

## Need while a resource is held

*Since Xake 3.10* (before, such a `need` was allowed and could hang the build)

> Changed in Xake 3.10. Before, such a `need` was allowed and could hang the build.

Inside `withResource`, and anywhere in a rule wrapped with `requiring`, a `need` (or `needFiles`,
`dependsOn`) of a target that **has a rule** fails at once:

```
need inside withResource: target '.../out/app.dll' needs '.../out/gen.cs' while it holds the resource 'compilers'. ...
```

The reason: a dependency built while the units are held may wait for the same resource. With
every unit held by a recipe that waits for its dependencies, the build would hang with nothing to
report. Plain files without a rule are still allowed, and a rule target is refused even when it
is already built, so the error does not depend on timing.

The fix is to need first, then acquire:

```fsharp
let compilers = Resource.newResource "compilers" 2

target "out/app.dll" {
    do! need ["out/gen.cs"]                         // dependencies first
    do! withResource compilers 1 (recipe {          // then only the command
        do! sh "mytool compile out/gen.cs -o out/app.dll" { () }
    })
}
```

For a `requiring` rule, move the dependencies into a rule of their own, or switch to
`withResource` around the command only.

`allowNeed body` lifts the check for `body`. Use it only when nothing that `body` needs ever
takes the held resource, or the build can deadlock:

```fsharp
do! withResource compilers 1 (allowNeed (recipe {
    do! need ["out/version.txt"]     // known never to take "compilers"
    do! sh "mytool compile" { () }
}))
```

> For the `csc` and `fsc` tasks, do not wrap the compile in `withResource`: they need their
> inputs first and then launch the compiler. Limit concurrent compilers with `CSC_JOBS`/`FSC_JOBS`
> or `throttle` instead, see [Compiler server and jobs](Advanced-%7C-Compiler-Server-and-Jobs).

## Dynamic resources — `resize`

The capacity of a bounded resource can change at runtime. This is useful when sharing a worker pool with other agents and the available quota fluctuates:

```fsharp
let workers = Resource.newResource "workers" initialCount

// background loop adjusting capacity from an external coordinator
async {
    while true do
        do! Async.Sleep 5000
        let! quota = queryCoordinatorForQuota()
        Resource.resize workers quota
} |> Async.Start
```

`resize` adjusts the internal available count by the delta between old and new limit:
- **Increasing** capacity immediately unblocks pending acquires from the FIFO queue.
- **Decreasing** capacity lets current holders finish — `available` may go negative temporarily, meaning no new acquires succeed until enough releases bring it back up.

No-op for unbounded resources.

## Combining with other decorators

`requiring` composes with other rule-level decorators via `|>`:

```fsharp
// delegated rule that also requires a dispatch budget
command "build:*" { ... }
    |> requiring dispatchBudget
    |> delegated executor
```

## API summary

| Function | Level | Description |
|----------|-------|-------------|
| `Resource.newResource name quantity` | creation | Bounded resource, FIFO, `quantity >= 1` |
| `Resource.newUnbounded name` | creation | No-op resource, never blocks |
| `Resource.resize resource newLimit` | runtime | Change capacity dynamically, `newLimit >= 1` |
| `requiring resource` | rule | Decorator: acquire 1 unit for the entire rule |
| `withResource resource units body` | recipe | Bracket: acquire N units for a recipe block |
| `allowNeed body` | recipe | Lift the "no `need` while a resource is held" check for `body` |

### Low-level primitives

For code outside of recipes — e.g. inside a `DelegatedExecutor` — use the async-level API:

| Function | Description |
|----------|-------------|
| `Resource.withAcquired resource units body` | Async bracket: acquire, run body, release |
| `Resource.acquire resource units` | Acquire only |
| `Resource.release resource units` | Release only |

These do **not** touch the CPU slot. Use `withAcquired` over manual `acquire`/`release` to guarantee release on exception.

## Complete example

See [`samples/resources.fsx`](https://github.com/OlegZee/Xake/blob/master/samples/resources.fsx) for a runnable script demonstrating all three patterns: download throttling, restore mutex, and DB write serialization.
