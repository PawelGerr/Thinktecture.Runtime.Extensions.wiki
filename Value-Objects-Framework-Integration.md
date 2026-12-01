Value Objects seamlessly integrate with popular .NET frameworks and libraries. This section covers integration with JSON serialization, MessagePack, ASP.NET Core, and Entity Framework Core.

* [JSON Serialization](#json-serialization)
    * [Option 1: Project dependency (JSON)](#option-1-make-project-with-value-objects-depend-on-corresponding-nuget-package)
    * [Option 2: Register converter (JSON)](#option-2-register-json-converter-with-json-serializer-settings)
    * [Zero-Allocation JSON Deserialization](#zero-allocation-json-deserialization)
    * [JSON null and dictionary keys](#json-null-and-dictionary-keys)
* [MessagePack Serialization](#messagepack-serialization)
    * [Option 1: Project dependency (MessagePack)](#option-1-make-project-with-value-objects-depend-on-nuget-package)
    * [Option 2: Register resolver (MessagePack)](#option-2-register-messagepack-formatterresolver-with-messagepack-serializer-options)
* [Multi-Format Serialization](#multi-format-serialization)
    * [Custom Conversion Across All Formats](#custom-conversion-across-all-formats)
    * [Targeting Specific Frameworks](#targeting-specific-frameworks)
* [ASP.NET Core Integration](#aspnet-core-integration)
    * [Minimal Api](#minimal-api)
    * [Minimal API: validation errors in a JSON request body](#minimal-api-validation-errors-in-a-json-request-body)
    * [ASP.NET Core MVC (Controllers)](#aspnet-core-mvc-controllers)
* [OpenAPI/Swashbuckle Integration](#openapiswashbuckle-integration)
    * [Configuration](#configuration)
    * [Available Options](#available-options)
    * [Schema Output](#schema-output)
* [Support for Entity Framework Core](#support-for-entity-framework-core)
    * [Performance: Object Factory Types and EF Core](#performance-object-factory-types-and-ef-core)
    * [Option 1: Manual registration of the ValueConverter](#option-1-manual-registration-of-the-valueconverter)
    * [Option 2: Registration of the ValueConverter via extension method for `ModelBuilder`](#option-2-registration-of-the-valueconverter-via-extension-method-for-modelbuilder)
    * [Option 3: Registration of the ValueConverter via extension method for `EntityTypeBuilder`](#option-3-registration-of-the-valueconverter-via-extension-method-for-entitytypebuilder)
    * [Option 4: Registration of the ValueConverter via extension method for `DbContextOptionsBuilder`](#option-4-registration-of-the-valueconverter-via-extension-method-for-dbcontextoptionsbuilder)
    * [Option 5: Registration of the ValueConverter via extension method for `PropertyBuilder`](#option-5-registration-of-the-valueconverter-via-extension-method-for-propertybuilder)
    * [Option 6: Registration of the ValueConverter via extension method for `ComplexTypePropertyBuilder`](#option-6-registration-of-the-valueconverter-via-extension-method-for-complextypepropertybuilder)
    * [Option 7: Registration of the ValueConverter via extension method for `PrimitiveCollectionBuilder`](#option-7-registration-of-the-valueconverter-via-extension-method-for-primitivecollectionbuilder)
* [ASP.NET Core Minimal API: MaybeBound pattern](#aspnet-core-minimal-api-maybebound-pattern)
* [Logging with Serilog](#logging-with-serilog)

## JSON serialization

Depending on the concrete JSON library you use, you need a different NuGet package:

* For `System.Text.Json`: [![Thinktecture.Runtime.Extensions.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json/)
* For `Newtonsoft.Json`: [![Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Newtonsoft.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Newtonsoft.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json/)

There are 2 options to make the Value Objects *JSON convertible*.

### Option 1: Make project with Value Objects depend on corresponding NuGet package

The easiest way is to make [Thinktecture.Runtime.Extensions.Json](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json) / [Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json) a dependency of the project(s) the value objects are in. The dependency doesn't have to be a direct one but can be transitive as well.
Both NuGet packages lead to generation of JSON converters and flag the value object with a `JsonConverterAttribute`. This way the value objects can be converted to and from JSON without extra code.

### Option 2: Register JSON converter with JSON serializer settings

> This option is available for simple value objects only. Complex value objects require the project dependency approach (Option 1).

If adding the NuGet package to the Value Object project is not desirable, you can register a JSON converter factory at the serializer level instead. This allows the NuGet package to be installed in whichever project configures JSON settings.

* Use `ThinktectureJsonConverterFactory` with `System.Text.Json`
* Use `ThinktectureNewtonsoftJsonConverterFactory` with `Newtonsoft.Json`

An example for ASP.NET Core application using `System.Text.Json`:

```csharp
var builder = WebApplication.CreateBuilder();

builder.Services.AddControllers()
                .AddJsonOptions(options => options.JsonSerializerOptions
                                                  .Converters
                                                  .Add(new ThinktectureJsonConverterFactory()));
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
var builder = WebApplication.CreateBuilder();

builder.Services.AddControllers()
                .AddNewtonsoftJson(options => options.SerializerSettings
                                                     .Converters
                                                     .Add(new ThinktectureNewtonsoftJsonConverterFactory()));
```

### Zero-Allocation JSON Deserialization

Value Objects with `[ObjectFactory<ReadOnlySpan<char>>(UseForSerialization = SerializationFrameworks.SystemTextJson)]` automatically use zero-allocation JSON deserialization. This applies to System.Text.Json only -- Newtonsoft.Json and MessagePack continue using the regular string-based or key-based conversion. See [Object Factories -- Zero-Allocation JSON](Object-Factories#zero-allocation-json-with-readonlyspanchar) for details and examples.

### JSON `null` and dictionary keys

This section describes `System.Text.Json`. In this section, an *object factory for `System.Text.Json`* is an `[ObjectFactory<T>]` whose `UseForSerialization` includes `SerializationFrameworks.SystemTextJson`, see [UseForSerialization](Object-Factories#useforserialization).

The results depend on the type that `System.Text.Json` reads for the value object:

- A value object with an object factory for `System.Text.Json` is read as the type `T` of this object factory.
- Every other simple value object is read as its key type.
- Every other complex value object is read as a JSON object.

**JSON `null`**

A JSON `null` never reaches the factory method. Therefore, `ValidateFactoryArguments` does not run for it. The result depends on the type:

| Type                                                                                              | Result of a JSON `null`                                                                                                                                                                                  |
|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Class (simple or complex value object)                                                            | `null`                                                                                                                                                                                                   |
| `Nullable<T>` of a struct                                                                         | `null`                                                                                                                                                                                                   |
| Struct that is read as a reference type (e.g. `string`), as `ReadOnlySpan<char>` or as a JSON object | `JsonException` with the message `Cannot convert null to type "<type name>" because it doesn't allow default values.` With `AllowDefaultStructs = true`, the result is the default value of the struct. |
| Struct that is read as another value type, e.g. `int` or `decimal`                                | `JsonException` of `System.Text.Json`. Its message starts with `The JSON value could not be converted to`. `AllowDefaultStructs = true` does not change this result.                                     |

A simple struct with a key of a reference type cannot set `AllowDefaultStructs = true` (error TTRESG057). The setting is possible for a complex struct, and for a simple struct with a key of a value type.

`System.Text.Json` does not check the nullable annotations of your types by default. In a Minimal API, a request type like `record CreateProductRequest(ProductName Name)` therefore accepts the request body `{"name":null}`, and `Name` is `null`. To reject such a `null`, set `JsonSerializerOptions.RespectNullableAnnotations` to `true`. `System.Text.Json` then throws a `JsonException` for a `null` in a member that is not nullable. An example for Minimal APIs:

```csharp
builder.Services.ConfigureHttpJsonOptions(options => options.SerializerOptions.RespectNullableAnnotations = true);
```

**Dictionary keys**

A value object can be the key of a dictionary when `System.Text.Json` reads it as `string` or as `ReadOnlySpan<char>`. This condition holds in two cases. The value object is then written as the name of the JSON property. When the JSON is read, the factory method validates this name.

The first case is a value object with a `string` key and without an object factory for `System.Text.Json`:

```csharp
var stock = new Dictionary<ProductName, int> { [ProductName.Create("Milk")] = 1 };

var json = JsonSerializer.Serialize(stock);
Console.WriteLine(json); // {"Milk":1}

var deserialized = JsonSerializer.Deserialize<Dictionary<ProductName, int>>(json);
```

The second case is a value object with an `[ObjectFactory<string>]` or an `[ObjectFactory<ReadOnlySpan<char>>]` for `System.Text.Json`. This case also applies when the key of the value object is not a `string`, and to a complex value object. The value of the object factory is then the name of the JSON property.

No other value object can be the key of a dictionary. Examples are a value object with an `int` or `decimal` key and a complex value object, both without an object factory for `System.Text.Json`. Another example is a value object with a `string` key and an `[ObjectFactory<int>]` for `System.Text.Json`. Serialization and deserialization throw a `NotSupportedException` for such a dictionary.

## MessagePack serialization

* Required NuGet package: [![Thinktecture.Runtime.Extensions.MessagePack](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.MessagePack.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.MessagePack)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.MessagePack/)

There are 2 options to make the value objects *MessagePack serializable*.

### Option 1: Make project with Value Objects depend on NuGet package

The easiest way is to make [Thinktecture.Runtime.Extensions.MessagePack](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.MessagePack) a dependency of the project(s) the value objects are in. The dependency doesn't have to be a direct one but can be transitive as well.
The NuGet package leads to generation of a **MessagePack** formatter and flags the value object with a `MessagePackFormatterAttribute`. This way the value object can be serialized to and from **MessagePack** without extra code.

### Option 2: Register MessagePack FormatterResolver with MessagePack serializer options

> This option is available for simple value objects only. Complex value objects require the project dependency approach (Option 1).

If adding the NuGet package to the Value Object project is not desirable, you can register a formatter resolver at the serializer level instead. This allows the NuGet package to be installed in whichever project configures MessagePack options.

An example of a round-trip-serialization of the value object `ProductName`:

```csharp
// Use "ThinktectureMessageFormatterResolver"
var resolver = CompositeResolver.Create(ThinktectureMessageFormatterResolver.Instance, StandardResolver.Instance);
var options = MessagePackSerializerOptions.Standard.WithResolver(resolver);

ProductName chocolate = ProductName.Create("Chocolate");

// Serialize to MessagePack
var bytes = MessagePackSerializer.Serialize(chocolate, options, CancellationToken.None);

// Deserialize from MessagePack
var deserializedChocolate = MessagePackSerializer.Deserialize<ProductName>(bytes, options, CancellationToken.None);
```

## Multi-Format Serialization

When your application uses multiple serialization frameworks simultaneously (System.Text.Json, Newtonsoft.Json, MessagePack), the simplest way to ensure all three use the same conversion logic is the **project dependency approach**: reference all three integration packages from the project containing your Value Objects.

- `Thinktecture.Runtime.Extensions.Json` (System.Text.Json)
- `Thinktecture.Runtime.Extensions.Newtonsoft.Json` (Newtonsoft.Json)
- `Thinktecture.Runtime.Extensions.MessagePack` (MessagePack)

Each package triggers source-generated converters that use the same underlying factory method (`Create`/`Validate`), so all formats produce consistent round-trip results automatically. This is all you need -- no `[ObjectFactory]` attribute required.

### Custom Conversion Across All Formats

If you need to override the default key-based conversion with a custom format, apply `[ObjectFactory<T>]` with `UseForSerialization = SerializationFrameworks.All` so all three frameworks use your custom `Validate` and `ToValue` methods:

```csharp
[ValueObject<int>]
[ObjectFactory<string>(UseForSerialization = SerializationFrameworks.All)]
public partial class ProductId
{
   public static ValidationError? Validate(
      string? value, IFormatProvider? provider, out ProductId? item)
   {
      if (value is not null
          && value.StartsWith("PROD-", StringComparison.Ordinal)
          && Int32.TryParse(value.AsSpan(5), provider, out var id))
      {
         return Validate(id, provider, out item);
      }

      item = null;
      return new ValidationError("Expected format: PROD-{number}");
   }

   public string ToValue() => $"PROD-{_value}";
}
```

All three frameworks will serialize `ProductId` as `"PROD-42"` and deserialize it using the same `Validate` method.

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

## ASP.NET Core Integration

Covers Minimal API parameter binding, MVC model binding, and validation.

Required NuGet package: [![Thinktecture.Runtime.Extensions.AspNetCore](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.AspNetCore.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.AspNetCore)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.AspNetCore/)

While JSON serializability is important for deserialization of objects from request body, model binding requires additional setup. If a value of a simple value object is received as a query parameter, then there is no JSON conversion in play but *ASP.NET Core Model Binding*. Besides model binding, i.e., conversion from query string to a value object, there is model validation as well.

> ASP.NET Core Model Binding is for simple value objects only and for complex objects with `ObjectFactoryAttribute<string>` (see section [Custom Type Conversion](Value-Objects-Customization#custom-type-conversion)). A complex value object has more than 1 property/field, so, deserialization (without `ObjectFactory<string>`) from a `string` to 2+ members is a case for JSON (de)serialization.

> **Object Factory integration**: If you need model binding for a type whose key is not a `string`, or for complex Value Objects and unions, you can use `[ObjectFactory<string>(UseForModelBinding = true)]` to enable string-based model binding. Note that the attribute alone is not sufficient -- you still need to register `ThinktectureModelBinderProvider` (for MVC controllers). See the [Object Factories](Object-Factories#useformodelbinding) page for full details.

### Minimal Api

The parameter binding of Minimal APIs is still quite primitive in comparison to the model binding of MVC controllers. To make a type bindable it has to implement either `TryParse` or `BindAsync`. A simple Value Object implements `TryParse` (interface `IParsable<T>`) by default, so it can be used with Minimal APIs without any changes.

> **Request Delegate Generator:** With the Request Delegate Generator of ASP.NET Core (`EnableRequestDelegateGenerator`, `PublishAot` or `PublishTrimmed`), a value object needs the interface `IParsable<T>` in your declaration. See [Other source generators in the same project](Source-Generator-Configuration#other-source-generators-in-the-same-project).

At the moment, the parameter binding (with `TryParse` and `BindAsync`) doesn't allow to pass custom validation errors to be returned to the client. The only information we can pass is an indication whether the parameter could be bound or not.

This limit applies to values that are bound with `TryParse`, for example from the route, the query string or the headers. A value object in a JSON request body is created by the JSON converter, see [Minimal API: validation errors in a JSON request body](#minimal-api-validation-errors-in-a-json-request-body).

### Minimal API: validation errors in a JSON request body

A value object in a JSON request body is not bound with `TryParse`. `System.Text.Json` reads the body, and the JSON converter of the value object calls the factory method. The value object needs a JSON converter for this, see [JSON serialization](#json-serialization). The package `Thinktecture.Runtime.Extensions.AspNetCore` is not required. When the validation fails, the converter throws a `JsonException`. The `Message` of this exception is the text of the validation error, and its `Path` is the JSON path of the value. An unknown key of a Smart Enum in the body is reported in the same way.

The following endpoint uses the `ProductName` from [Validation](Value-Objects#validation), which rejects a name with fewer than 3 characters:

```csharp
app.MapPost("/products", (CreateProductRequest request) => Results.Ok(request));

public record CreateProductRequest(ProductName Name);
```

The request body `{"name":"A"}` gives the status code `400 Bad Request`. Without further configuration the response is one of the following:

- In every environment except `Development`, the response has no body.
- In the `Development` environment, the developer exception page answers. It shows the exception with its stack trace.

The reason is the option `RouteHandlerOptions.ThrowOnBadRequest`. Its default is `true` in the `Development` environment and `false` in every other environment. With `false`, ASP.NET Core writes the response itself. With `true`, ASP.NET Core throws a `BadHttpRequestException`, and the `JsonException` is its `InnerException`.

There are two ways to return the validation message to the client. Both give the same response:

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "$.name": [
      "Product name must be at least 3 characters"
    ]
  },
  "traceId": "..."
}
```

> **Note:** With both ways, the response contains the message of every `JsonException`. This includes the exceptions that `System.Text.Json` creates itself, for example for a value of the wrong type. Such a message can contain the full name of a .NET type. When clients must not see these details, use the exception handler and write a fixed text into the response.

#### ASP.NET Core 11 and later: problem details

Since ASP.NET Core 11, the framework writes this response itself when the problem details service is registered and `ThrowOnBadRequest` is `false`:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddProblemDetails();

// The default is "true" in the Development environment
builder.Services.Configure<RouteHandlerOptions>(options => options.ThrowOnBadRequest = false);
```

With this configuration, ASP.NET Core 9 and 10 answer with an empty body.

#### ASP.NET Core 9 and later: exception handler

Set `ThrowOnBadRequest` to `true` for every environment, and register an `IExceptionHandler` that writes the response:

```csharp
using System.Text.Json;
using Microsoft.AspNetCore.Diagnostics;

public class BadRequestExceptionHandler : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        if (exception is not BadHttpRequestException badRequestException)
        {
            return false;
        }

        if (badRequestException.InnerException is JsonException jsonException)
        {
            // Message of the validation error and JSON path of the value, for example "$.name"
            var errors = new Dictionary<string, string[]>
            {
                [jsonException.Path ?? ""] = [jsonException.Message]
            };

            await Results.ValidationProblem(errors).ExecuteAsync(httpContext);
        }
        else
        {
            // Every other binding failure keeps its status code
            await Results.Problem(statusCode: badRequestException.StatusCode).ExecuteAsync(httpContext);
        }

        return true;
    }
}
```

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<BadRequestExceptionHandler>();
builder.Services.Configure<RouteHandlerOptions>(options => options.ThrowOnBadRequest = true);

var app = builder.Build();

app.UseExceptionHandler();
```

`AddProblemDetails()` is required: without it, `UseExceptionHandler()` without arguments throws an `InvalidOperationException` when the application starts.

Without the `IExceptionHandler`, `UseExceptionHandler()` answers with the status code `500` on ASP.NET Core 9 and 10, and with `400` without the validation message on ASP.NET Core 11.

The handler handles every `BadHttpRequestException`, because with `ThrowOnBadRequest = true` other binding failures throw this exception as well, for example a route value that `TryParse` rejects, or an empty request body. Without the `else` branch, ASP.NET Core 9 and 10 answer such a request with the status code `500`.

The request body `{"name":null}` does not cause a validation error. The endpoint runs, and `Name` is `null`. See [JSON `null` and dictionary keys](#json-null-and-dictionary-keys).

### ASP.NET Core MVC (Controllers)

ASP.NET Core MVC provides more control during model binding. For example, if we expect from client a `ProductName` and receive the value `A`, which is rejected by the validation, then the ASP.NET Core `ModelState` will be invalid. In this case we can reject (or let [ApiControllerAttribute](https://docs.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-5.0#apicontroller-attribute) reject) the request.

By rejecting the request, the client gets the status code `BadRequest (400)` and the error:

```JSON
{
  "productName": [
    "Product name cannot be 1 character long."
  ]
}
```

To help out the *Model Binding* we have to register the `ThinktectureModelBinderProvider` with ASP.NET Core. By using the custom model binder, the NuGet package can be installed in any project where ASP.NET Core is configured.

> Place the "ThinktectureModelBinderProvider" before default providers, so they don't try to bind value objects.

```csharp
var builder = WebApplication.CreateBuilder();

builder.Services.AddControllers(options =>
    options.ModelBinderProviders.Insert(0, new ThinktectureModelBinderProvider()));
```

## OpenAPI/Swashbuckle Integration

Value Objects can be integrated with Swashbuckle to provide OpenAPI documentation for Web APIs.

**Required Package**
[![Thinktecture.Runtime.Extensions.Swashbuckle](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Swashbuckle.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Swashbuckle)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Swashbuckle/)

### Configuration

To enable OpenAPI support for Value Objects, register the Thinktecture OpenAPI filters with dependency injection:

```csharp
services.AddEndpointsApiExplorer()
        .AddSwaggerGen(options => options.SwaggerDoc("v1", new OpenApiInfo { Title = "My API", Version = "v1" }))
        .AddThinktectureOpenApiFilters();
```

You can customize the OpenAPI schema generation with options:

```csharp
services.AddThinktectureOpenApiFilters(options =>
{
    // Configure the required member evaluator
    options.RequiredMemberEvaluator = RequiredMemberEvaluator.All
});
```

### Available Options

**Required member evaluator**

The `RequiredMemberEvaluator` option determines what members are considered required in the OpenAPI schema. The available options are:

- `Default`: The member is considered required, if:
    - it is a struct value object with `AllowDefaultStructs` equals to `false` (which is the default)
    - it is a non-nullable reference type.
- `All`: All members are flagged as required.
- `None`: Members are not flagged as required.
- `FromDependencyInjection`: Resolves implementation of `IRequiredMemberEvaluator` from dependency injection

For fine-grained control over individual properties, you can also use the standard `[Required]` attribute:

```csharp
public class Order
{
    [Required]
    public ProductName Name { get; set; }

    public ProductName? OptionalName { get; set; }
}
```

### Schema Output

With the filters registered, Swashbuckle generates appropriate OpenAPI schemas for your Value Objects:

- **Simple value objects** are represented as their underlying type:

```json
{
  "ProductName": {
    "type": "string"
  },
  "Amount": {
    "type": "number",
    "format": "double"
  }
}
```

- **Complex value objects** are represented as objects with their properties:

```json
{
  "Boundary": {
    "type": "object",
    "properties": {
      "lower": { "type": "number", "format": "double" },
      "upper": { "type": "number", "format": "double" }
    }
  }
}
```

## Support for Entity Framework Core

Optional NuGet packages:  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore9](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore9.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore9)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore9/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore10](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore10.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore10)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore10/)  
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore11](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore11.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore11)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11/)

Use the package that matches the major version of Entity Framework Core. `Thinktecture.Runtime.Extensions.EntityFrameworkCore11` requires .NET 11, because Entity Framework Core 11 requires it.

Since version 10.7.0 each package accepts one major version of Entity Framework Core only. For example, `Thinktecture.Runtime.Extensions.EntityFrameworkCore10` accepts Entity Framework Core 10 and rejects version 11, including its preview and release candidate versions. When a project combines a package with a newer major version of Entity Framework Core, NuGet reports the error NU1107 (version conflict) for `Microsoft.EntityFrameworkCore` or `Microsoft.EntityFrameworkCore.Relational` during restore. The message proposes to reference the Entity Framework Core package directly. Do not follow this proposal. Replace the Thinktecture package with the package that matches. When the project already references the Entity Framework Core package directly, NuGet can report the warning NU1608 instead of the error, and the remedy is the same. See [Entity Framework Core packages accept one major version](Migration-from-v9-to-v10#entity-framework-core-packages-accept-one-major-version-1070-breaking-change) for the messages of this mismatch.

The reason for this limit: each package is compiled against one major version, and Entity Framework Core can change its convention interfaces in a new major version. Without this limit, an older package fails with Entity Framework Core 11 at run time: `UseThinktectureValueConverters()` throws a `TypeLoadException` for `IPropertyElementTypeChangedConvention` when Entity Framework Core builds the model.

Starting with Entity Framework Core 2.1 we've got the feature [Value Conversion](https://docs.microsoft.com/en-us/ef/core/modeling/value-conversions). By providing a *value converter*, EF Core can convert a simple value object (like `ProductName`) to and from a primitive type (like `string`) when persisting the data and when reading the value from database.

> **Design principle -- database as source of truth**: By default, the generated value converters use the constructor (not the factory method) when loading data from the database. This is intentional: data in the database is considered validated, so re-running factory validation on every load would add an unnecessary performance penalty. If you need to re-validate on load (e.g., after changing validation rules), you can set `UseConstructorForRead = false` in the `Configuration` object (see Options 2 to 7 below).

> **Object Factory integration**: For complex Value Objects or unions that need single-column persistence, you can use `[ObjectFactory<T>(UseWithEntityFramework = true)]` to enable EF Core value conversion via a single value. Note that the attribute alone is not sufficient -- you still need to register the value converters using one of the options below (`UseThinktectureValueConverters()`, `AddThinktectureValueConverters()`, etc.). See the [Object Factories](Object-Factories#usewithentityframework) page for full details.

### Performance: Object Factory Types and EF Core

When EF Core loads a type that uses `[ObjectFactory<T>]`, it calls the `Validate` method by default -- unlike simple value objects, which use the constructor directly. This means validation runs on every database read, even though the database is the source of truth. To bypass validation and match the behavior of simple value objects, set `HasCorrespondingConstructor = true` and provide a matching constructor:

```csharp
[ComplexValueObject]
[ObjectFactory<string>(UseForSerialization = SerializationFrameworks.All, HasCorrespondingConstructor = true)]
public partial class FileUrn
{
    // Constructor used by EF Core -- bypasses Validate on read
    private FileUrn(string value)
    {
        var parts = value.Split(':', 2);
        FileStore = parts[0];
        Urn = parts[1];
    }
    // ...
}
```

This only affects EF Core reads. JSON deserialization, model binding, and all other serialization frameworks still use `Validate`. See [Object Factories -- HasCorrespondingConstructor](Object-Factories#hascorrespondingconstructor) for full details.

### Option 1: Manual registration of the ValueConverter

*Per-property* -- manual `HasConversion` call for each property.

The registration of a value converter can be done manually by using one of the method overloads of `HasConversion` in `OnModelCreating`.

> This approach is not recommended because `Create` performs validation logic on every read, adding unnecessary overhead. Data loaded from the database is the source of truth and doesn't need re-validation. Use one of Options 2 to 7 to register a value converter that uses the constructor directly (by default).

```csharp
// Entity
public class Product
{
   // other properties...

   public ProductName Name { get; private set; }
}

public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
        builder.Property(p => p.Name)
               .HasConversion(name => (string)name,
                              s => ProductName.Create(s));
      });
   }
}
```

Entity Framework Core value conversion is for simple value objects only. Treating a complex value object as an [owned entity](https://docs.microsoft.com/en-us/ef/core/modeling/owned-entities) or [complex type](https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-8.0/whatsnew#value-objects-using-complex-types) is more suitable than storing multiple members in a single column.

```csharp
// Entity
public class Product
{
   // other properties...

   public Boundary Boundary { get; private set; }
}

public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
          builder.ComplexProperty(p => p.Boundary,
                                  boundaryBuilder =>
                                  {
                                     boundaryBuilder.Property(b => b.Lower).HasColumnName("Lower").HasPrecision(18, 2);
                                     boundaryBuilder.Property(b => b.Upper).HasColumnName("Upper").HasPrecision(18, 2);
                                  });
      });
   }
}
```

> The following options use generated value converters that bypass factory validation by default. **Option 4** (`DbContextOptionsBuilder`) is recommended for most projects because it applies globally and supports automatic max-length configuration.

### Option 2: Registration of the ValueConverter via extension method for `ModelBuilder`

*Per-DbContext* -- applies to all entities in a single `DbContext`.

Alternatively, you can install the appropriate NuGet package for [EF Core 9](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore9/), [EF Core 10](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore10/) or [EF Core 11](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11/) and use the extension method `AddThinktectureValueConverters` to register the value converters for you.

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

*Per-entity* -- applies to all value object properties within a specific entity.

You can also configure value converters at the entity level using the `AddThinktectureValueConverters` extension method on `EntityTypeBuilder`. This approach allows you to apply value converters only to specific entities.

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

You can customize the conversion behavior using a `Configuration` object:

```csharp
builder.AddThinktectureValueConverters(new Configuration
{
    UseConstructorForRead = true  // Use constructor instead of factory method when reading (default: true)
});
```

This method is also available for owned entities through the `OwnedNavigationBuilder`:

```csharp
modelBuilder.Entity<Order>(builder =>
{
    builder.OwnsOne(o => o.ShippingAddress, addressBuilder =>
    {
        // Apply value converters to all Smart Enums and Value Objects in this owned entity
        addressBuilder.AddThinktectureValueConverters();
    });
});
```

Method overload for `ComplexPropertyBuilder`:

```csharp
modelBuilder.Entity<Product>(builder =>
{
    builder.ComplexProperty(p => p.Boundary, boundaryBuilder =>
    {
        boundaryBuilder.Property(b => b.Lower).HasColumnName("Lower").HasPrecision(18, 2);
        boundaryBuilder.Property(b => b.Upper).HasColumnName("Upper").HasPrecision(18, 2);

        // Apply value converters to any Smart Enums or Value Objects within this complex type
        boundaryBuilder.AddThinktectureValueConverters();
    });
});
```

### Option 4: Registration of the ValueConverter via extension method for `DbContextOptionsBuilder`

*Global* -- applies to all `DbContext` instances using these options. **Recommended.**

The recommended approach is to use the extension method `UseThinktectureValueConverters` for the `DbContextOptionsBuilder` with the new `Configuration` API.

**Default configuration** (recommended - enables automatic max length calculation for string-based smart enums):

```csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           .UseSqlServer(connectionString)
                                           .UseThinktectureValueConverters())
```

This uses `Configuration.Default`, which automatically:

- Calculates max length for string-based smart enums from their items
- Rounds up to the next multiple of 10
- Does not overwrite existing max length configurations
- Does NOT set max length for keyed value objects by default

**Custom configuration with the new Configuration API**:

```csharp
services
   .AddDbContext<DemoDbContext>(builder => builder
                                           .UseSqlServer(connectionString)
                                           .UseThinktectureValueConverters(new Configuration
                                           {
                                              SmartEnums = new SmartEnumConfiguration
                                              {
                                                 MaxLengthStrategy = DefaultSmartEnumMaxLengthStrategy.Instance
                                              },
                                              KeyedValueObjects = new KeyedValueObjectConfiguration
                                              {
                                                 // Set a custom max length strategy for value objects
                                                 MaxLengthStrategy = new CustomKeyedValueObjectMaxLengthStrategy((type, keyType) =>
                                                 {
                                                    if (type == typeof(ProductName))
                                                       return 200;
                                                    if (type == typeof(EmailAddress))
                                                       return 320; // Max email length per RFC 5321

                                                    return MaxLengthChange.None;
                                                 })
                                              }
                                           }))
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

### Option 5: Registration of the ValueConverter via extension method for `PropertyBuilder`

*Per-property* -- applies to one property of an entity.

Use the extension method `HasThinktectureValueConverter` on `PropertyBuilder<T>` to register the value converter for a single property.

```csharp
// Entity
public class Product
{
   // other properties...

   public ProductName Name { get; private set; }
}

public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.Property(p => p.Name)
                .HasThinktectureValueConverter();
      });
   }
}
```

The method has an overload with a `Configuration` parameter, like the methods of Options 2 to 4. The same applies to Options 6 and 7.

```csharp
builder.Property(p => p.Name)
       .HasThinktectureValueConverter(new Configuration
       {
          UseConstructorForRead = false  // Use the factory method instead of the constructor when reading (default: true)
       });
```

### Option 6: Registration of the ValueConverter via extension method for `ComplexTypePropertyBuilder`

*Per-property* -- applies to one property of a complex type.

Use the extension method `HasThinktectureValueConverter` on `ComplexTypePropertyBuilder<T>` for a value object that is a property of a complex type.

```csharp
// Complex type
public class ProductDetails
{
   public Amount Price { get; private set; }
}

// Entity
public class Product
{
   // other properties...

   public ProductDetails Details { get; private set; }
}

public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.ComplexProperty(p => p.Details, detailsBuilder =>
         {
            detailsBuilder.Property(d => d.Price)
                          .HasThinktectureValueConverter();
         });
      });
   }
}
```

### Option 7: Registration of the ValueConverter via extension method for `PrimitiveCollectionBuilder`

*Per-property* -- applies to the elements of one primitive collection.

Use the extension method `HasThinktectureValueConverter` on `PrimitiveCollectionBuilder<T>` for a collection of value objects that Entity Framework Core stores in one column. With the SQLite provider, for example, the column contains a JSON array of the keys, like `["Whole milk","Fresh milk"]`.

```csharp
// Entity
public class Product
{
   // other properties...

   public List<ProductName> AlternativeNames { get; private set; }
}

public class ProductsDbContext : DbContext
{
   protected override void OnModelCreating(ModelBuilder modelBuilder)
   {
      base.OnModelCreating(modelBuilder);

      modelBuilder.Entity<Product>(builder =>
      {
         builder.PrimitiveCollection(p => p.AlternativeNames)
                .HasThinktectureValueConverter();
      });
   }
}
```

## ASP.NET Core Minimal API: MaybeBound pattern

Use `MaybeBound<T>` when you need Minimal API endpoints to return specific validation error messages instead of generic 400 responses.

Minimal API parameter binding has limited support for returning detailed validation errors from `TryParse`. If binding fails, it typically results in a generic `400 Bad Request`. The `MaybeBound` wrapper pattern provides a way to capture validation errors and return them to the client.

> **This is application-side code you own, not generated by the library.** `MaybeBound<T>` is a small helper you add to your own project; the source generator never emits it. The full, compiling reference implementation lives in the repository at [`samples/AspNetCore.Samples/Validation/MaybeBound.cs`](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/blob/master/samples/AspNetCore.Samples/Validation/MaybeBound.cs) -- copy and adapt it.

```csharp
public interface IMaybeBound
{
   public string? Error { get; }
}

public class MaybeBound<T, TKey, TValidationError> : IMaybeBound
   where T : IObjectFactory<T, TKey, TValidationError>
   where TKey : IParsable<TKey>
   where TValidationError : class, IValidationError<TValidationError>
{
   private readonly T? _value;
   public T? Value => Error is null ? _value : throw new ValidationException(Error);

   public string? Error { get; }

   private MaybeBound(T? value, string? error)
   {
      _value = value;
      Error = error;
   }

   public static bool TryParse(
      string s,
      IFormatProvider? formatProvider,
      out MaybeBound<T, TKey, TValidationError> value)
   {
      if (!TKey.TryParse(s, formatProvider, out var key))
      {
         value = new MaybeBound<T, TKey, TValidationError>(
            default,
            $"The value '{s}' cannot be converted to '{typeof(TKey).FullName}'.");
      }
      else
      {
         var validationError = T.Validate(key, formatProvider, out var obj);

         value = validationError is null
                ? new(obj, null)
                : new(default, validationError.ToString() ?? "Invalid format");
      }

      return true;
   }
}
```

The endpoint uses `MaybeBound` instead of the value object directly, with an endpoint filter to check the result:

```csharp
app.MapGet(
        "/api/users/{email}",
        (MaybeBound<EmailAddress, string, ValidationError> email) => email.Value)
.AddEndpointFilter(async (context, next) =>
{
    var maybeBound = context.GetArgument<IMaybeBound>(0);

    return maybeBound.Error is not null
        ? Results.BadRequest(maybeBound.Error)
        : await next(context);
});
```

With .NET 10 model validation, the `MaybeBound` class can implement `IValidatableObject` to become self-validating, eliminating the need for the endpoint filter:

```csharp
public class MaybeBound<T, TKey, TValidationError> : IMaybeBound,
    IValidatableObject // for .NET 10
{
    // ... existing members ...

   public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
   {
      return Error is null
        ? []
        : [new ValidationResult(Error, [validationContext.MemberName ?? nameof(Value)])];
   }
}
```

## Logging with Serilog

Simple Value Objects are logged as their underlying key when the Serilog destructuring integration is registered. For example, `Amount.Create(99.95m)` logs as `99.95` rather than a full object graph.

Install the package and register once at startup:

```csharp
using Thinktecture;

Log.Logger = new LoggerConfiguration()
    .Destructure.UsingThinktectureRuntimeExtensions()
    .WriteTo.Console()
    .CreateLogger();
```

> **Note:** Complex Value Objects are not handled by the Thinktecture destructurer -- Serilog's default object destructuring applies to them.

For full details -- string rendering options, the `TypesToRenderAsString` flag, caveats, and behavior for other type families -- see [Logging with Serilog](Serilog.md).
