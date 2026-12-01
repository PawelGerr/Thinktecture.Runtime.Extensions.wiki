Smart Enums seamlessly integrate with popular .NET frameworks and libraries. This section covers integration with JSON serialization, MessagePack, ASP.NET Core, and Entity Framework Core.

> **Note:** The integrations described in this document apply to **keyed** Smart Enums (`[SmartEnum<TKey>]`). Keyless Smart Enums (`[SmartEnum]`) have no underlying key value, so they do not support JSON serialization, MessagePack serialization, or EF Core value conversion.

* [JSON Serialization](#json-serialization)
    * [Option 1: Project dependency (JSON)](#option-1-make-project-with-smart-enums-depend-on-corresponding-nuget-package)
    * [Option 2: Register converter (JSON)](#option-2-register-json-converter-with-json-serializer-settings)
    * [JSON null and dictionary keys](#json-null-and-dictionary-keys)
* [Zero-Allocation JSON Deserialization](#zero-allocation-json-deserialization)
* [MessagePack Serialization](#messagepack-serialization)
    * [Option 1: Project dependency (MessagePack)](#option-1-make-project-with-smart-enums-depend-on-nuget-package)
    * [Option 2: Register resolver (MessagePack)](#option-2-register-messagepack-formatterresolver-with-messagepack-serializer-options)
* [Multi-Format Serialization](#multi-format-serialization)
    * [Custom Conversion Across All Formats](#custom-conversion-across-all-formats)
    * [Targeting Specific Frameworks](#targeting-specific-frameworks)
* [ASP.NET Core Integration](#aspnet-core-integration)
    * [Minimal Api](#minimal-api)
    * [ASP.NET Core MVC (Controllers)](#aspnet-core-mvc-controllers)
* [OpenAPI/Swashbuckle Integration](#openapiswashbuckle-integration)
* [Entity Framework Core Integration](#entity-framework-core-integration)
    * [Option 1: Via DbContextOptionsBuilder](#option-1-registration-of-the-valueconverter-via-extension-method-for-dbcontextoptionsbuilder)
    * [Option 2: Via ModelBuilder](#option-2-registration-of-the-valueconverter-via-extension-method-for-modelbuilder)
    * [Option 3: Via EntityTypeBuilder](#option-3-registration-of-the-valueconverter-via-extension-method-for-entitytypebuilder)
    * [Option 4: Via PropertyBuilder](#option-4-registration-of-the-valueconverter-via-extension-method-for-propertybuilder)
    * [Option 5: Via ComplexTypePropertyBuilder](#option-5-registration-of-the-valueconverter-via-extension-method-for-complextypepropertybuilder)
    * [Option 6: Via PrimitiveCollectionBuilder](#option-6-registration-of-the-valueconverter-via-extension-method-for-primitivecollectionbuilder)
    * [Option 7: Manual registration](#option-7-manual-registration-of-the-valueconverter)
    * [Configuration and Max Length Strategies](#configuration-and-max-length-strategies)
* [Logging with Serilog](#logging-with-serilog)

## JSON Serialization

Smart Enums support both major JSON serialization libraries in .NET:

### Required Packages

* System.Text.Json: [![Thinktecture.Runtime.Extensions.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json/)
* Newtonsoft.Json: [![Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Newtonsoft.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Newtonsoft.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json/)

You have two options for enabling JSON serialization:

### Option 1: Make project with Smart Enums depend on corresponding NuGet package

The easiest way is to make [Thinktecture.Runtime.Extensions.Json](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json) / [Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json/) a dependency of the project(s) the Smart Enums are in. The dependency doesn't have to be a direct one but transitive as well.
Both NuGet packages activate generation of additional code that flags the Smart Enum with a `JsonConverterAttribute`. This way the Smart Enum can be converted to and from JSON without extra code.

### Option 2: Register JSON converter with JSON serializer settings

If making previously mentioned NuGet package a dependency of project(s) with Smart Enums is not possible or desirable, then the other option is to register a JSON converter with *JSON serializer settings*. By using a JSON converter directly, the NuGet package can be installed in any project where the *JSON settings* are configured.

* Use `ThinktectureJsonConverterFactory` with `System.Text.Json`
* Use `ThinktectureNewtonsoftJsonConverterFactory` with `Newtonsoft.Json`

An example for ASP.NET Core application using `System.Text.Json`:

```csharp
var webHost = new HostBuilder()
              .ConfigureServices(collection =>
               {
                  collection.AddMvc()
                            .AddJsonOptions(options => options.JsonSerializerOptions
                                                              .Converters
                                                              .Add(new ThinktectureJsonConverterFactory()));
               });
```

An example for minimal apis:

```csharp
var builder = WebApplication.CreateBuilder();

builder.Services
       .ConfigureHttpJsonOptions(options => options.SerializerOptions
                                                   .Converters
                                                   .Add(new ThinktectureJsonConverterFactory()));
```

The code for `Newtonsoft.Json` is almost identical:

```csharp
var webHost = new HostBuilder()
              .ConfigureServices(collection =>
               {
                   collection.AddMvc()
                             .AddNewtonsoftJson(options => options.SerializerSettings
                                                                  .Converters
                                                                  .Add(new ThinktectureNewtonsoftJsonConverterFactory()));
               });
```

#### Limiting Serialization Code Generation

By default, the source generator produces serialization support for all referenced frameworks. To limit code generation to specific frameworks, use the `SerializationFrameworks` property on the `SmartEnumAttribute`:

```csharp
[SmartEnum<string>(SerializationFrameworks = SerializationFrameworks.SystemTextJson)]
public partial class ProductType
{
```

Available values: `SerializationFrameworks.All` (default), `SerializationFrameworks.SystemTextJson`, `SerializationFrameworks.NewtonsoftJson`, `SerializationFrameworks.MessagePack`. Values can be combined with `|`.

### JSON `null` and dictionary keys

This section describes `System.Text.Json`. In this section, an *object factory for `System.Text.Json`* is an `[ObjectFactory<T>]` whose `UseForSerialization` includes `SerializationFrameworks.SystemTextJson`, see [UseForSerialization](Object-Factories#useforserialization).

A JSON `null` gives `null`, because a Smart Enum is a class. No item is looked up for it.

A Smart Enum can be the key of a dictionary in two cases. The Smart Enum is then written as the name of the JSON property.

The first case is a Smart Enum with a `string` key and without an object factory for `System.Text.Json`:

```csharp
var stock = new Dictionary<ProductType, int> { [ProductType.Electronics] = 1 };

var json = JsonSerializer.Serialize(stock);
Console.WriteLine(json); // {"Electronics":1}

var deserialized = JsonSerializer.Deserialize<Dictionary<ProductType, int>>(json);
```

The second case is a Smart Enum with an `[ObjectFactory<string>]` or an `[ObjectFactory<ReadOnlySpan<char>>]` for `System.Text.Json`. This case also applies when the key of the Smart Enum is not a `string`. The value of the object factory is then the name of the JSON property.

No other Smart Enum can be the key of a dictionary. Examples are a Smart Enum with an `int` key and a keyless Smart Enum, both without an object factory for `System.Text.Json`. Another example is a Smart Enum with a `string` key and an `[ObjectFactory<int>]` for `System.Text.Json`. Serialization and deserialization throw a `NotSupportedException` for such a dictionary.

## Zero-Allocation JSON Deserialization

String-based Smart Enums automatically benefit from zero-allocation JSON deserialization when using `System.Text.Json`. The library transcodes the raw UTF-8 JSON bytes directly to a `ReadOnlySpan<char>` and performs the enum lookup without allocating a `string` on the heap.

This happens transparently -- no code changes required. Both the source-generated `[JsonConverterAttribute]` and the `ThinktectureJsonConverterFactory` automatically select the span-based converter when available.

To disable this optimization per Smart Enum, use `DisableSpanBasedJsonConversion = true` on the `SmartEnumAttribute`:

```csharp
[SmartEnum<string>(DisableSpanBasedJsonConversion = true)]
public partial class ProductType
{
    public static readonly ProductType Electronics = new("Electronics");
    public static readonly ProductType Clothing = new("Clothing");
}
```

When using `ThinktectureJsonConverterFactory` directly, you can also control span-based deserialization at runtime:

```csharp
// Opt out of span-based deserialization for specific types at runtime
var factory = new ThinktectureJsonConverterFactory(
    skipObjectsWithJsonConverterAttribute: true,
    skipSpanBasedDeserialization: type => type == typeof(SomeSpecificType));
```

## MessagePack Serialization

MessagePack is a fast and compact binary serialization format. Smart Enums provide full support for MessagePack serialization.

### Required Package

[![Thinktecture.Runtime.Extensions.MessagePack](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.MessagePack.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.MessagePack)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.MessagePack/)

You have two options for enabling MessagePack serialization:

### Option 1: Make project with Smart Enums depend on NuGet package

The easiest way is to make [Thinktecture.Runtime.Extensions.MessagePack](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.MessagePack) a dependency of the project(s) the Smart Enums are in. The dependency doesn't have to be a direct one but transitive as well.
The NuGet package activates generation of additional code that flags the Smart Enums with a `MessagePackFormatterAttribute`. This way the Smart Enum can be converted to and from MessagePack without extra code.

### Option 2: Register MessagePack FormatterResolver with MessagePack serializer options

If making previously mentioned NuGet package a dependency of project(s) with Smart Enums is not possible or desirable, then the other option is to register the MessagePack formatter with *MessagePack serializer options*. By using the `ThinktectureMessageFormatterResolver` directly, the NuGet package can be installed in any project where the *MessagePack options* are configured.

An example of a round-trip-serialization of the Smart Enum `ProductType.Electronics`:

```csharp
// Use "ThinktectureMessageFormatterResolver"
var resolver = CompositeResolver.Create(ThinktectureMessageFormatterResolver.Instance, StandardResolver.Instance);
var options = MessagePackSerializerOptions.Standard.WithResolver(resolver);

var productType = ProductType.Electronics;

// Serialize to MessagePack
var bytes = MessagePackSerializer.Serialize(productType, options, CancellationToken.None);

// Deserialize from MessagePack
var deserializedProductType = MessagePackSerializer.Deserialize<ProductType>(bytes, options, CancellationToken.None);
```

## Multi-Format Serialization

When your application uses multiple serialization frameworks simultaneously (System.Text.Json, Newtonsoft.Json, MessagePack), the simplest way to ensure all three work is the **project dependency approach**: reference all three integration packages from the project containing your Smart Enums.

- `Thinktecture.Runtime.Extensions.Json` (System.Text.Json)
- `Thinktecture.Runtime.Extensions.Newtonsoft.Json` (Newtonsoft.Json)
- `Thinktecture.Runtime.Extensions.MessagePack` (MessagePack)

Each package triggers source-generated converters that use the same key-based `Get` lookup, so all formats produce consistent round-trip results automatically. This is all you need -- no `[ObjectFactory]` attribute required.

> **Note:** Zero-allocation JSON deserialization is a System.Text.Json-only optimization. The other formats continue using standard key-based conversion.

> **Note:** Keyless Smart Enums (`[SmartEnum]`) have no key, so they require `[ObjectFactory<T>]` for any serialization. See [Object Factories -- Smart Enums](Object-Factories#smart-enums) for details.

### Custom Conversion Across All Formats

If you need to override the default key-based conversion with a custom format, apply `[ObjectFactory<T>]` with `UseForSerialization = SerializationFrameworks.All`. All three frameworks will then use your custom `Validate` and `ToValue` methods instead of the key.

The idiomatic Smart Enum approach stores the serialization value as per-item data in a constructor parameter:

```csharp
[SmartEnum<int>]
[ObjectFactory<string>(UseForSerialization = SerializationFrameworks.All)]
public partial class ShippingMethod
{
   public static readonly ShippingMethod Standard = new(1, slug: "standard");
   public static readonly ShippingMethod Express = new(2, slug: "express");
   public static readonly ShippingMethod Overnight = new(3, slug: "overnight");

   // The generated constructor has a parameter for this property
   public string Slug { get; }

   public static ValidationError? Validate(
      string? value, IFormatProvider? provider, out ShippingMethod? item)
   {
      item = Items.FirstOrDefault(i => i.Slug.Equals(value, StringComparison.OrdinalIgnoreCase));
      return item is null ? new ValidationError($"Unknown shipping method '{value}'") : null;
   }

   public string ToValue() => Slug;
}
```

All three frameworks will serialize `ShippingMethod.Express` as `"express"` and deserialize it using the same `Validate` method.

### Targeting Specific Frameworks

Use the `SerializationFrameworks` enum to target individual frameworks. This is useful when one framework needs a different representation (e.g., `byte[]` for MessagePack):

| Value            | Description                              |
|------------------|------------------------------------------|
| `None`           | No serialization integration             |
| `All`            | All supported frameworks                 |
| `Json`           | System.Text.Json + Newtonsoft.Json       |
| `SystemTextJson` | System.Text.Json only                    |
| `NewtonsoftJson` | Newtonsoft.Json only                     |
| `MessagePack`    | MessagePack only                         |

Multiple `[ObjectFactory]` attributes can target different frameworks with non-overlapping `UseForSerialization` values. See [Object Factories -- Multiple Object Factories](Object-Factories#multiple-object-factories) for details.

> **Tip:** The `SerializationFrameworks` property on `[SmartEnum<TKey>]` controls which frameworks get key-based converters. `[ObjectFactory<T>]` provides alternative custom conversion that takes priority over key-based conversion when both are present.

## ASP.NET Core Integration

For seamless integration with ASP.NET Core we need both JSON serialization and model binding support.

> **Tip**: See [Convert from/to non-key type](Smart-Enums-Customization#conversion-fromto-non-key-type) to customize model binding behavior by implementing string conversion methods.

### Minimal Api

The parameter binding of Minimal APIs is not as capable as the model binding of MVC controllers. To make a type bindable it has to implement either `TryParse` or `BindAsync`. A Smart Enum implements `TryParse` (interface `IParsable<T>`) if the key implements `IParsable<T>`, so it can be used with Minimal Apis without any changes.

> **Request Delegate Generator:** With the Request Delegate Generator of ASP.NET Core (`EnableRequestDelegateGenerator`, `PublishAot` or `PublishTrimmed`), a Smart Enum needs the interface `IParsable<T>` in your declaration. See [Other source generators in the same project](Source-Generator-Configuration#other-source-generators-in-the-same-project).

> **Limitation:** Minimal API binding has limited support for returning detailed validation errors. All binding means (`TryParse` and `BindAsync`) don't allow passing custom validation errors to be returned to the client. The only information that can be passed is a `bool` indicating whether the parameter could be bound or not. If binding fails, it typically results in a generic `400 Bad Request` response.

> **JSON request body:** A Smart Enum in a JSON request body is read by the JSON converter and not by `TryParse`. For an unknown key, the JSON converter throws a `JsonException` with a message like `There is no item of type 'ProductType' with the identifier 'Unknown'.` See [Minimal API: validation errors in a JSON request body](Value-Objects-Framework-Integration#minimal-api-validation-errors-in-a-json-request-body) for the response and for the ways to return the message to the client.

### ASP.NET Core MVC (Controllers)

**Required Package**
[![Thinktecture.Runtime.Extensions.AspNetCore](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.AspNetCore.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.AspNetCore)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.AspNetCore/)

ASP.NET MVC gives us more control during model binding. For example, if we expect from client a `ProductType` and receive the (invalid) value `SomeValue`, then the ASP.NET Core `ModelState` must become invalid. In this case we can reject (or let [ApiControllerAttribute](https://docs.microsoft.com/en-us/aspnet/core/web-api/?#apicontroller-attribute) reject) the request.

By rejecting the request, the client gets the status code `BadRequest (400)` and the error:

```JSON
{
  "productType": [
    "The enumeration item of type 'ProductType' with identifier 'SomeValue' is not valid."
  ]
}
```

To help out the *Model Binding* we have to register the `ThinktectureModelBinderProvider` with ASP.NET Core. By using the custom model binder, the NuGet package can be installed in any project where ASP.NET Core is configured.

> Place the "ThinktectureModelBinderProvider" before default providers, so they don't try to bind Smart Enums and Value Objects.

```csharp
var webHost = new HostBuilder()
              .ConfigureServices(collection =>
              {
                   collection.AddMvc(options => options.ModelBinderProviders
                                                       .Insert(0, new ThinktectureModelBinderProvider()));
              });
```

#### Model Binding Configuration Options

The `ThinktectureModelBinderProvider` supports several configuration options to customize how Smart Enums are handled during model binding:

```csharp
// Configure with custom options
var provider = new ThinktectureModelBinderProvider(
    skipBindingFromBody: true    // Default: true
);
```

- **skipBindingFromBody**: When true (default), skips model binding for values coming from request body, allowing the JSON serializer to handle the conversion instead.

## OpenAPI/Swashbuckle Integration

Smart Enums can be integrated with Swashbuckle to provide OpenAPI documentation for Web APIs. This generates OpenAPI schemas that represent Smart Enums as their key type with enumerated allowed values, so API consumers see the valid options in the documentation.

**Required Package**
[![Thinktecture.Runtime.Extensions.Swashbuckle](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Swashbuckle.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Swashbuckle)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Swashbuckle/)

### Configuration

To enable OpenAPI support for Smart Enums, register the Thinktecture OpenAPI filters with dependency injection:

```csharp
services.AddEndpointsApiExplorer()
        .AddSwaggerGen(options => options.SwaggerDoc("v1", new OpenApiInfo { Title = "My API", Version = "v1" }))
        .AddThinktectureOpenApiFilters();
```

You can customize the OpenAPI schema generation with options:

```csharp
services.AddThinktectureOpenApiFilters(options =>
{
    // Configure the schema filter type
    options.SmartEnumSchemaFilter = SmartEnumSchemaFilter.Default;

    // Additionally configure how Smart Enums are represented in the schema
    options.SmartEnumSchemaExtension = SmartEnumSchemaExtension.VarNamesFromStringRepresentation;
});
```

### Available Options

**Schema Filters**

The `SmartEnumSchemaFilter` option determines how Smart Enums are represented in the OpenAPI schema:

- `Default`: Uses `enum: [ key1, key2 ]`
- `OneOf`: Uses `oneOf: [ { "title": "key1", "const": "key1" } ]`
- `AnyOf`: Uses `anyOf: [ { "title": "key1", "const": "key1" } ]`
- `AllOf`: Combines all items into a single `enum` subschema appended to `allOf`, for example `allOf: [ { "enum": [ "key1", "key2" ] } ]` (a per-item `const` conjunction would be unsatisfiable). Any pre-existing `allOf` entries, such as a `$ref`, are preserved.
- `FromDependencyInjection`: Resolves implementation of `ISmartEnumSchemaFilter` from dependency injection

**Schema Extensions**

The `SmartEnumSchemaExtension` option controls what additional information is added to the schema:

- `None` (default): No additional schema extensions
- `VarNamesFromStringRepresentation`: Extends the schema with `x-enum-varnames` using the string representation of the items
- `VarNamesFromDotnetIdentifiers`: Extends the schema with `x-enum-varnames` using the .NET identifiers of the items
- `FromDependencyInjection`: Resolves implementation of `ISmartEnumSchemaExtension` from dependency injection

With the default configuration, the generated schema for a string-based Smart Enum like `ProductType` looks like this:

```json
"schemas": {
  "ProductType": {
    "enum": [
      "Books",
      "Electronics",
      ...
    ],
    "type": "string"
  }
}
```

## Entity Framework Core Integration

Entity Framework Core provides [Value Conversion](https://docs.microsoft.com/en-us/ef/core/modeling/value-conversions). By providing a *value converter*, EF Core can convert a Smart Enum (like `ProductType`) to and from a primitive type (like `string`) when persisting the data and when reading the value from database.

Choose the package that matches your EF Core version:

[![Thinktecture.Runtime.Extensions.EntityFrameworkCore9](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore9.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore9)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore9/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore10](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore10.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore10)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore10/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore11](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore11.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore11)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11/)

Use the package that matches the major version of Entity Framework Core. `Thinktecture.Runtime.Extensions.EntityFrameworkCore11` requires .NET 11, because Entity Framework Core 11 requires it.

Since version 10.7.0 each package accepts one major version of Entity Framework Core only. For example, `Thinktecture.Runtime.Extensions.EntityFrameworkCore10` accepts Entity Framework Core 10 and rejects version 11, including its preview and release candidate versions. When a project combines a package with a newer major version of Entity Framework Core, NuGet reports the error NU1107 (version conflict) for `Microsoft.EntityFrameworkCore` or `Microsoft.EntityFrameworkCore.Relational` during restore. The message proposes to reference the Entity Framework Core package directly. Do not follow this proposal. Replace the Thinktecture package with the package that matches. When the project already references the Entity Framework Core package directly, NuGet can report the warning NU1608 instead of the error, and the remedy is the same. See [Entity Framework Core packages accept one major version](Migration-from-v9-to-v10#entity-framework-core-packages-accept-one-major-version-1070-breaking-change) for the messages of this mismatch.

The reason for this limit: each package is compiled against one major version, and Entity Framework Core can change its convention interfaces in a new major version. Without this limit, an older package fails with Entity Framework Core 11 at run time: `UseThinktectureValueConverters()` throws a `TypeLoadException` for `IPropertyElementTypeChangedConvention` when Entity Framework Core builds the model.

You have seven options for setting up EF Core integration:

| Option                                                | Scope                                                                                   |
|-------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Option 1: Via `DbContextOptionsBuilder` (recommended) | Global registration without touching `OnModelCreating`                                  |
| Option 2: Via `ModelBuilder`                          | Automatic registration of all Smart Enums and Value Objects in the entire model         |
| Option 3: Via `EntityTypeBuilder`                     | Selective registration for specific entities, owned types, or complex types             |
| Option 4: Via `PropertyBuilder`                       | Individual property registration within an entity configuration                         |
| Option 5: Via `ComplexTypePropertyBuilder`            | Individual property registration within a complex type                                  |
| Option 6: Via `PrimitiveCollectionBuilder`            | Registration for a primitive collection property                                        |
| Option 7: Manual registration                         | Full control over individual property conversions; no additional NuGet package required |

> **Configuration support:** All options except Option 7 accept an optional `Configuration` parameter for controlling max length strategies and other settings. Their parameterless overloads use `Configuration.Default`, which automatically calculates max length for string-based Smart Enums (using `DefaultSmartEnumMaxLengthStrategy`). See [Configuration and Max Length Strategies](#configuration-and-max-length-strategies) for details.

### Option 1: Registration of the ValueConverter via extension method for `DbContextOptionsBuilder`

The recommended approach is to use the extension method `UseThinktectureValueConverters` for the `DbContextOptionsBuilder`. This applies globally without requiring changes to `OnModelCreating`.

Install the appropriate NuGet package for [EF Core 9](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore9/), [EF Core 10](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore10/) or [EF Core 11](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11/).

**Default configuration** (recommended):

```csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           .UseSqlServer(connectionString)
                                           .UseThinktectureValueConverters());
```

### Option 2: Registration of the ValueConverter via extension method for `ModelBuilder`

You can use the extension method `AddThinktectureValueConverters` on `ModelBuilder` to register value converters for all Smart Enums and Value Objects in the entire model.

**Basic usage** (automatic configuration):

```csharp
public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.AddThinktectureValueConverters();
   }
}
```

### Option 3: Registration of the ValueConverter via extension method for `EntityTypeBuilder`

You can configure value converters at the entity level using the `AddThinktectureValueConverters` extension method on `EntityTypeBuilder`. This approach allows you to apply value converters only to specific entities.

```csharp
public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.HasKey(p => p.Id);

         // Apply value converters to all Smart Enums and Value Objects in this entity
         builder.AddThinktectureValueConverters();
      });
   }
}
```

This method is also available for owned entities through the `OwnedNavigationBuilder`:

```csharp
modelBuilder.Entity<Order>(builder =>
{
    builder.OwnsOne(o => o.ShippingDetails, detailsBuilder =>
    {
        // Apply value converters to all Smart Enums and Value Objects in this owned entity
        detailsBuilder.AddThinktectureValueConverters();
    });
});
```

Method overload for `ComplexPropertyBuilder`:

You can also use the `AddThinktectureValueConverters` extension method with `ComplexPropertyBuilder` to apply value converters to complex types:

```csharp
modelBuilder.Entity<Product>(builder =>
{
   builder.ComplexProperty(p => p.Details, detailsBuilder =>
   {
      // Apply value converters to all Smart Enums and Value Objects in this complex type
      detailsBuilder.AddThinktectureValueConverters();
   });
});
```

### Option 4: Registration of the ValueConverter via extension method for `PropertyBuilder`

You can configure a single property to use a value converter with the `HasThinktectureValueConverter` extension method on `PropertyBuilder<T>`.

```csharp
public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.Property(p => p.ProductType)
                .HasThinktectureValueConverter();
      });
   }
}
```

### Option 5: Registration of the ValueConverter via extension method for `ComplexTypePropertyBuilder`

You can configure a property inside a complex type to use a value converter with the `HasThinktectureValueConverter` extension method on `ComplexTypePropertyBuilder<T>`.

```csharp
public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.ComplexProperty(p => p.Details, detailsBuilder =>
         {
            detailsBuilder.Property(d => d.ProductType)
                          .HasThinktectureValueConverter();
         });
      });
   }
}
```

### Option 6: Registration of the ValueConverter via extension method for `PrimitiveCollectionBuilder`

You can configure a primitive collection property to use value conversion with the `HasThinktectureValueConverter` extension method on `PrimitiveCollectionBuilder<T>`.

```csharp
public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.PrimitiveCollection(p => p.ProductTypes)
                .HasThinktectureValueConverter();
      });
   }
}
```

### Option 7: Manual registration of the ValueConverter

The registration of a value converter can be done manually by using one of the method overloads of `HasConversion` in `OnModelCreating`. This approach does not require any additional NuGet package.

```csharp
// Entity
public class Product
{
   // other properties...

   public ProductType ProductType { get; private set; }
}

public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
        builder.Property(p => p.ProductType)
               .HasConversion(p => p.Key,
                              key => ProductType.Get(key));
      });
   }
}
```

### Configuration and Max Length Strategies

All options except [Option 7](#option-7-manual-registration-of-the-valueconverter) accept an optional `Configuration` parameter. The parameterless overloads use `Configuration.Default`, which automatically calculates max length for string-based Smart Enums.

`Configuration.Default` automatically:

- Calculates max length for string-based Smart Enums from their items
- Rounds up to the next multiple of 10
- Does not overwrite existing max length configurations

**Custom Configuration example:**

```csharp
new Configuration
{
   SmartEnums = new SmartEnumConfiguration
   {
      // Choose a max length strategy
      MaxLengthStrategy = DefaultSmartEnumMaxLengthStrategy.Instance
   },
   KeyedValueObjects = new KeyedValueObjectConfiguration
   {
      MaxLengthStrategy = new CustomKeyedValueObjectMaxLengthStrategy((type, keyType) =>
      {
         if (type == typeof(ProductName))
            return 200;

         return MaxLengthChange.None;
      })
   }
}
```

**Available max length strategies:**

For Smart Enums:

- `DefaultSmartEnumMaxLengthStrategy.Instance` - Automatically calculates max length from string-based enum items, rounds to next 10
- `FixedSmartEnumMaxLengthStrategy` - Sets a fixed max length for all smart enums
- `CustomSmartEnumMaxLengthStrategy` - Custom logic via delegate
- `NoOpSmartEnumMaxLengthStrategy.Instance` - No automatic max length configuration

For Keyed Value Objects:

- `FixedKeyedValueObjectMaxLengthStrategy` - Sets a fixed max length for all keyed value objects
- `CustomKeyedValueObjectMaxLengthStrategy` - Custom logic via delegate
- `NoOpKeyedValueObjectMaxLengthStrategy.Instance` - No automatic max length configuration (default)

> **Note:** No max length strategy is applied to a type with an `[ObjectFactory<T>(UseWithEntityFramework = true)]`, because the persisted value comes from the factory and may differ from the key. Configure the max length explicitly with `HasMaxLength` for such types.

## Logging with Serilog

Keyed Smart Enums are logged as their underlying key when the Serilog destructuring integration is registered. For example, `OrderStatus.Paid` logs as `"Paid"` rather than a full object graph.

Install the package and register once at startup:

```csharp
using Thinktecture;

Log.Logger = new LoggerConfiguration()
    .Destructure.UsingThinktectureRuntimeExtensions()
    .WriteTo.Console()
    .CreateLogger();
```

> **Note:** Keyless Smart Enums have no underlying key and are not handled by the Thinktecture destructurer -- Serilog's default object destructuring applies to them.

For full details -- string rendering options, the `TypesToRenderAsString` flag, caveats, and behavior for other type families -- see [Logging with Serilog](Serilog.md).

