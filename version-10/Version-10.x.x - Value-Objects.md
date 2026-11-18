This library provides an easy way for implementation of simple and complex **Value Objects**. The library comes with some Roslyn Analyzers and Code Fixes to guide the software developers through the implementation. Furthermore, additional NuGet packages add support for `System.Text.Json`, `Newtonsoft.Json`, `MessagePack`, `Entity Framework Core` and `ASP.NET Core Model Binding`.

* [Articles](#articles)
* [Why Value Objects?](#why-value-objects)
    * [When to Reach for a Value Object](#when-to-reach-for-a-value-object)
* [Getting Started](#getting-started)
    * [Installation](#installation)
    * [Basic Concepts](#basic-concepts)
    * [Choosing Your Approach](#choosing-your-approach)
    * [What You Implement](#what-you-implement)
        * [Validation](#validation)
        * [Constructor Validation](#constructor-validation)
* [What Is Implemented for You](#what-is-implemented-for-you)
    * [Creation and Validation](#creation-and-validation)
    * [Type Conversion and Equality](#type-conversion-and-equality)
    * [String Formatting and Parsing](#string-formatting-and-parsing)
    * [Default Values for Structs](#default-values-for-structs)
    * [TypeConverter](#typeconverter)
    * [Complex Value Objects](#complex-value-objects)
* [Struct Value Objects](#struct-value-objects)
    * [Choosing Between Class and Struct](#choosing-between-class-and-struct)
* [Composing Value Objects](#composing-value-objects)
* [Generic Key Types](#generic-key-types)
* [Further Topics](#further-topics)
* [Real-World Use Cases and Ideas](#real-world-use-cases-and-ideas)
    * [ISBN](#isbn-international-standard-book-number)
    * [Open-ended End Date](#open-ended-end-date)
    * [Recurring Dates (Day-Month)](#recurring-dates-day-month)
    * [Period](#period)
    * [(Always-positive) Amount](#always-positive-amount)
    * [Monetary Amount with Specific Rounding](#monetary-amount-with-specific-rounding)
    * [FileUrn - Composite Identifier with String Serialization](#fileurn---composite-identifier-with-string-serialization)
    * [Jurisdiction](#jurisdiction)
    * [TimePeriod with Behavior Methods](#timeperiod-with-behavior-methods)
    * [CurrencyAmount with Arithmetic Operators](#currencyamount-with-arithmetic-operators)

> **This guide covers the basics.** For advanced topics, see the companion pages:
> * [Customization](Version-10.x.x---Value-Objects-Customization)
> * [Framework Integration](Version-10.x.x---Value-Objects-Framework-Integration)
> * [Object Factories](Version-10.x.x---Object-Factories)
> * [Source Generator Configuration](Version-10.x.x---Source-Generator-Configuration)

## Articles

* [Value Objects: Solving Primitive Obsession in .NET](https://www.thinktecture.com/en/net/value-objects-solving-primitive-obsession-in-net/)
* [Handling Complexity: Introducing Complex Value Objects in .NET](https://www.thinktecture.com/en/net/handling-complexity-introducing-complex-value-objects-in-dotnet/)
* [Value Objects in .NET: Integration with Frameworks and Libraries](https://www.thinktecture.com/en/net/value-objects-in-net-integration-with-frameworks-and-libraries/)
* [Value Objects in .NET: Enhancing Business Semantics](https://www.thinktecture.com/en/net/value-objects-in-dotnet-enhancing-business-semantics/)
* [Advanced Value Object Patterns in .NET](https://www.thinktecture.com/en/net/advanced-value-object-patterns-in-net/)

## Why Value Objects?

Traditional approaches using primitive types (`string`, `int`, `decimal`) for domain values have several limitations:

- They allow mixing up different concepts that share the same primitive type (e.g., swapping `customerId` and `orderId` when both are `int`)
- They don't enforce validation rules, allowing invalid values to flow through the system
- They carry no domain meaning -- a `string` could be an email, a product name, or anything else
- They make it easy to skip normalization (trimming, casing, rounding) leading to inconsistent data
- They can be freely modified, making it hard to ensure thread safety and consistency

Value objects solve these problems by providing:

- ✨ Type safety that prevents mixing up different domain concepts
- 🛡️ Built-in validation through factory methods (`Create`, `TryCreate`, `Validate`)
- 🧩 Immutability that ensures thread safety and consistency
- 🔄 Automatic equality, comparison, and parsing based on the underlying type
- 🔌 Seamless integration with JSON serializers, MessagePack, Entity Framework Core and ASP.NET

### When to Reach for a Value Object

If any of these signals appear in your codebase, a value object is likely the right tool:

- **Duplicated validation logic** -- the same checks for a value appear in multiple places across your codebase
- **Confusable method parameters** -- multiple parameters of the same primitive type in a method signature (e.g., `Process(int customerId, int orderId)`)
- **Magic strings or numbers** -- string or numeric literals representing domain concepts (currency codes, country codes, status identifiers)
- **Groups of primitives passed together** -- two or more values that always travel as a unit (lower/upper bounds, latitude/longitude) are candidates for a [complex value object](#complex-value-objects)
- **Behavior tied to a primitive** -- methods or computed properties that operate on a raw value (e.g., temperature conversion, date arithmetic) belong on a value object wrapping that value

## Getting Started

### Installation

#### Prerequisites

* **.NET SDK**: Version 8.0.416 or higher (for building projects)
* **C# Version**: C# 11 or higher (for generated code)

#### Core Package

Install core NuGet package:

[![Thinktecture.Runtime.Extensions](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.svg?maxAge=60&label=Thinktecture.Runtime.Extensions)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions/)

#### Optional Packages

Depending on your needs, you may want to install additional packages:

| Package                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Purpose                                           |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| [![Thinktecture.Runtime.Extensions.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json/)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | JSON serialization support using System.Text.Json |
| [![Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Newtonsoft.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Newtonsoft.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json/)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | JSON serialization support using Newtonsoft.Json  |
| [![Thinktecture.Runtime.Extensions.MessagePack](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.MessagePack.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.MessagePack)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.MessagePack/)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | MessagePack serialization support                 |
| [![Thinktecture.Runtime.Extensions.AspNetCore](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.AspNetCore.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.AspNetCore)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.AspNetCore/)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | ASP.NET Core model binding support                |
| [![Thinktecture.Runtime.Extensions.EntityFrameworkCore8](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore8.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore8)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore8/)  <br/>[![Thinktecture.Runtime.Extensions.EntityFrameworkCore9](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore9.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore9)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore9/)  <br/>[![Thinktecture.Runtime.Extensions.EntityFrameworkCore10](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore10.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore10)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore10/)  <br/>[![Thinktecture.Runtime.Extensions.EntityFrameworkCore11](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore11.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore11)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore11/) | Entity Framework Core support (versions 8-11)     |

### Basic Concepts

Key concepts:

1. **Simple (Keyed) Value Objects**: Wrap a single underlying value (the "key member") -- like a type-safe wrapper around `int`, `string`, `decimal`, etc.
2. **Complex Value Objects**: Multiple properties representing a single concept (e.g., a Boundary with Lower and Upper)
3. **Validation**: Built-in factory methods (`Create`, `TryCreate`, `Validate`) enforce invariants at creation time
4. **Immutability**: Once created, cannot be modified -- ensures consistency and thread safety
5. **Framework Integration**: Built-in JSON, EF Core, ASP.NET Core support via additional packages

### Choosing Your Approach

| Approach               | Best For                        | Example                       |
|------------------------|---------------------------------|-------------------------------|
| `ValueObject<int>`     | Numeric identifiers, quantities | `CustomerId`, `OrderId`       |
| `ValueObject<string>`  | Text-based domain values        | `EmailAddress`, `ProductName` |
| `ValueObject<decimal>` | Financial/measurement values    | `Temperature`, `Amount`       |
| `ComplexValueObject`   | Multi-property concepts         | `Boundary`, `Money`           |

**Default recommendation:** Use `ValueObject<T>` when wrapping a single value. Use `ComplexValueObject` when two or more values belong together as a unit.

### What You Implement

> **Requirements**
> - Install NuGet package: `Thinktecture.Runtime.Extensions`
> - Your class or struct must be declared as `partial`
> - Apply `[ValueObject<TKey>]` (simple) or `[ComplexValueObject]` (complex) attribute
>
> **Note:** The source generator automatically adds `sealed` to classes and `readonly` to structs. You do not need to specify these keywords yourself, but you can if you prefer to be explicit.

#### Quick Start: Product Name

```csharp
[ValueObject<string>]                        // 1. Apply the ValueObject attribute with key type
public partial class ProductName             // 2. Class must be partial
{
}
```

What you get for free:

- Factory methods (`Create`, `TryCreate`, `Validate`)
- Equality operators (`==`, `!=`) and `Equals`/`GetHashCode`
- `ToString()` returns the underlying value
- Implicit conversion to key type, explicit conversion from key type
- `TypeConverter` support

> Additional interfaces (`IParsable<T>`, `IComparable<T>`, `IFormattable`, `ISpanParsable<T>`) are generated when the key type supports them. Framework integration (JSON, EF Core, ASP.NET Core, MessagePack, OpenAPI) requires [additional packages](Version-10.x.x---Value-Objects-Framework-Integration). See [What is implemented for you](#what-is-implemented-for-you) below for full details.

The Quick Start above shows a string-based value object. Here is a complex value object example:

```csharp
// Multiple properties representing a single concept
[ComplexValueObject]
public partial class Boundary
{
    public decimal Lower { get; }
    public decimal Upper { get; }
}
```

What you get for free:

- Factory methods (`Create`, `TryCreate`, `Validate`)
- Equality operators (`==`, `!=`) and `Equals`/`GetHashCode`
- `ToString()` formats equality members (e.g., `"{ Lower = 1, Upper = 2 }"`)

#### Validation

Value objects can enforce invariants and normalize data through an optional `ValidateFactoryArguments` method. This is a `partial` method generated by the source generator — you just provide the body. Parameters are passed by `ref` so you can normalize values (trim strings, round numbers). Instead of throwing exceptions, set the `validationError` parameter.

> **Why `ref ValidationError?` instead of a return type?** A `partial` method that has no return value can be eliminated entirely by the C# compiler when no body is provided. This gives types without validation logic zero overhead.

A **string-based** value object can validate input and normalize it (e.g., trimming whitespace):

```csharp
[ValueObject<string>]
public partial class ProductName
{
    static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref string value)
    {
        if (string.IsNullOrWhiteSpace(value))
        {
            validationError = new ValidationError("Product name cannot be empty");
            return;
        }

        value = value.Trim();

        if (value.Length < 3)
        {
            validationError = new ValidationError("Product name must be at least 3 characters");
            return;
        }
    }
}
```

A **numeric** value object can enforce range constraints:

```csharp
[ValueObject<decimal>]
public partial struct Amount
{
    static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref decimal value)
    {
        if (value < 0)
        {
            validationError = new ValidationError("Amount cannot be negative");
            return;
        }
    }
}
```

A **complex** value object can perform cross-field validation and normalize multiple properties at once:

```csharp
[ComplexValueObject]
public partial class Boundary
{
    public decimal Lower { get; }
    public decimal Upper { get; }

    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError,
        ref decimal lower,
        ref decimal upper)
    {
        if (lower > upper)
        {
            validationError = new ValidationError(
                $"Lower boundary '{lower}' must be less than or equal to upper boundary '{upper}'");
            return;
        }

        lower = Math.Round(lower, 2);
        upper = Math.Round(upper, 2);
    }
}
```

#### Additional Parameters on `ValidateFactoryArguments`

You can declare **additional trailing parameters** on `ValidateFactoryArguments` to flow extra context into the hook. The source generator reproduces these parameters on the declaration it emits, synthesizing a default value so the generated `Create`/`TryCreate`/`Validate` methods (which do not pass the extra arguments) continue to compile and fall back to that default. You then write your own factory methods that pass the extra arguments through.

> **Declare the additional parameters _without_ a default value.** The generator supplies the default on its own declaration; a default on your implementation has no effect (the compiler reports `CS1066`). Declaring an additional parameter as `ref`/`out` or with a default value is reported as `TTRESG076`. Provide fallback behavior in the method body via `?? ...` instead.

The generator synthesizes the default as `null` for reference types (which are always reproduced as nullable) and `default` for value types — so for an omitted argument the hook receives `null`/`default` and can decide on its own.

**Generated building blocks.** When you declare additional parameters, the generator emits two `private static` helpers that thread the real extra arguments through the hook and run the complete creation plumbing for you:

- **`CreateCore(<value/members>, <extra params>)`** — the throwing building block. It mirrors `Create`: it calls the hook with your extra arguments, constructs the value object on success, and throws a `ValidationException` on failure. The name follows the [`CreateFactoryMethodName`](Version-10.x.x---Value-Objects-Customization) setting (default `Create`, so the helper is `CreateCore`).
- **`ValidateCore(<value/members>, <extra params>, out T? obj)`** — the non-throwing building block. It returns a `ValidationError?` (null on success) and hands back the constructed instance via the `out` parameter (null on failure). The `ValidateCore` name is fixed and not configurable. The try-pattern is simply `ValidateCore(...) is null`.

These helpers are generated **only when** you declare additional parameters and `SkipFactoryMethods` is not set. The public `Validate` method now delegates to `ValidateCore` (passing the synthesized default for each extra), and the public `Create`/`TryCreate`/`Validate` signatures stay unchanged — so serialization, model binding, and EF Core integration are unaffected.

Because the helpers do the full plumbing, your hand-written factories collapse to one-liners that delegate to `CreateCore` — no need to reproduce the generator's internals:

```csharp
[ValueObject<decimal>]
public partial struct Money
{
    // 'roundingStrategy' is declared WITHOUT a default value.
    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError,
        ref decimal value,
        MoneyRoundingStrategy? roundingStrategy)
    {
        if (value < 0)
        {
            validationError = new ValidationError("Amount cannot be negative");
            return;
        }

        // Rounding happens exactly once - here in the hook - regardless of which factory method is used.
        value = (roundingStrategy ?? MoneyRoundingStrategy.Default).Round(value);
    }

    // Hand-written factories delegating to the generated 'CreateCore' building block.
    public static Money? Create(decimal? amount, MoneyRoundingStrategy roundingStrategy)
        => amount is null ? null : CreateCore(amount.Value, roundingStrategy);

    public static Money Create(decimal amount, MoneyRoundingStrategy roundingStrategy)
        => CreateCore(amount, roundingStrategy);
}
```

Calling the generated `Money.Create(amount)` omits `roundingStrategy`, so the synthesized `null` default applies and the hook falls back to `MoneyRoundingStrategy.Default`. Calling the hand-written `Money.Create(amount, strategy)` threads the chosen strategy into the hook via `CreateCore`.

> **Always delegate to `CreateCore`/`ValidateCore` instead of reimplementing the plumbing by hand.** This is not just convenience — it is the only correct approach when the hook uses the [non-`void` return type](Version-10.x.x---Value-Objects-Customization) variant of `ValidateFactoryArguments`. The generated helpers capture the hook's return value and forward it to `FactoryPostInit`; a hand-written factory that calls the hook directly would silently drop that return value.

This composes with the [non-`void` return type](Version-10.x.x---Value-Objects-Customization) variant of `ValidateFactoryArguments`.

#### Constructor Validation

In addition to `ValidateFactoryArguments`, there is a `ValidateConstructorArguments` method that is called by the constructor.

> Prefer `ValidateFactoryArguments` over `ValidateConstructorArguments`. Constructors can only throw exceptions, which leads to poor integration with frameworks like JSON serialization, ASP.NET Core model binding, and Entity Framework Core.

```csharp
// Simple value object constructor validation
[ValueObject<string>]
public partial class ProductName
{
    static partial void ValidateConstructorArguments(ref string value)
    {
        // Constructor validation can only throw exceptions
        if (string.IsNullOrWhiteSpace(value))
            throw new ArgumentException("Product name cannot be empty");

        value = value.Trim();
    }
}

// Complex value object constructor validation
[ComplexValueObject]
public partial class Boundary
{
    public decimal Lower { get; }
    public decimal Upper { get; }

    static partial void ValidateConstructorArguments(
        ref decimal lower,
        ref decimal upper)
    {
        // Constructor validation is less flexible than factory validation
        if (lower > upper)
            throw new ArgumentException($"Lower boundary '{lower}' must be less than or equal to upper boundary '{upper}'");
    }
}
```

## What Is Implemented for You

### Creation and Validation

```csharp
// Using Create (throws ValidationException if invalid)
var name = ProductName.Create("Widget");       // Success
var amount = Amount.Create(100.50m);           // Success

// Using TryCreate (returns false if invalid)
if (ProductName.TryCreate("ab", out var shortName))
{
    // Won't reach here - validation fails (too short)
}

// Using TryCreate with validation error details
if (!ProductName.TryCreate("ab", out var name, out var error))
{
    Console.WriteLine(error.ToString());  // "Product name must be at least 3 characters"
}

// Using Validate (returns ValidationError if invalid)
ValidationError? error = Amount.Validate(-50m, null, out Amount? invalidAmount);

if (error is not null)
{
    Console.WriteLine(error.ToString());  // "Amount cannot be negative"
}
```

### Type Conversion and Equality

```csharp
// Implicit conversion to key type
decimal amountValue = Amount.Create(25.0m);   // Returns 25.0m

// Explicit conversion from key type (calls Amount.Create(25.0m) internally)
var amount = (Amount)25.0m;

var amount10 = Amount.Create(10m);
var amount20 = Amount.Create(20m);
var anotherAmount20 = Amount.Create(20m);
var amount25 = Amount.Create(25m);

// Equality comparison
bool equal = amount20 == anotherAmount20;     // true
bool notEqual = amount20 != amount25;         // true

// Comparison (if supported by underlying type)
bool isHigher = amount20 > amount10;          // true
int comparison = amount10.CompareTo(amount20);

// GetHashCode - delegates to the key using the configured equality comparer
// (default: OrdinalIgnoreCase for strings, default comparer for other types)
int hashCode = ProductName.Create("Widget").GetHashCode();

// ToString - delegates to the key's ToString()
string key = ProductName.Create("Widget").ToString();  // Returns "Widget"
```

### String Formatting and Parsing

```csharp
// IFormattable implementation (if underlying type supports it)
var formatted = Amount.Create(75.5m).ToString("0.0", CultureInfo.InvariantCulture); // "75.5"

// IParsable<T> (useful for Minimal APIs and ASP.NET Core binding)
bool parsed = Amount.TryParse("25.5", null, out Amount? parsedAmount);

// Parse implementation (throws if invalid)
var amount = Amount.Parse("25.5", null);
```

### Default Values for Structs

Struct-based value objects can opt into allowing `default(T)` by setting `AllowDefaultStructs = true` on the attribute. This generates a static `Empty` property representing the default value. For full configuration options including renaming the property, see [Default Struct Handling](Version-10.x.x---Value-Objects-Customization#default-struct-handling).

```csharp
// Static Empty property (can be renamed) is generated if AllowDefaultStructs is set to true
var zero = Amount.Empty;              // 0m
var defaultAmount = default(Amount);  // Same as Amount.Empty
```

### TypeConverter

The source generator implements a `TypeConverter` for integration with various frameworks:

```csharp
// TypeConverter support (used by frameworks like ASP.NET Core)
TypeConverter converter = TypeDescriptor.GetConverter(typeof(Amount));

// Convert to string
var value = (string?)converter.ConvertTo(Amount.Create(25.0m), typeof(string));  // "25.0"

// Convert from string
var amount = (Amount?)converter.ConvertFrom("25.0");  // Amount(25.0)
```

The source generator can also generate **arithmetic operators** (`+`, `-`, `*`, `/`) when the underlying type supports them. See the [Amount example](#always-positive-amount) below and [Arithmetic Operators](Version-10.x.x---Value-Objects-Customization#arithmetic-operators) for configuration details.

### Complex Value Objects

A complex value object is an immutable `class` or a `readonly struct` with a `ComplexValueObjectAttribute`. Complex value objects usually have multiple readonly fields/properties that together represent a single concept.

> Although a complex value object can have 1 field/property (or no members at all), it won't get the same treatment as a simple value object.

> String members use `DefaultStringComparison` (default `OrdinalIgnoreCase`) for equality. Override per-member with `[MemberEqualityComparer<ComparerAccessors.StringOrdinal, string>]`. See [Customization](Version-10.x.x---Value-Objects-Customization) for details.

```csharp
// Creation and Validation
var boundary = Boundary.Create(lower: 1.234m, upper: 2.567m);  // Rounds to (1.23, 2.57)

// Using TryCreate (returns false if invalid)
if (Boundary.TryCreate(lower: 5, upper: 3, out var invalidBoundary))
{
    // Won't reach here - validation fails
}

// Using TryCreate with validation error details
if (!Boundary.TryCreate(lower: 5, upper: 3, out var boundary, out var error))
{
    Console.WriteLine(error.ToString());
}

// Using Validate (returns ValidationError if invalid)
var error = Boundary.Validate(lower: 5, upper: 3, out var boundaryWithError);

if (error is not null)
{
    Console.WriteLine(error.ToString());  // "Lower boundary '5' must be less than or equal to upper boundary '3'"
}

// Equality comparison (compares all properties)
var boundary1 = Boundary.Create(lower: 1, upper: 2);
var boundary2 = Boundary.Create(lower: 1, upper: 2);

bool areEqual = boundary1 == boundary2;         // true
bool areNotEqual = boundary1 != boundary2;      // false

// GetHashCode - combines hash codes of all equality members
// (uses configured equality comparers, e.g. StringComparer for string members)
bool sameHash = boundary1.GetHashCode() == boundary2.GetHashCode();  // true

// ToString - formats all equality members
Console.WriteLine(boundary1);  // "{ Lower = 1, Upper = 2 }"
```

## Struct Value Objects

### Choosing Between Class and Struct

- **Classes** (reference semantics): The default is `null`, which makes them a natural fit when "no value" is a valid state. Passed by reference, so no copying overhead for large objects.
- **Structs** (value semantics): Cannot be `null`. Suitable when the value object is small and frequently allocated. By default, the analyzer prevents accidental use of `default(T)` (see [Default Struct Handling](Version-10.x.x---Value-Objects-Customization#default-struct-handling)), so a meaningful default is **not** required.

By default, `AllowDefaultStructs` is `false` for both simple and complex value objects. The analyzer will emit a compiler error if `default(T)` or the parameterless constructor is used, ensuring that every instance is explicitly created through the factory methods. Set `AllowDefaultStructs = true` on the attribute to opt into allowing `default(T)` — this generates a static `Empty` property representing the default value. For additional options like renaming the default instance property, see [Default Struct Handling](Version-10.x.x---Value-Objects-Customization#default-struct-handling).

```csharp
[ComplexValueObject(AllowDefaultStructs = true)]
public partial struct Boundary
{
    public decimal Lower { get; }
    public decimal Upper { get; }

    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError,
        ref decimal lower,
        ref decimal upper)
    {
        if (lower > upper)
        {
            validationError = new ValidationError(
              $"Lower boundary '{lower}' must be less than or equal to upper boundary '{upper}'");
        }
    }
}

// Usage:
var boundary = Boundary.Create(1m, 2.5m);
var defaultBoundary = default(Boundary); // Represents (0, 0)
```

## Composing Value Objects

Complex value objects can be composed from other value objects, enabling cross-component validation. This pattern is useful for modeling domain concepts like addresses where individual components have their own validation rules but also need to be validated as a whole.

```csharp
[ValueObject<string>]
public partial class Street { /* validation */ }

[ValueObject<string>]
public partial class City { /* validation */ }

[ValueObject<string>]
public partial class PostalCode
{
    public int Length => _value.Length;
}

[SmartEnum<string>]
public partial class CountryCode
{
    public static readonly CountryCode DE = new("DE", 5);
    public static readonly CountryCode CH = new("CH", 4);

    public int PostalCodeLength { get; }
}

[ComplexValueObject]
public partial class Address
{
    public Street Street { get; }
    public City City { get; }
    public PostalCode PostalCode { get; }
    public CountryCode Country { get; }

    // Cross-component validation
    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError,
        ref Street street,
        ref City city,
        ref PostalCode postalCode,
        ref CountryCode country)
    {
        if (postalCode.Length != country.PostalCodeLength)
        {
            validationError = new ValidationError(
                $"Postal code length for country {country} must be {country.PostalCodeLength}.");
        }
    }
}
```

Each component (`Street`, `City`, etc.) enforces its own rules, while the `Address` adds cross-component validation that depends on multiple components together.

## Generic Key Types

Value Objects can have a generic key type. Use the placeholder types `TypeParamRef1` through `TypeParamRef5` (from the `Thinktecture` namespace) to reference the Value Object's own type parameters. `TypeParamRefN` maps to the Nth type parameter (1-based).

This works with both class and struct Value Objects:

```csharp
using Thinktecture;

// Class-based generic Value Object
[ValueObject<TypeParamRef1>]
public partial class Identifier<T>
   where T : notnull;

// Struct-based generic Value Object
[ValueObject<TypeParamRef1>]
public readonly partial struct Amount<T>
   where T : notnull;

// Usage
var id = Identifier<Guid>.Create(Guid.NewGuid());
var amount = Amount<decimal>.Create(42.5m);

// Validation works as expected
if (Identifier<int>.TryCreate(0, out var identifier, out var error))
{
    Console.WriteLine(identifier);
}
```

> **Constraint requirement:** The type parameter used via `TypeParamRef` must have a `notnull` constraint (or `struct`/`class`, which imply non-null). Without it, the analyzer reports [TTRESG074](Version-10.x.x---Analyzer-Diagnostics) and offers a code fix to add `where T : notnull`.

The generated API for generic-key Value Objects adapts to the type parameter's constraints. Core operations -- `Create`, `TryCreate`, `Validate`, equality, and conversion operators -- are always generated. Additional interfaces and operators are generated when the key type parameter is constrained to the corresponding interface:

| Constraint on `T`                  | Generated interface / operators              |
|------------------------------------|----------------------------------------------|
| `IParsable<T>`                     | `IParsable<TValueObject>`                    |
| `ISpanParsable<T>`                 | `ISpanParsable<TValueObject>` (NET9+)        |
| `IComparable<T>`                   | `IComparable<TValueObject>`                  |
| `IFormattable`                     | `IFormattable`                               |
| `IComparisonOperators<T,T,…>`      | Comparison operators (`<`, `>`, etc.)        |
| `IAdditionOperators<T,T,T>`        | Addition operators (`+`)                     |
| `ISubtractionOperators<T,T,T>`     | Subtraction operators (`-`)                  |
| `IMultiplyOperators<T,T,T>`        | Multiplication operators (`*`)               |
| `IDivisionOperators<T,T,T>`        | Division operators (`/`)                     |

For example, `where T : INumber<T>` enables all of the above, since `INumber<T>` extends all these interfaces.

```csharp
[ValueObject<TypeParamRef1>]
public readonly partial struct Amount<T>
   where T : INumber<T>;

// IParsable, IComparable, IFormattable, and arithmetic operators are all generated
var a = Amount<decimal>.Parse("42.5", null);
var b = Amount<decimal>.Create(10m);
var sum = a + b;
```

## Further Topics

For detailed configuration and integration guides, see:

* [Customization](Version-10.x.x---Value-Objects-Customization) — Key member generation, equality comparers, custom comparer, factory methods, null/empty handling, operators, parsing, type conversion, etc.
* [Framework Integration](Version-10.x.x---Value-Objects-Framework-Integration) — JSON (System.Text.Json, Newtonsoft.Json), MessagePack, ASP.NET Core, OpenAPI/Swashbuckle, Entity Framework Core
* [Object Factories](Version-10.x.x---Object-Factories) — Custom conversion via ObjectFactory<T>, serialization, model binding, EF Core integration
* [Source Generator Configuration](Version-10.x.x---Source-Generator-Configuration) — Logging, JetBrains annotations

## Real-World Use Cases and Ideas

The following examples demonstrate common patterns and design decisions when implementing value objects.

### ISBN (International Standard Book Number)

A string-based value object with strict validation rules including normalization and checksum verification.

```csharp
[ValueObject<string>]
public partial class ISBN
{
    static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref string value)
    {
        if (string.IsNullOrWhiteSpace(value))
        {
            validationError = new ValidationError("ISBN cannot be empty");
            return;
        }

        // Remove any hyphens and whitespace
        value = value.Replace("-", "").Replace(" ", "");

        if (!IsValidISBN(value))
        {
            validationError = new ValidationError("Invalid ISBN format or checksum");
            return;
        }
    }

    private static bool IsValidISBN(string isbn)
    {
        // ISBN-13 validation
        if (isbn.Length != 13 || !isbn.All(char.IsDigit))
            return false;

        var sum = 0;

        for (var i = 0; i < 12; i++)
        {
            var digit = isbn[i] - '0';
            sum += (i % 2 == 0) ? digit : digit * 3;
        }

        var checksum = (10 - (sum % 10)) % 10;
        return checksum == (isbn[12] - '0');
    }
}
```

### Open-ended End Date

There are multiple ways to implement an *end date* with open-end. All of them have their pros and cons.
Here are the most popular approaches I encountered in the past:

1) Use nullable `DateOnly?` (or `DateTime?`)
    * **PRO**: Better semantics, i.e. `null` means there is no end date. The default value of `DateOnly?` is `null` as well, which results in expected behavior.
    * **CON**: (LINQ) queries must check for both `null` and a concrete date, i.e. `query.Where(i => i.MyEndDate is null || i.MyEndDate > now)`. Using such query with a database usually results in worse performance because `||`/`OR` prevents the database from using an appropriate index.

2) Use `DateOnly.MaxValue` (or `DateTime`)
    * **PRO**: The condition in the (LINQ) query is straight-forward `query.Where(i => i.MyEndDate > now)`. If this query is executed on a database then the database is able to use an appropriate index which results in better performance.
    * **CON**: Using a *special value* like `DateOnly.MaxValue` to represent an open-ended date results in worse semantics.
    * **CON**: The default value of `DateOnly` (or `DateTime`) is `DateOnly.MinValue`. If not explicitly assigned, it remains at `DateOnly.MinValue`, which is usually invalid. An open-ended end date is preferable over `0001-01-01` in most use cases.

The desired solution must:

* not require `OR` in queries to improve performance
* have a default value which represents open-ended end date

An always-valid value object `OpenEndDate` which is a `readonly struct`.

```csharp
[ValueObject<DateOnly>(SkipKeyMember = true,                                                          // We implement the key member "Date" ourselves
                       KeyMemberName = nameof(Date),                                                  // Source Generator needs to know the name we've chosen
                       DefaultInstancePropertyName = "Infinite",                                      // "OpenEndDate.Infinite" represent an open-ended end date
                       EqualityComparisonOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads, // for comparison with DateOnly without implicit cast
                       ComparisonOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads,
                       AllowDefaultStructs = true,                                                    // default(OpenEndDate) is valid and means "Infinite"
                       SkipToString = true)]                                                          // We implement ToString ourselves
public partial struct OpenEndDate
{
   private readonly DateOnly? _date;

   // can be public as well
   private DateOnly Date
   {
      get => _date ?? DateOnly.MaxValue;
      init => _date = value;
   }

   /// <summary>
   /// Gets a value indicating whether the current date represents December 31st of any year.
   /// </summary>
   public bool IsEndOfYear => this != Infinite && Date is (_, 12, 31);

   /// <summary>
   /// Creates an open-ended date with the specified year, month and day.
   /// </summary>
   public static OpenEndDate Create(int year, int month, int day)
   {
      return Create(new DateOnly(year, month, day));
   }

   /// <summary>
   /// Creates an open-ended date from <see cref="DateTime"/>.
   /// </summary>
   public static OpenEndDate Create(DateTime dateTime)
   {
      return Create(dateTime.Year, dateTime.Month, dateTime.Day);
   }

   static partial void ValidateFactoryArguments(
      ref ValidationError? validationError,
      ref DateOnly date
   )
   {
      if (date == DateOnly.MinValue)
         validationError = new ValidationError("The end date cannot be DateOnly.MinValue.");
   }

   /// <summary>
   /// Adjusts the current date to the last day of the month.
   /// </summary>
   public OpenEndDate MoveToEndOfMonth()
   {
      if (this == Infinite)
         return this;

      var days = DateTime.DaysInMonth(Date.Year, Date.Month);

      return days == Date.Day
                ? this
                : Create(Date.Year, Date.Month, days);
   }

   public override string ToString() =>
      this == Infinite ? "Infinite" : Date.ToString("O", CultureInfo.InvariantCulture);
}
```

Basic usage is virtually the same as with `DateOnly` or `DateTime`.

```csharp
// Creating OpenEndDate
var specificDate = OpenEndDate.Create(2023, 12, 31);
var infiniteDate = OpenEndDate.Infinite;
var defaultDate = default(OpenEndDate); // Same as Infinite

// Date manipulation
var endOfMonth = OpenEndDate.Create(2023, 3, 15).MoveToEndOfMonth(); // 2023-03-31

// Compare the dates
var isLater = infiniteDate > specificDate; // true
var isEqual = infiniteDate == defaultDate; // true

// String representation
Console.WriteLine(specificDate); // "2023-12-31"
Console.WriteLine(infiniteDate); // "Infinite"
```

Use `OpenEndDate` with **Entity Framework Core** (see also [Support for Entity Framework Core](Version-10.x.x---Value-Objects-Framework-Integration#support-for-entity-framework-core))

```csharp
// Entity
public class Product
{
   ...
   public OpenEndDate EndDate { get; set; }
}

// query
var today = OpenEndDate.Create(DateTime.Today);

var products = await ctx.Products
                        .Where(p => p.EndDate >= today)
                        .ToListAsync();
```

Use `OpenEndDate` with **ASP.NET Core** controllers and minimal api.

Read the section "[ASP.NET Core Integration](Version-10.x.x---Value-Objects-Framework-Integration#aspnet-core-integration)" to get more information.

```csharp
// Controller
[Route("api"), ApiController]
public class DemoController : Controller
{
   [HttpGet("enddate/{endDate}")]
   public IActionResult RoundTripGet(OpenEndDate endDate)
   {
      if (!ModelState.IsValid)
         return BadRequest(ModelState);

      return Json(endDate);
   }

   [HttpPost("enddate")]
   public IActionResult RoundTripPost([FromBody] OpenEndDate endDate)
   {
      if (!ModelState.IsValid)
         return BadRequest(ModelState);

      return Json(endDate);
   }
}

// Minimal api
var app = builder.Build();
var routeGroup = app.MapGroup("/api");

routeGroup.MapGet("enddate/{date}", (OpenEndDate date) => date);
routeGroup.MapPost("enddate", ([FromBody] OpenEndDate date) => date);
```

The response is the same in both cases.

```
GET api/enddate/2023-04-05
  and
POST api/enddate with body "2023-04-05"

return "2023-04-05"
```

### Recurring Dates (Day-Month)

A date with a day and month but no year. This is useful for representing recurring events like birthdays or anniversaries.

> In this use case the year is not relevant. For use cases where the year is unknown, use [Partially-Known Date](Version-10.x.x---Discriminated-Unions#partially-known-date).

```csharp
/// <summary>
/// Represents a day and month without a year, useful for recurring dates like birthdays or anniversaries.
/// </summary>
/// <remarks>
/// Use <see cref="DateOnly"/> as the underlying type
/// * to ensure that the day and month are valid
/// * for comparison purposes
/// * for easier EF Core support
/// </remarks>
[ValueObject<DateOnly>(
   ConversionFromKeyMemberType = ConversionOperatorsGeneration.Implicit, // Allows: DayMonth d = new DateOnly(...)
   ConversionToKeyMemberType = ConversionOperatorsGeneration.None,       // Prevents: DateOnly d = dayMonth;
   SkipToString = true)]
public readonly partial struct DayMonth
{
   // Use year 2000 because it is a leap year and for correct comparisons
   private const int _REFERENCE_YEAR = 2000;

   public int Day => _value.Day;
   public int Month => _value.Month;

   static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref DateOnly value)
   {
      // Normalize: strip the year, keeping only month and day
      if (value.Year != _REFERENCE_YEAR)
         value = new DateOnly(_REFERENCE_YEAR, value.Month, value.Day);
   }

   // Add TryCreate if necessary
   public static DayMonth Create(int month, int day)
   {
      try
      {
         var date = new DateOnly(_REFERENCE_YEAR, month, day);
         return new DayMonth(date);
      }
      catch (Exception ex)
      {
         throw new ValidationException($"Invalid day '{day}' or month '{month}'.", ex);
      }
   }

   public override string ToString()
   {
      return _value.ToString("M");
   }
}
```

Usage

```csharp
// Creating DayMonth instances
var birthday = DayMonth.Create(5, 15); // May 15th
var leapDay = DayMonth.Create(2, 29);  // February 29th (works because we use leap year 2000)

// Accessing components
var day = birthday.Day;     // 15
var month = birthday.Month; // 5

var date = new DateOnly(2020, 5, 15);
DayMonth dayMonthFromDate = date; // implicit conversion
Console.WriteLine($"DayMonth from DateOnly: {dayMonthFromDate}"); // May 15th

// Comparing dates
var sameDay = DayMonth.Create(5, 15);
Console.WriteLine($"birthday == sameDay: {birthday == sameDay}");                            // true
Console.WriteLine($"birthday < DayMonth.Create(6, 1): {birthday < DayMonth.Create(6, 1)}"); // true
```

Usage with **Entity Framework Core**:

```csharp
public class Product
{
   public int Id { get; set; }
   public DayMonth ScheduledDeliveryDate { get; set; }
}
```

leads to the following Table (SQL Server):

```sql
CREATE TABLE [Products]
(
    [Id]                    int              NOT NULL,
    [ScheduledDeliveryDate] date             NOT NULL,
    -- other columns...
);
```

Querying the database:

```csharp
var deliveryDate = DayMonth.Create(1, 15);
var products = await ctx.Products
                        .Where(p => p.ScheduledDeliveryDate == deliveryDate)
                        .ToListAsync();
```

Generated SQL:

```sql
SELECT [p].[Id], [p].[ScheduledDeliveryDate], -- other columns
FROM [Products] AS [p]
WHERE [p].[ScheduledDeliveryDate] = @__deliveryDate_0
```

### Period

A time period with a definite start date and an open-ended end date.

```csharp
[ComplexValueObject]
public partial struct Period
{
   /// <summary>
   /// The definite start date of the period.
   /// </summary>
   public DateOnly From { get; }

   /// <summary>
   /// The open-ended end date of the period.
   /// </summary>
   public OpenEndDate Until { get; }

   static partial void ValidateFactoryArguments(
      ref ValidationError? validationError,
      ref DateOnly from,
      ref OpenEndDate until
   )
   {
      if (from >= until)
         validationError = new ValidationError("From must be earlier than Until");
   }

   public bool IntersectsWith(Period other)
   {
      return From <= other.Until && other.From <= Until;
   }
}
```

Usage:

```csharp
// Creating Period instances
var startDate = new DateOnly(2023, 1, 1);
var endDate = OpenEndDate.Create(2023, 12, 31);
var period = Period.Create(startDate, endDate);

// Validation examples
try
{
   var invalidPeriod = Period.Create(
      new DateOnly(2023, 12, 31),
      OpenEndDate.Create(2023, 1, 1)
   ); // Throws ValidationException
}
catch (ValidationException ex)
{
   Console.WriteLine(ex.Message); // "From must be earlier than Until"
}

// Equality comparison
var samePeriod = Period.Create(startDate, endDate);
var areEqual = period == samePeriod; // True
Console.WriteLine($"period == samePeriod: {areEqual}");

// Checking if period intersects with another period
var otherPeriod = Period.Create(new DateOnly(2023, 6, 1),
                                OpenEndDate.Create(2024, 6, 1));
var intersects = period.IntersectsWith(otherPeriod); // true
Console.WriteLine($"period.IntersectsWith(otherPeriod): {intersects}");
```

### (Always-positive) Amount

Value objects are useful for enforcing invariants automatically. Consider a calculation where the result and all intermediate values must always be positive. Using a plain `decimal` requires checking the result after every arithmetic operation, which is verbose and error-prone. A `readonly struct Amount` checks the invariant automatically.

```csharp
[ValueObject<decimal>(
    DefaultInstancePropertyName = "Zero",                                  // renames Amount.Empty to Amount.Zero
    AllowDefaultStructs = true,
    ComparisonOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads, // for comparison of amount with a decimal without implicit conversion: amount > 42m
    AdditionOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads,   // for arithmetic operations of amount with a decimal without implicit conversion: amount + 42m
    SubtractionOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads,
    MultiplyOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads,
    DivisionOperators = OperatorsGeneration.DefaultWithKeyTypeOverloads)]
public readonly partial struct Amount
{
   static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref decimal value)
   {
      if (value < 0)
         validationError = new ValidationError("Amount must be positive.");
   }
}
```

The usage is the same as with a plain `decimal`.

```csharp
// get an instance of amount from database, with Create/TryCreate or an explicit cast
var amount = Amount.Create(1m);
var otherAmount = (Amount)2m;
var zero = Amount.Zero;

// equality comparisons
amount == zero; // false
amount > otherAmount; // false
amount > 42m; // false
amount.CompareTo(otherAmount); // -1

// arithmetic operations
amount + otherAmount; // 3
amount + 42m // 43
```

### Monetary Amount with Specific Rounding

In some cases we need to round the amount to a specific number of decimal places.
The `Money` value object is a good candidate for this.
It is always positive and rounded to 2 decimal places.
The rounding strategy can be specified via a `MoneyRoundingStrategy` which is a `SmartEnum`.

> Multiplication and division need special handling because they can lead to more than 2 decimal places. In that case the developer has to decide the rounding strategy.

```csharp
[ValueObject<decimal>(
   DefaultInstancePropertyName = "Zero",
   AllowDefaultStructs = true,
   MultiplyOperators = OperatorsGeneration.None,
   DivisionOperators = OperatorsGeneration.None)]
public readonly partial struct Money
   : IMultiplyOperators<Money, int, Money> // Multiplication with int don't lead to more than 2 decimal places
{
   static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref decimal value)
   {
      if (value < 0)
      {
         validationError = new ValidationError("Amount cannot be negative");
         return;
      }

      value = MoneyRoundingStrategy.Default.Round(value);
   }

   public static Money? Create(decimal? amount, MoneyRoundingStrategy roundingStrategy)
   {
      return amount is null ? null : Create(amount.Value, roundingStrategy);
   }

   public static Money Create(decimal amount, MoneyRoundingStrategy roundingStrategy)
   {
      return Create(roundingStrategy.Round(amount));
   }

   public static Money operator *(Money left, int right)
   {
      return Create(left._value * right);
   }

   public static Money operator *(int right, Money left)
   {
      return Create(left._value * right);
   }
}

[SmartEnum]
public partial class MoneyRoundingStrategy
{
   public static readonly MoneyRoundingStrategy Default = new(d => decimal.Round(d, 2));
   public static readonly MoneyRoundingStrategy Up = new(d => decimal.Round(d, 2, MidpointRounding.ToPositiveInfinity));
   public static readonly MoneyRoundingStrategy Down = new(d => decimal.Round(d, 2, MidpointRounding.ToNegativeInfinity));

   [UseDelegateFromConstructor]
   public partial decimal Round(decimal value);
}
```

Usage:

```csharp
// Creating monetary amounts
var price = Money.Create(19.999m, MoneyRoundingStrategy.Down);   // 19.99 (rounds down)
var roundedUp = Money.Create(19.991m, MoneyRoundingStrategy.Up); // 20.00 (rounds up)
var zero = Money.Zero;                                           // 0.00

// Arithmetic operations
Money sum = price + roundedUp;        // 39.99
Money difference = roundedUp - price; // 0.01
Money doubled = price * 2;            // 39.98 (multiplication with int)
Money tripled = 3 * price;            // 59.97 (multiplication with int)

// Division or multiplication with decimal need special handling
var multiplicationResult = Money.Create(price * 1.234m); // 24.66766 => 24.67 (uses MoneyRoundingStrategy.Default)

// Comparison
Console.WriteLine($"roundedUp > price: {roundedUp > price}"); // true
```

### FileUrn - Composite Identifier with String Serialization

The `FileUrn` value object represents a file location combining a file store identifier and a store-specific URN.
It is designed to be used in scenarios where you need to uniquely identify files across different storage systems.
The serialization to/from string allows easy storage and transmission of the file location.

```csharp
/// <summary>
/// Represents a file location combining a file store identifier and a store-specific URN.
/// </summary>
[ComplexValueObject(
   ConstructorAccessModifier = AccessModifier.Public,
   DefaultStringComparison = StringComparison.OrdinalIgnoreCase)]
[ObjectFactory<string>(UseForSerialization = SerializationFrameworks.All)] // (de)serialization to/from string
public partial class FileUrn
{
   public string FileStore { get; }
   public string Urn { get; }

   static partial void ValidateFactoryArguments(
      ref ValidationError? validationError,
      ref string fileStore,
      ref string urn)
   {
      if (string.IsNullOrWhiteSpace(fileStore))
      {
         validationError = new ValidationError("FileStore cannot be empty");
         fileStore = string.Empty;
         urn = string.Empty;
         return;
      }

      if (string.IsNullOrWhiteSpace(urn))
      {
         validationError = new ValidationError("Urn cannot be empty");
         fileStore = string.Empty;
         urn = string.Empty;
         return;
      }

      fileStore = fileStore.Trim();
      urn = urn.Trim();

      // ':' is used as separator in ToValue(), so fileStore must not contain it
      if (fileStore.Contains(':'))
      {
         validationError = new ValidationError("FileStore must not contain ':' (used as separator)");
         fileStore = string.Empty;
         urn = string.Empty;
         return;
      }
   }

   /// <summary>
   /// Construction of a <see cref="FileUrn"/> from <see cref="string"/>.
   /// </summary>
   public static ValidationError? Validate(
      string? value,
      IFormatProvider? provider,
      out FileUrn? item)
   {
      if (string.IsNullOrWhiteSpace(value))
      {
         item = null;
         return null;
      }

      // Format: "fileStore:urn"
      var separatorIndex = value.IndexOf(':');

      if (separatorIndex <= 0 || separatorIndex == value.Length - 1)
      {
         item = null;
         return new ValidationError("Invalid FileUrn format. Expected 'fileStore:urn'");
      }

      var fileStore = value[..separatorIndex];
      var urn = value[(separatorIndex + 1)..];

      return Validate(fileStore, urn, out item);
   }

   /// <summary>
   /// Conversion/serialization to <see cref="string"/>.
   /// </summary>
   public string ToValue()
   {
      return $"{FileStore}:{Urn}";
   }
}
```

Usage:

```csharp
// Creating a FileUrn from its components
var documentLocation = FileUrn.Create("blob storage", "containers/documents/contract.pdf");
var imageLocation = FileUrn.Create("local file system", "images/profile/user123.jpg");

// Parsing from string
var parsed = FileUrn.Parse("blob storage:containers/documents/contract.pdf", null);       // IParsable.Parse
Console.WriteLine($"parsed file urn: {parsed}");                                  // { FileStore = blob storage, Urn = containers/documents/contract.pdf }
Console.WriteLine($"documentLocation == parsed: {documentLocation == parsed}"); // true

// Validation
try
{
   var invalid = FileUrn.Parse("invalid-format", null);
}
catch (FormatException ex)
{
   Console.WriteLine(ex.Message); // "Invalid FileUrn format. Expected 'fileStore:urn'"
}

// Serialization
var json = JsonSerializer.Serialize(documentLocation);
Console.WriteLine($"Serialized JSON: {json}"); // "blob storage:containers/documents/contract.pdf"

var deserialized = JsonSerializer.Deserialize<FileUrn>(json);
Console.WriteLine($"Deserialized FileUrn: {deserialized}"); // blob storage:containers/documents/contract.pdf
```

> **EF Core performance tip**: If `FileUrn` is persisted via EF Core, the `Validate` method (which parses the string format) runs on every database read by default. To bypass this, add `HasCorrespondingConstructor = true` to the `[ObjectFactory]` attribute and provide a matching `private` constructor:
>
> ```csharp
> [ObjectFactory<string>(UseForSerialization = SerializationFrameworks.All, HasCorrespondingConstructor = true)]
> public partial class FileUrn
> {
>     // Used by EF Core to skip Validate on read
>     private FileUrn(string value)
>     {
>         var parts = value.Split(':', 2);
>         FileStore = parts[0];
>         Urn = parts[1];
>     }
>     // ...
> }
> ```
>
> See [HasCorrespondingConstructor](Version-10.x.x---Object-Factories#hascorrespondingconstructor) for full details.

### Jurisdiction

> This example also appears in [Discriminated Unions](Version-10.x.x---Discriminated-Unions#jurisdiction), where it is discussed from the union perspective.

Combination of value objects and union types.
Jurisdictions can be a country, a federal state or a district. The `Unknown` type is used to represent an unknown jurisdiction.

```csharp
[RegularUnion]
public abstract partial class Jurisdiction
{
   [ValueObject<string>(KeyMemberName = "IsoCode")]
   [KeyMemberEqualityComparer<ComparerAccessors.StringOrdinalIgnoreCase, string>] // case-insensitive comparison
   [KeyMemberComparer<ComparerAccessors.StringOrdinalIgnoreCase, string>]
   public partial class Country : Jurisdiction
   {
      static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref string isoCode)
      {
         if (string.IsNullOrWhiteSpace(isoCode))
         {
            validationError = new ValidationError("ISO code is required.");
            isoCode = string.Empty;
            return;
         }

         isoCode = isoCode.Trim();

         if (isoCode.Length != 2)
            validationError = new ValidationError("ISO code must be exactly 2 characters long.");
      }
   }

   /// <summary>
   /// Let's assume that the federal state is represented by an number.
   /// </summary>
   [ValueObject<int>(KeyMemberName = "Number")]
   public partial class FederalState : Jurisdiction;

   [ValueObject<string>(KeyMemberName = "Name")]
   [KeyMemberEqualityComparer<ComparerAccessors.StringOrdinalIgnoreCase, string>] // case-insensitive comparison
   [KeyMemberComparer<ComparerAccessors.StringOrdinalIgnoreCase, string>]
   public partial class District : Jurisdiction;

   /// <summary>
   /// The complex type adds appropriate equality comparison (i.e., it checks for type only).
   /// </summary>
   [ComplexValueObject]
   public partial class Unknown : Jurisdiction
   {
      public static readonly Unknown Instance = new();
   }
}
```

Usage:

```csharp
// Creating different jurisdictions
var district = Jurisdiction.District.Create("District 42");
var country = Jurisdiction.Country.Create("DE");
var unknown = Jurisdiction.Unknown.Instance;

// Comparing jurisdictions
var district42 = Jurisdiction.District.Create("DISTRICT 42");
Console.WriteLine($"district == district42: {district == district42}"); // true

var district43 = Jurisdiction.District.Create("District 43");
Console.WriteLine($"district == district43: {district == district43}"); // false

Console.WriteLine($"unknown == Jurisdiction.Unknown.Instance: {unknown == Jurisdiction.Unknown.Instance}"); // true

// Validation examples
try
{
   var invalidJurisdiction = Jurisdiction.Country.Create("DEU"); // Throws ValidationException
}
catch (ValidationException ex)
{
   Console.WriteLine(ex.Message); // "ISO code must be exactly 2 characters long."
}

var description = district.Switch(
   country: c => $"Country: {c}",
   federalState: s => $"Federal state: {s}",
   district: d => $"District: {d}",
   unknown: _ => "Unknown"
);

Console.WriteLine(description);
```

If the `Jurisdiction` must be serialized as JSON then it requires a custom JSON converter.
The converter needs to know the type of the object to be serialized. This can be achieved by using a [Smart Enum as a discriminator (JurisdictionJsonConverter)](Version-10.x.x---Smart-Enums#discriminator-in-a-json-converter).

### TimePeriod with Behavior Methods

A complex value object that encapsulates a time range with domain-specific behavior like calculating duration, checking containment, and detecting overlaps.

```csharp
[ComplexValueObject]
public partial class TimePeriod
{
    public DateTime Start { get; }
    public DateTime End { get; }

    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError,
        ref DateTime start,
        ref DateTime end)
    {
        if (end < start)
            validationError = new ValidationError("End date cannot be before start date.");
    }

    // Domain-specific behavior is encapsulated
    public TimeSpan Duration => End - Start;
    public bool Contains(DateTime date) => date >= Start && date <= End;
    public bool Overlaps(TimePeriod other) => Start < other.End && other.Start < End;
}
```

Usage:

```csharp
// Creation enforces validation
var period = TimePeriod.Create(new DateTime(2024, 5, 10), new DateTime(2024, 5, 15));

// This would throw a ValidationException during creation
// var invalid = TimePeriod.Create(new DateTime(2024, 5, 15), new DateTime(2024, 5, 10));

// Exception-free creation
if (!TimePeriod.TryCreate(
        new DateTime(2024, 5, 15),
        new DateTime(2024, 5, 10),
        out var tryPeriod,
        out var error))
{
    // handle error
}

// Accessing encapsulated behavior
TimeSpan duration = period.Duration;
bool contains = period.Contains(DateTime.Now);
bool overlaps = period.Overlaps(TimePeriod.Create(new DateTime(2024, 5, 12), new DateTime(2024, 5, 20)));
```

### CurrencyAmount with Arithmetic Operators

A complex value object demonstrating how to encapsulate arithmetic operators for domain-specific behavior. The `CurrencyAmount` type ensures currency consistency and validates amounts.

```csharp
[ValueObject<string>]
public partial class CurrencyCode
{
    public static readonly CurrencyCode EUR = Create("EUR");

    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError, ref string value)
    {
        if (string.IsNullOrWhiteSpace(value) || value.Length != 3)
        {
            validationError = new ValidationError("Currency code must be 3 characters long.");
            return;
        }

        value = value.ToUpperInvariant();
    }
}

[ComplexValueObject]
public partial struct CurrencyAmount :
    IAdditionOperators<CurrencyAmount, CurrencyAmount, CurrencyAmount>,
    ISubtractionOperators<CurrencyAmount, CurrencyAmount, CurrencyAmount>,
    IMultiplyOperators<CurrencyAmount, int, CurrencyAmount>
{
    public decimal Amount { get; }
    public CurrencyCode Currency { get; }

    static partial void ValidateFactoryArguments(
        ref ValidationError? validationError, ref decimal amount, ref CurrencyCode currency)
    {
        if (amount < 0)
            validationError = new ValidationError("Amount cannot be negative.");

        if (currency is null)
             validationError = new ValidationError("Currency must be specified.");

        amount = Math.Round(amount, 2);
    }

    public static CurrencyAmount operator +(CurrencyAmount left, CurrencyAmount right)
    {
        if (left.Currency != right.Currency)
            throw new InvalidOperationException("Cannot add amounts of different currencies.");

        return Create(left.Amount + right.Amount, left.Currency);
    }

    public static CurrencyAmount operator -(CurrencyAmount left, CurrencyAmount right)
    {
        if (left.Currency != right.Currency)
            throw new InvalidOperationException("Cannot subtract amounts of different currencies.");

        return Create(left.Amount - right.Amount, left.Currency);
    }

    public static CurrencyAmount operator *(CurrencyAmount left, int right)
    {
        return Create(left.Amount * right, left.Currency);
    }
}
```

Usage:

```csharp
var price = CurrencyAmount.Create(19.99m, CurrencyCode.EUR);
var tax = CurrencyAmount.Create(3.80m, CurrencyCode.EUR);

CurrencyAmount total = price + tax;   // 23.79 EUR
CurrencyAmount change = total - price; // 3.80 EUR
CurrencyAmount doubled = price * 2;   // 39.98 EUR
```
