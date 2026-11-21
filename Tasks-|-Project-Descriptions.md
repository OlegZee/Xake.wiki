# Project descriptions

> **Xake.Dotnet.** These tasks ship as their own package, `Xake.Dotnet` ([OlegZee/Xake.Dotnet](https://github.com/OlegZee/Xake.Dotnet)), which you reference with `#r "nuget: Xake.Dotnet, 5.0.0"`. This page is the user guide; the repository has the full reference.

*Since Xake 3.9*

A project description, `xake.project.json`, says what a project is: its sources, resources,
defines, options and references. `csc { project "..." }` and `fsc { project "..." }` compile
from it, so the build script only says which projects exist and where their outputs go.

It is data only: no msbuild runs, no package is restored. It suits simple projects and
ASP.NET Core projects whose only dependency is a shared framework. The import from `.csproj`/`.fsproj`,
package restore and `config`/`packages` operations of a block belong to the hermetic library
([Hermetic library](Tasks-%7C-Dotnet#hermetic-library)); a description that needs them is rejected here.

```fsharp
open Xake
open Xake.Dotnet

do xakeScript {
    target "out/(fwk:*)/Sample.dll" {
        let! m = matched
        let fwk = m["fwk"]
        do! csc { targetfwk fwk; project "src/Sample/xake.project.json" }
    }
    target "out/net8.0/Web.dll" { do! csc { project "src/Web/xake.project.json" } }
}
```

## Example

```json
{
  "$schema": "../../docs/schemas/xake.project.schema.json",
  "name": "Web",
  "project": "Web.csproj",
  "rootNamespace": "Sample.Web",
  "language": "csharp",
  "kind": "exe",
  "frameworks": ["net8.0"],
  "sources": ["**/*.cs", "!obj/**/*", "!bin/**/*"],
  "resources": [{ "file": "data/greeting.txt" }, { "file": "Properties/Strings.resx" }],
  "defines": ["FEATURE"],
  "references": ["../lib/Vendor.dll"],
  "frameworkReferences": ["Microsoft.AspNetCore.App"],
  "options": { "langVersion": "12.0", "nullable": "enable", "noWarn": ["CS1591"] },
  "internalsVisibleTo": ["Web.Tests"]
}
```

The JSON schema is `docs/schemas/xake.project.schema.json` in the
[Xake.Dotnet repository](https://github.com/OlegZee/Xake.Dotnet/blob/master/docs/schemas/xake.project.schema.json).

## Fields

`project` is relative to the description. Every other path is relative to the project file's
folder, which is also the compiler's working directory. The project file itself is never read.

| Field | Meaning | What the compile does with it |
|---|---|---|
| `name` (required) | project key, the project file name without extension | messages; the default root namespace |
| `project` (required) | the project file | its folder is the base of every path |
| `assemblyName` | default: `name` | not used: the output is `out` or the rule's target |
| `rootNamespace` | | default resource names |
| `language` (required) | `csharp` or `fsharp` | must match the task (`csc`/`fsc`) |
| `kind` | `library` (default) or `exe` | `/target:` unless the block gives `target` |
| `frameworks` (required) | target frameworks | `targetfwk` picks one, else the only one, else `NETFX-TARGET` |
| `sources` (required) | files or masks in compile order; `!` excludes | expanded on each build, so an added file rebuilds; listed order when no entry has a wildcard, sorted (ordinal) otherwise |
| `resources` | `{ file, name? }` | embedded; a `.resx` is compiled first; the default name is msbuild's |
| `defines` | | added to the SDK's framework symbols (`NET8_0_OR_GREATER`, ...) |
| `references` | `System.Windows.Forms` by name, `lib/Foo.dll` by path | by name: `grefs` (plus the SDK's implicit ones for .NET Framework); by path: `ref` |
| `frameworkReferences` | `Microsoft.NETCore.App`, `Microsoft.AspNetCore.App`, `Microsoft.WindowsDesktop.App` | the shared framework's reference assemblies, from the SDK's packs or NuGet; .NET 5+ only; WindowsDesktop needs a `-windows` framework |
| `projectRefs` | names of other described projects | each one's output must be among the block's `ref` |
| `packages` | NuGet packages | **rejected** (except `FSharp.Core` for fsc, which fsc adds itself) |
| `options` | `doc`, `langVersion`, `warningsAsErrors`, `noWarn`, `nullable`, `keyFile`, `args` | below |
| `internalsVisibleTo` | friend assemblies, names or `{ name, key }` | a generated source |
| `assemblyAttributes` | `{ type, args? }` | the same generated source |
| `byFramework` | per-framework `defines`, `references`, `frameworkReferences`, `packages`, `args`, `resources` | appended for the chosen framework |
| `package` | packing metadata | not used by the compile |

Unknown fields are errors, and every error names the field, e.g.
`'byFramework.net462': not one of the frameworks`.

### Options

| Option | C# | F# |
|---|---|---|
| always | `/deterministic+` | `--deterministic+` |
| `langVersion` | `/langversion:<v>` | `--langversion:<v>` |
| `warningsAsErrors` | `/warnaserror+` | `--warnaserror+` |
| `noWarn` | `/nowarn:1701,1702,<list>` | `--nowarn:<list>` |
| `nullable` | `/nullable:<v>` | `enable` gives `--checknulls+` |
| `keyFile` | `/keyfile:<path>` | `--keyfile:<path>` |
| `doc` | `/doc:<out>.xml` | `--doc:<out>.xml` |
| `args` | after the above, before the block's `args` | same |

Configuration (`optimize`, `debug`), platform and `unsafe` are not description fields. Use
the block's operations or `args`, e.g. `args ["/optimize+"]`.

## The block wins

`project` may stand anywhere in the block. What the block gives explicitly wins:

| Block | Description |
|---|---|
| `targetfwk` | picks the framework; must be one of `frameworks` |
| `out` | the output; without it, the rule's target |
| `target` | wins over `kind` |
| `src` | replaces `sources` |
| `define` | replaces `defines` (the framework symbols stay) |
| `ref`, `grefs`, `resources` | added after the description's |
| `args` | after the description's switches |
| `doc` (fsc) | wins over `options.doc` |
| `platform`, `unsafe`, `toolset`, `noserver`, ... | as for any block |

Project references are not built for you. Pass each referenced project's output with `ref`:

```fsharp
target "out/netstandard2.0/App.dll" {
    do! csc {
        ref !!"out/netstandard2.0/Core.dll"          // projectRefs: ["Core"]
        project "src/App/xake.project.json"
    }
}
```

`resolve` works as usual and returns the composed compilation with the sources expanded.

## What is rejected

Each rejection names the description:

- a description with `packages` for the chosen framework: the composed compile does not
  restore packages;
- a `projectRefs` entry whose output is not among the block's `ref`;
- a culture-specific resource (`Strings.de.resx`): a description does not build satellite assemblies (use [`satellite`](Tasks-%7C-Csc#satellite), or a recorded lock);
- a description of the other language (`fsc` with a C# description);
- several `frameworks` and no `targetfwk`.

## Reading descriptions from a script

`Xake.Dotnet.Description` reads and writes the format:

| Function | What it does |
|---|---|
| `Description.load path` | read a description in a recipe and depend on it |
| `Description.read path` | read one outside a recipe |
| `Description.parse text` | parse and validate JSON text |
| `Description.find fileset name` | the description named `name` among the files of a fileset |
| `Description.save path project` | write it in the fixed format (in a recipe) |
| `Description.beside projectFile` | the `xake.project.json` path next to a project file |
| `Description.format project` | the text `save` writes |
| `Description.write path project` | write unless the file already holds the same text; returns whether it wrote |
| `Description.names projects` | the project names, in order |

`save` writes a stable format: fields in schema order, empty fields left out, two-space indent,
LF line ends. A description therefore changes only when its content does.
