This guide covers breaking changes and new features when migrating from v10 to v11.

## Breaking Changes Summary

### Framework Support
- **Dropped support for .NET 8** - Minimum target framework is now `net9.0`
- **Removed the package `Thinktecture.Runtime.Extensions.EntityFrameworkCore8`** - Use `EntityFrameworkCore9`, `EntityFrameworkCore10` or `EntityFrameworkCore11`
- **The package `Thinktecture.Runtime.Extensions.EntityFrameworkCore9` targets `net9.0`** - In version 10 it targets `net8.0`
- **Minimum C# version increased to C# 13, minimum .NET SDK increased to the .NET 10 SDK**

See [Target framework and packages](#target-framework-and-packages) for the details.

## Target framework and packages

### Projects that target .NET 8

The packages of version 11 target `net9.0`. This includes the package `Thinktecture.Runtime.Extensions.EntityFrameworkCore9`, which targets `net8.0` in version 10. The package `Thinktecture.Runtime.Extensions.EntityFrameworkCore10` targets `net10.0`, and the package `Thinktecture.Runtime.Extensions.EntityFrameworkCore11` targets `net11.0`, as in version 10. A project with an older target framework fails at restore:

```text
error NU1202: Package Thinktecture.Runtime.Extensions 11.0.0 is not compatible with net8.0 (.NETCoreApp,Version=v8.0). Package Thinktecture.Runtime.Extensions 11.0.0 supports: net9.0 (.NETCoreApp,Version=v9.0)
```

Such a project stays on version 10 or moves to `net9.0` or later. The documentation of version 10 is archived under [Version 10](Version-10.x.x).

A project with several target frameworks fails at restore as a whole when one of them is older than `net9.0`, for example `<TargetFrameworks>net8.0;net10.0</TargetFrameworks>`. Remove the old target frameworks, or stay on version 10 with all packages.

### Entity Framework Core

| Entity Framework Core | Package | Target framework |
|---|---|---|
| 9 | `Thinktecture.Runtime.Extensions.EntityFrameworkCore9` | `net9.0` |
| 10 | `Thinktecture.Runtime.Extensions.EntityFrameworkCore10` | `net10.0` |
| 11 | `Thinktecture.Runtime.Extensions.EntityFrameworkCore11` | `net11.0` |

The package `EntityFrameworkCore8` has no version 11. A project on Entity Framework Core 8 stays on version 10 with all packages, or moves to Entity Framework Core 9, 10 or 11.

An update of all packages of such a project leaves `EntityFrameworkCore8` at version 10 and moves the other packages to version 11. In a project that targets `net9.0` or later, NuGet restores this combination without a message. It is not supported. Keep all packages at version 10 until the project moves to Entity Framework Core 9, 10 or 11.

A project that targets `net9.0` uses `EntityFrameworkCore9`, because Entity Framework Core 10 needs `net10.0` and Entity Framework Core 11 needs `net11.0`. A project that targets `net8.0` and uses Entity Framework Core 9 stays on version 10 with all packages, or moves to `net9.0` or later.

### Use the same version for all packages

All `Thinktecture.Runtime.Extensions.*` packages of a project must have the same version. This includes `Thinktecture.Runtime.Extensions.SourceGenerator`, `Thinktecture.Runtime.Extensions.Analyzers` and `Thinktecture.Runtime.Extensions.Refactorings` when a project references them directly.

### Requirements

- C# 13 (or higher) for generated code. C# 13 is the default language version of `net9.0`.
- .NET 10 SDK (or higher) for building projects.

### Generated code

The generated code contains no conditional compilation for target frameworks any more. For a project that targets `net9.0` or later the compiled code is the same as in version 10.
