![Build](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/workflows/CI/badge.svg)
![TestResults](https://gist.githubusercontent.com/PawelGerr/043909cfb348b36187d02222da1f372e/raw/badge.svg)
![NuGet Downloads](https://img.shields.io/nuget/dt/Thinktecture.Runtime.Extensions)

[![Thinktecture.Runtime.Extensions](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.svg?maxAge=60&label=Thinktecture.Runtime.Extensions)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore8](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore8.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore8)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore8/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore9](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore9.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore9)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore9/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore10](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore10.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore10)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore10/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore11](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore11.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore11)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11/)  
[![Thinktecture.Runtime.Extensions.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json/)  
[![Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Newtonsoft.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Newtonsoft.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json/)  
[![Thinktecture.Runtime.Extensions.MessagePack](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.MessagePack.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.MessagePack)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.MessagePack/)  
[![Thinktecture.Runtime.Extensions.Serilog](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Serilog.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Serilog)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Serilog/)  
[![Thinktecture.Runtime.Extensions.AspNetCore](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.AspNetCore.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.AspNetCore)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.AspNetCore/)  
[![Thinktecture.Runtime.Extensions.Swashbuckle](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Swashbuckle.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Swashbuckle)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Swashbuckle/)

This library uses [Roslyn Source Generators](https://docs.microsoft.com/en-us/dotnet/csharp/roslyn-sdk/source-generators-overview), Analyzers, CodeFixes, and Refactorings to provide **Smart Enums** (type-safe alternatives to `enum`), **Value Objects** (immutable domain primitives with built-in validation), and **Discriminated Unions** (type-safe "one of" types).

## Core Concepts

* **[Smart Enums](Version-10.x.x---Smart-Enums)** -- Type-safe enumerations with behavior, supporting keyed (with an underlying value) and keyless variants.
    * [Customization](Version-10.x.x---Smart-Enums-Customization) -- Attribute settings, equality, comparison, parsable interfaces, and more
    * [Framework Integration](Version-10.x.x---Smart-Enums-Framework-Integration) -- System.Text.Json, EF Core, ASP.NET Core, MessagePack, Newtonsoft.Json
    * [Performance](Version-10.x.x---Smart-Enums-Performance) -- Span-based JSON, zero-allocation parsing, benchmarks

* **[Value Objects](Version-10.x.x---Value-Objects)** -- Immutable domain primitives (simple single-value or complex multi-property) with built-in validation and factory methods.
    * [Customization](Version-10.x.x---Value-Objects-Customization) -- Attribute settings, equality comparers, factory methods, operators
    * [Framework Integration](Version-10.x.x---Value-Objects-Framework-Integration) -- System.Text.Json, EF Core, ASP.NET Core, MessagePack, Newtonsoft.Json

* **[Discriminated Unions](Version-10.x.x---Discriminated-Unions)** -- Type-safe unions including ad-hoc unions (`AdHocUnion<T1, T2, ...>`) and regular inheritance-based unions, with `Switch`/`Map` pattern matching.
    * [Customization](Version-10.x.x---Discriminated-Unions-Customization) -- Attribute settings, backing fields, stateless types, constructors
    * [Framework Integration](Version-10.x.x---Discriminated-Unions-Framework-Integration) -- System.Text.Json, EF Core, MessagePack, Newtonsoft.Json

## Supporting Topics

* [Object Factories](Version-10.x.x---Object-Factories) -- Custom creation logic via `[ObjectFactory<T>]` for advanced parsing and deserialization scenarios
* [Serilog Integration](Version-10.x.x---Serilog) -- Serilog destructuring for Smart Enums, Value Objects, and ad-hoc unions
* [Analyzer Diagnostics](Version-10.x.x---Analyzer-Diagnostics) -- Reference for all `TTRESG` diagnostic rules
* [Source Generator Configuration](Version-10.x.x---Source-Generator-Configuration) -- MSBuild properties for controlling generator behavior
* [AI Coding Assistants](Version-10.x.x---AI-Coding-Assistants) -- the agent skill (`npx skills` or Claude Code plugin) and Context7 (MCP) support for Claude Code, Cursor, and other AI coding agents

## Convenience Methods and Classes

* [Empty (collections/actions/disposables)](Version-10.x.x---Empty-...)
* [ToReadOnlyCollection](Version-10.x.x---ToReadOnlyCollection)
* [TrimOrNullify (strings)](Version-10.x.x---TrimOrNullify)
* [SingleItem (collections)](Version-10.x.x---SingleItem)

## Requirements

* C# 11 (or higher) for generated code
* SDK 8.0.416 (or higher) for building projects

# Migrations

* [Migration from v9 to v10](Migration-from-v9-to-v10)
* [Migration from v8 to v9](Migration-from-v8-to-v9)
* [Migration from v7 to v8](Migration-from-v7-to-v8)
* [Migration from v6 to v7](Migration-from-v6-to-v7)
