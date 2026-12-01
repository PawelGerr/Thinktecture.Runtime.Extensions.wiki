This guide covers breaking changes and new features when migrating from v9 to v10.

## Breaking Changes Summary

### Framework Support
- **Dropped support for .NET 7** - Minimum version is now .NET 8.0
- **Dropped support for Entity Framework Core 7** - Minimum version is now EF Core 8.0
- **Minimum .NET SDK increased to the .NET 10 SDK** - The source generator, the analyzers and the refactorings need version 5.0 of the C# compiler. An older SDK reports warning CS9057 and generates no code.
- **Since 10.7.0 each `EntityFrameworkCore` package accepts one major version of Entity Framework Core** - A project that combines a package with a newer major version fails at restore. See [Entity Framework Core packages accept one major version](#entity-framework-core-packages-accept-one-major-version-1070-breaking-change).

### Obsolete Types and Members Removed

All types and members previously marked with `[Obsolete]` have been deleted. This includes:

**Entity Framework Core:**
- `UseValueObjectValueConverter` → Use `UseThinktectureValueConverters` instead
- `AddValueObjectConverters` → Use `AddThinktectureValueConverters` instead

**Interfaces:**
- `IEnum<TKey>` → Use `ISmartEnum<TKey>` instead
- `IEnum<TKey, T, TValidationError>` → Use `ISmartEnum<TKey, T, TValidationError>` instead
- `IValueObjectFactory<TValue>` → Use `IObjectFactory<TValue>` instead
- `IValueObjectFactory<T, TValue, TValidationError>` → Use `IObjectFactory<T, TValue, TValidationError>` instead
- `IComplexValueObject` interface deleted (implementation was already generated automatically)

**Enums:**
- `ValueObjectAccessModifier` enum → Use `AccessModifier` enum instead

**ASP.NET Core:**
- `TrimmingSmartEnumModelBinder` class deleted

**Attributes:**
- Several obsolete attribute constructor overloads removed

### Swashbuckle Update
- **Updated Swashbuckle.AspNetCore.SwaggerGen to 10.0.1** - If you use the Swashbuckle integration package, ensure compatibility with Swashbuckle 10.x

### Other API Changes

- **`SmartEnumAttribute<TKey>.KeyMemberType` is read-only** - The setter has been removed. Assigning
  the property never had any effect, because the key type always comes from the type argument `TKey`.
  Removing the assignment from your code does not change any behavior, but code that still assigns
  the property no longer compiles.
- **`TxIsNullableReferenceType` getters report every non-value type** - The getters
  `T1IsNullableReferenceType` to `T5IsNullableReferenceType` of `AdHocUnionAttribute` and of the
  generic `UnionAttribute<T1, T2, ...>` family now return `true` for a stateless member of any
  non-value type, for example an interface. Previously they returned `true` only for classes. This
  affects the reflection surface of the attribute instance; the generated code is unchanged, because
  the source generator determines reference types from the compilation model.

### New and Widened Analyzer Rules

v10 adds the analyzer rules TTRESG079 (Error), TTRESG108 (Warning) and TTRESG109 (Warning), and it
widens TTRESG078 from `ReadOnlySpan<char>` factories to object factories with any ref-struct value
type. Each rule flags a configuration that already failed at build time or at runtime, or was silently ignored before,
so your code behaves as it did. Still, an existing project can report new build diagnostics right
after the upgrade. See [Analyzer Diagnostics](Analyzer-Diagnostics) for the full list.

Version 10.7.0 adds the suggestion TTRESG1002 (Info) for the attributes `[Union]` and `[Union<T1, T2>]`, see [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](Discriminated-Unions#regularunion-adhocunion-and-union).

## Entity Framework Core Configuration (BREAKING CHANGE)

v10 introduces a new, more structured configuration API for Entity Framework Core integration. The old callback-based approach is deprecated but still supported for backward compatibility.

### What Changed

The `UseThinktectureValueConverters` method now accepts a `Configuration` object that provides:

- **Type-safe configuration** for Smart Enums and Keyed Value Objects
- **Built-in max length strategies** for automatic database column sizing
- **Better defaults** with smart enum max length calculation out-of-the-box

### Old API (v9 - Deprecated)

```csharp
.UseThinktectureValueConverters(configureEnumsAndKeyedValueObjects: property =>
{
   if (property.ClrType == typeof(ProductType))
   {
      var maxLength = ProductType.Items.Max(i => i.Key.Length);
      property.SetMaxLength(maxLength + (10 - maxLength % 10)); // round up to next 10
   }
   else if (property.ClrType == typeof(ProductName))
   {
      property.SetMaxLength(200);
   }
})
```

### New API (v10 - Recommended)

**Option 1: Use default configuration (automatic max length for string-based smart enums)**

```csharp
.UseThinktectureValueConverters()
// or explicitly:
.UseThinktectureValueConverters(Configuration.Default)
```

**Option 2: Custom configuration with strategies**

```csharp
.UseThinktectureValueConverters(new Configuration
{
   SmartEnums = new SmartEnumConfiguration
   {
      // Automatically calculates max length from items and rounds to next 10
      MaxLengthStrategy = DefaultSmartEnumMaxLengthStrategy.Instance
   },
   KeyedValueObjects = new KeyedValueObjectConfiguration
   {
      MaxLengthStrategy = new CustomKeyedValueObjectMaxLengthStrategy((type, keyType) =>
      {
         if (type == typeof(ProductName))
            return 200;

         return MaxLengthChange.None; // Max length stays unchanged
      })
   }
})
```

## Behavioral Changes

The following changes do not break compilation, but they change what your code does at runtime.

### Factory Methods and Parsing

- **`TryCreate` no longer promises a non-null result when `NullInFactoryMethodsYieldsNull = true`** -
  With this setting, `TryCreate(null, out var obj)` returns `true` and leaves `obj` as `null`. The
  generated `out` parameter therefore no longer carries `[NotNullWhen(true)]`. The runtime behavior
  is unchanged; only the nullability contract now describes it correctly. As a result, the compiler
  can report new `CS8602` warnings where you dereference the result after a successful call. Add a
  null check to fix them. See
  [Null Value Handling](Value-Objects-Customization#null-value-handling).
- **`Parse` and `TryParse` reject empty input when `EmptyStringInFactoryMethodsYieldsNull = true`** -
  For a string-keyed reference Value Object with this setting, the generated `Parse` now throws a
  `FormatException` for empty or whitespace-only input. It previously returned `null` even though the
  return type is non-nullable. `TryParse` now returns `false` for such input instead of returning
  `true` with a `null` result. Because ASP.NET Core binds parameters through `IParsable<T>` and
  `ISpanParsable<T>` (minimal APIs, for example), empty input that used to bind to `null` now fails
  to bind. The MVC model binder of the ASP.NET Core integration package, the JSON and MessagePack
  integrations, and the factory methods `Create`, `TryCreate` and `Validate` are unchanged: empty
  input still yields `null` there.
  See [Empty String Handling](Value-Objects-Customization#empty-string-handling).

### Collections

- **Set comparison methods reject `null`** - The sets returned by `Empty.Set<T>()` and
  `SingleItem.Set<T>(item)` now throw an `ArgumentNullException` with the parameter name `other` when
  you pass `null` to `IsSubsetOf`, `IsSupersetOf`, `IsProperSubsetOf`, `IsProperSupersetOf`,
  `Overlaps` or `SetEquals`. Previously some of these methods returned `true` or `false` for a `null`
  argument, and others threw with the parameter name `source`. The new behavior matches
  `HashSet<T>`.
- **Dictionary members reject `null` keys** - The dictionaries returned by `Empty.Dictionary<TKey, TValue>()`
  and `SingleItem.Dictionary(key, value)` now throw an `ArgumentNullException` with the parameter
  name `key` when you pass a `null` key to the indexer, `ContainsKey` or `TryGetValue`.
  `SingleItem.Dictionary` also rejects a `null` key at creation time. Previously `ContainsKey` and
  `TryGetValue` returned `false` and the indexer threw a `KeyNotFoundException`. The new behavior
  matches `Dictionary<TKey, TValue>`.

### Serialization

- **Span-based JSON deserialization rejects non-string tokens (.NET 9+)** - On .NET 9 and later, the
  span-based `System.Text.Json` converter now throws a `JsonException` for any token that is neither
  a string nor a property name. Numbers and booleans were silently transcoded from their raw bytes
  and accepted before. This converter is used by string-based Smart Enums by default and by types
  with an `[ObjectFactory<ReadOnlySpan<char>>(UseForSerialization = SerializationFrameworks.SystemTextJson)]`.
  On .NET 8 such input already threw.
- **MessagePack serializes items of derived Smart Enum types** - Serializing an item through the
  runtime type of a derived (nested) Smart Enum class no longer throws an `InvalidCastException`. The
  resolver now wraps the formatter of the base type in a casting formatter for derived item types.
  A `[MessagePackFormatter]` attribute applied directly to the derived class is still honored.
- **Object factories with a ref-struct value type are ignored instead of failing** - MessagePack and
  Newtonsoft.Json now ignore an object factory whose value type is a ref struct, and
  System.Text.Json as well as the Swashbuckle schema filter ignore every ref-struct factory except
  `ReadOnlySpan<char>`. These frameworks fall back to the key-based conversion instead of failing
  during type initialization. The analyzer reports TTRESG108 for such a configuration.

### Entity Framework Core

- **Primitive collections of string-based Smart Enums receive the max length on the element** - The
  max length strategy now configures the element type of a primitive collection instead of the
  collection property itself. Previously the collection column got the length of a single item, for
  example `nvarchar(10)` for the whole collection. When you upgrade from v9 or from an earlier 10.x
  release, EF Core scaffolds a new migration for the affected columns.
- **Max length strategies skip types with an Entity Framework object factory** - The built-in max
  length strategies no longer apply to a type that has an
  `[ObjectFactory<T>(UseWithEntityFramework = true)]`, because the factory decides the persisted
  value and that value may be longer than the key. Columns that were limited automatically before
  are now unlimited, so expect a new EF migration. Configure the length explicitly with
  `HasMaxLength` if you need the limit. See
  [Configuration and Max Length Strategies](Smart-Enums-Framework-Integration#configuration-and-max-length-strategies).

### OpenAPI / Swashbuckle

- **The `AllOf` Smart Enum schema no longer emits a per-item `title`** - The `AllOf` variant now
  combines all items into a single `enum` subschema, because a conjunction of per-item `const`
  subschemas can never be satisfied. Set
  `SmartEnumSchemaExtension = SmartEnumSchemaExtension.VarNamesFromStringRepresentation` (or
  `VarNamesFromDotnetIdentifiers`) to expose the item names through the `x-enum-varnames` extension
  instead. See
  [Available Options](Smart-Enums-Framework-Integration#available-options).

## Discriminated Unions: Configurable Parameter Names in Switch/Map

v10 adds the `NestedUnionParameterNames` option for configuring the `Switch` and `Map` parameter
names of nested Regular Unions. This is **not** a breaking change: the default behavior is unchanged.
By default the parameter names still include the intermediate type names to avoid conflicts.

**Default (unchanged):**

```csharp
failure.Switch(
   failureNotFound: notFound => ...,
   failureUnauthorized: unauthorized => ...
);
```

Set `NestedUnionParameterNames = NestedUnionParameterNameGeneration.Simple` on the union to opt into
the shorter names that omit the intermediate type names:

```csharp
[RegularUnion(NestedUnionParameterNames = NestedUnionParameterNameGeneration.Simple)]

failure.Switch(
   notFound: notFound => ...,
   unauthorized: unauthorized => ...
);
```

See [Configuring nested union parameter names](Discriminated-Unions-Customization#configuring-nested-union-parameter-names) for details.

## Unions: `[RegularUnion]` and `[AdHocUnion]` are the recommended attributes (10.7.0)

Version 10.7.0 adds the attribute `[RegularUnion]` for regular unions and the generic attribute `[AdHocUnion<T1, T2>]` (2 to 5 member types) for ad hoc unions. They are the recommended attributes. The non-generic `[Union]` and the generic `[Union<T1, T2>]` stay supported and generate the same code.

This is **not** a breaking change: the analyzer reports only the suggestion TTRESG1002 (Info) for `[Union]` and `[Union<T1, T2>]`, and a suggestion does not fail a build, also in a project with `TreatWarningsAsErrors`.

To switch, apply the code fix of the suggestion TTRESG1002 to the whole solution in Rider or Visual Studio, or run `dotnet format analyzers --diagnostics TTRESG1002 --severity info`. One run replaces both attributes.

See [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](Discriminated-Unions#regularunion-adhocunion-and-union) for the details.

## Entity Framework Core packages accept one major version (10.7.0, BREAKING CHANGE)

Since version 10.7.0 each `Thinktecture.Runtime.Extensions.EntityFrameworkCore` package depends on one major version of Entity Framework Core: `EntityFrameworkCore8` on version 8, `EntityFrameworkCore9` on version 9, `EntityFrameworkCore10` on version 10, and `EntityFrameworkCore11` on version 11. The preview and release candidate versions of the next major version are excluded as well.

This is a breaking change for a project that combines a package with a newer major version of Entity Framework Core, for example `EntityFrameworkCore8` with Entity Framework Core 10. Until version 10.6.0 NuGet restored such a project without a message, and some of these combinations worked. Now the restore fails with the error NU1107 (version conflict). The following message is from a project with `EntityFrameworkCore10` and Entity Framework Core 11:

```text
error NU1107: Version conflict detected for Microsoft.EntityFrameworkCore.Relational. Install/reference Microsoft.EntityFrameworkCore.Relational 11.0.0 directly to project MyApp to resolve this issue.
 MyApp -> Microsoft.EntityFrameworkCore.Sqlite 11.0.0 -> Microsoft.EntityFrameworkCore.Sqlite.Core 11.0.0 -> Microsoft.EntityFrameworkCore.Relational (>= 11.0.0 && < 12.0.0-a)
 MyApp -> Thinktecture.Runtime.Extensions.EntityFrameworkCore10 10.7.0 -> Microsoft.EntityFrameworkCore.Relational (>= 10.0.13 && < 11.0.0-a).
```

The last line names the Thinktecture package and the versions of Entity Framework Core that it accepts. `< 11.0.0-a` means: lower than version 11.0.0 and lower than its preview and release candidate versions. NuGet can report the same conflict for `Microsoft.EntityFrameworkCore`.

The message proposes to reference the Entity Framework Core package directly. Do not follow this proposal, because it leads to a combination that is not supported. Replace the reference to the Thinktecture package with the package that matches the version of Entity Framework Core. All packages have the same API, so the code stays as it is.

The same mismatch can show two other messages. The remedy is the same in both cases: replace the Thinktecture package.

- **NU1608 (warning).** When the project references `Microsoft.EntityFrameworkCore` or `Microsoft.EntityFrameworkCore.Relational` directly, NuGet can report the warning NU1608 instead of the error: `Detected package version outside of dependency constraint: Thinktecture.Runtime.Extensions.EntityFrameworkCore10 10.7.0 requires Microsoft.EntityFrameworkCore (>= 10.0.13 && < 11.0.0-a) but version Microsoft.EntityFrameworkCore 11.0.0 was resolved.` The restore succeeds, but the combination is not supported.
- **CS0012 (compiler error).** A project can restore without a message and then fail to compile when three conditions hold: the project uses central package management, `CentralPackageTransitivePinningEnabled` is set, and a `PackageVersion` entry pins an Entity Framework Core package to version 11 or later while the Thinktecture package is for an older major version. The compiler then reports `error CS0012: The type 'DbContextOptionsBuilder' is defined in an assembly that is not referenced. You must add a reference to assembly 'Microsoft.EntityFrameworkCore, ...'` (observed with .NET SDK 11.0.100). Do not add the assembly reference.

The reason for the limit: each package is compiled against one major version of Entity Framework Core. Without the limit, an older package fails with Entity Framework Core 11 at run time with a `TypeLoadException`, see [Entity Framework Core Integration](Smart-Enums-Framework-Integration#entity-framework-core-integration).
