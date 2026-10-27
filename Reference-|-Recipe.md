# Recipe computation

The recipe body is a computation expression of type `recipe`. It is similar to F#'s `async` computation — both regular code and `do!`/`let!` notation can be used inside.

## Defining a recipe

```fsharp
let compileProject config = recipe {
    do! sh "dotnet build" {
        args ["-c"; config]
    }
}
```

## Calling another recipe

Use `let!` or `do!` to call recipes:

```fsharp
recipe {
    let! result = someRecipe()
    do! anotherRecipe "arg"
}
```

## Accessing execution context

```fsharp
recipe {
    // Get the current target file
    let! file = getTargetFile()

    // Shortcut for its full path
    let! fullPath = getTargetFullName()

    // Get execution options
    let! opts = getCtxOptions()

    do! trace Info "building %s (%s) under %s" file.Name fullPath opts.ProjectRoot
}
```

## Variables

### Typed variables — recommended

Typed variables provide compile-time safety and `--help` integration. See [Variables](Reference-%7C-Variables) for full details.

```fsharp
let vars = {|
    Config = Var.string() |> withDefault "Debug"
    Version = Var.string() |> required
|}

// In a recipe:
let! config = vars.Config    // string
let! version = vars.Version  // string
```

### Legacy: getVar and getEnv

These functions return `string option` and record dependencies:

```fsharp
recipe {
    let! ver = getVar "VERSION"
    let! user = getEnv "USERNAME"
    do! trace Info "version %A built by %A" ver user
}
```

When a variable or environment value changes between builds, targets depending on it will be rebuilt.

## Demanding other targets

`need` queues targets for execution and pauses the recipe until they complete:

```fsharp
recipe {
    do! need ["lib.dll"; "utils.dll"]
}
```

This also records dependencies — the current target will be rebuilt if any demanded target changes.

A target is built at most once per run, however many recipes need it. Inside `withResource`, or
in a rule wrapped with `requiring`, a `need` of a rule target fails; need first, then acquire
(see [Resources](Reference-%7C-Resources#need-while-a-resource-is-held)).

## Working with filesets

```fsharp
recipe {
    // Get files matching a pattern, recording dependency on the file list
    let! files = getFiles <| fileset {
        basedir "src"
        includes "**/*.fs"
    }

    // Demand those files — rebuild if any file changes
    do! needFiles files

    // Shortcut: getFiles + needFiles in one call
    do! dependsOn !! "src/**/*.fs"
}
```

## Writing to log

The `trace` function writes messages to all log targets:

```fsharp
do! trace Message "Build started"
do! trace Info "Building %s version %s" name version
do! trace Error "Compilation failed"
```

Level values: `Message`, `Error`, `Command`, `Warning`, `Info`, `Debug`, `Verbose`, `Never`.

Messages are filtered by the configured verbosity level and prefixed with the executing task's identifier.

## Async interop

Recipe supports calling F# `async` and `Task` values directly:

```fsharp
recipe {
    let! data = someAsyncOperation()
    let! result = someTaskReturningMethod()
    return result
}
```

## Recipe functions

### Recipe.map

Transforms the result of a recipe:

```fsharp
let! isDebug = getVar "DEBUG" |> Recipe.map (Option.defaultValue "0")
```

### Recipe.Ignore

Discards the result of a recipe that returns a value:

```fsharp
do! someRecipeThatReturnsInt() |> Ignore
```

## Control flow

`if`, `for`, and `while` are supported:

```fsharp
recipe {
    if condition then
        do! trace Info "Condition met"

    for file in files do
        do! trace Info "Processing %s" file

    let mutable i = 0
    while i < 3 do
        do! trace Info "Step %d" i
        i <- i + 1
}
```

## Error handling

### try/with/finally

```fsharp
recipe {
    try
        try
            do! riskyOperation()
        with e ->
            do! trace Error "Failed: %s" e.Message
    finally
        printfn "Cleanup"
}
```

> Recipes with `do!` notation work in `with` blocks but not in `finally` blocks — this is a limitation of F# computation expressions.

### WhenError

Wraps a recipe to intercept exceptions:

```fsharp
// the handler supplies a replacement result, so bind it with let!
let! value = riskyRecipe |> WhenError (fun ex -> defaultValue)

// for a recipe that returns unit, the handler must return unit too
do! riskyUnitRecipe |> WhenError ignore
```

### FailWhen

Raises an exception if the recipe's result meets a condition. It passes the result through, so
bind it with `let!` — or discard it with `Recipe.Ignore` — rather than `do!`:

```fsharp
let! code = shell {cmd "dir"} |> FailWhen Not0 "Command failed"

// Shortcut, when the exit code itself is not needed:
do! shell {cmd "dir"} |> CheckErrorLevel |> Recipe.Ignore
```

`shell` and `shellCmd` return the exit code instead of failing — see
[Shell](Tasks-%7C-Shell#builders). `sh` fails on a non-zero exit code by default, so it needs
none of this.

## When to define a recipe vs a function

Define a recipe when you need to:
* Access the execution context
* Call async or task-returning functions
* Use Xake functions like `trace`, `need`, `getVar`

Use a plain function for everything else.