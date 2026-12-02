Discriminated unions are a powerful feature that allows a type to hold a value that could be one of several different types. They bring type safety and exhaustive pattern matching to these scenarios — the compiler ensures every case is handled, eliminating an entire class of runtime errors.

* [Articles](#articles)
* [Why Discriminated Unions?](#why-discriminated-unions)
* [Getting Started](#getting-started)
    * [Installation](#installation)
    * [Choosing between Ad hoc and Regular Unions](#choosing-between-ad-hoc-and-regular-unions)
* [Ad hoc unions](#ad-hoc-unions)
    * [What you implement](#what-you-implement)
    * [What is implemented for you](#what-is-implemented-for-you)
    * [Generic ad hoc unions](#generic-ad-hoc-unions)
* [Regular unions](#regular-unions)
    * [Basic implementation](#basic-implementation)
    * [Domain-specific behavior with abstract methods](#domain-specific-behavior-with-abstract-methods)
    * [Closed hierarchies (C# 15)](#closed-hierarchies-c-15)
    * [Cases outside the union type (C# 15)](#cases-outside-the-union-type-c-15)
* [Pattern Matching with Switch/Map](#pattern-matching-with-switchmap)
    * [Performance: Avoiding Closures with Static Lambdas](#performance-avoiding-closures-with-static-lambdas)
    * [Troubleshooting: Return Type Inference in Switch](#troubleshooting-return-type-inference-in-switch)
* [C# 15 unions and Thinktecture unions](#c-15-unions-and-thinktecture-unions)
    * [Choosing between a C# union and an ad hoc union](#choosing-between-a-c-union-and-an-ad-hoc-union)
    * [Using an ad hoc union as a C# union](#using-an-ad-hoc-union-as-a-c-union)
    * [Thinktecture types and union declarations](#thinktecture-types-and-union-declarations)
* [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](#regularunion-adhocunion-and-union)
* [Further Topics](#further-topics)
* [Real-world use cases and ideas](#real-world-use-cases-and-ideas)
    * [API Response Handling in Controllers](#api-response-handling-in-controllers)
    * [Order State Management with Transitions](#order-state-management-with-transitions)
    * [Smart Enum + Union Integration (MessageProcessorType)](#smart-enum--union-integration-messageprocessortype)
    * [Partially Known Date](#partially-known-date)
    * [Jurisdiction](#jurisdiction)

> **This guide covers the basics.** For advanced topics, see the companion pages:
> * [Customization](Discriminated-Unions-Customization)
> * [Framework Integration](Discriminated-Unions-Framework-Integration)
> * [Object Factories](Object-Factories)
> * [Source Generator Configuration](Source-Generator-Configuration)

## Articles

* [Discriminated Unions: Representation of Alternative Types in .NET](https://www.thinktecture.com/en/net/discriminated-unions-representation-of-alternative-types-in-dotnet/)
* [Pattern Matching with Discriminated Unions in .NET](https://www.thinktecture.com/en/net/pattern-matching-with-discriminated-unions-in-net/)
* [Discriminated Unions in .NET: Modeling States and Variants](https://www.thinktecture.com/en/net/discriminated-unions-in-net-modeling-states-and-variants/)
* [Discriminated Unions in .NET: Integration with Frameworks and Libraries](https://www.thinktecture.com/en/net/discriminated-unions-in-net-integration-with-frameworks-and-libraries/)

## Why Discriminated Unions?

Traditional C# approaches for representing values with multiple possible outcomes often lead to runtime errors and code that's difficult to maintain. Here are three common patterns and their pitfalls:

**Tuples with nullable fields** — A method that loads an order from the database returns `(Order? Order, bool IsSoftDeleted, string? Error)` to represent three possible outcomes: the order was found, it was soft-deleted, or an error occurred. The type system doesn't prevent invalid combinations (e.g., `order` is null, `error` is null, and `isSoftDeleted` is false). Correct interpretation relies on conventions, not the compiler.

**Result\<T\> with boolean flags** — A generic `Result<T>` class with `IsSuccess`, `Value`, and `Error` properties. The compiler doesn't prevent accessing `Value` when `IsSuccess` is false, leading to potential `NullReferenceException`. There's no exhaustiveness guarantee — adding new states to the status flag doesn't produce compile errors at call sites.

**Exceptions for control flow** — Using exceptions for expected outcomes like "not found" creates performance overhead, obscures normal flow, and requires the caller to know which exceptions a method might throw (unlike return types, exceptions aren't part of the method signature).

Discriminated unions solve these problems by modeling the alternatives directly in the type system. A `Result<T>` refactored as a union can only be `Success` or `Failure` — never both, never neither. The library generates a `Switch` method that requires a handler for every case — forget one, and the code won't compile:

```csharp
[RegularUnion]
public partial record Result<T>
{
    public sealed record Success(T Value) : Result<T>;
    public sealed record Failure(string Error) : Result<T>;
}

Result<Order> result = GetOrder(123);

result.Switch(
    success: s => Handle(s.Value),
    failure: f => Handle(f.Error)  // Compile error if you forget this
);
```

**Identifying Discriminated Union Candidates in Your Code:**

- Classes with "type flags" or enums used to determine how to interpret other properties
- Extensive `switch`/`if-else` chains based on an object's runtime type or status flag
- Methods returning complex tuples with multiple nullable properties representing mutually exclusive outcomes
- Base classes where derived classes mainly differ by the data they hold for a specific state

## Getting Started

### Installation

* C# 13 (or higher) for generated code
* .NET 10 SDK (or higher) for building projects
* Target framework net9.0 (or higher)
* NuGet package: [![Thinktecture.Runtime.Extensions](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.svg?maxAge=60&label=Thinktecture.Runtime.Extensions)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions/)

### Choosing between Ad hoc and Regular Unions

The library provides two flavors of unions:

- **Ad hoc unions**: Combine types that share no common base class into a single union type. Use these when the member types (generics) are unrelated and already exist independently (e.g., `string`, `int`, `List<ValidationError>`).
- **Regular unions**: Model a type hierarchy where all cases derive from a common abstract base. Use these when the cases are conceptually related and benefit from shared behavior or properties.

C# 15 adds its own `union` declaration. See [C# 15 unions and Thinktecture unions](#c-15-unions-and-thinktecture-unions) for the differences and for the combination of both.

> **Requirements (Ad hoc Unions)**
> - The type must be declared as `partial`
> - Apply `[AdHocUnion<T1, T2>]` (member types as type arguments) or `[AdHocUnion(typeof(T1), typeof(T2))]` (member types as constructor arguments, when the generic approach is not possible)
> - The union type can be generic — use `TypeParamRef1`–`TypeParamRef5` to reference the union's own type parameters (see [Generic ad hoc unions](#generic-ad-hoc-unions))

> **Requirements (Regular Unions)**
> - Base class must be `partial`
> - Apply `[RegularUnion]` attribute to the base type
> - Derived types must be `sealed` or have private constructors only, unless they are `closed` (C# 15)
> - In a union that is not closed, derived types must be nested inside the base type. A closed union (C# 15) also accepts derived types anywhere in the same assembly (see [Cases outside the union type (C# 15)](#cases-outside-the-union-type-c-15))

## Ad hoc unions

Ad hoc unions combine types that share no common base class into a single union type — the simplest way to get started.

### What you implement

Create a `partial` `class`, `struct` or `ref struct` and annotate it with `[AdHocUnion<T1, T2>]` (member types as type arguments) or with `[AdHocUnion(typeof(T1), typeof(T2))]` (member types as constructor arguments).

The generic `[AdHocUnion<T1, T2>]` exists since version 10.7.0. With an older version of the library, write `[Union<T1, T2>]`. There `[AdHocUnion<T1, T2>]` fails with error CS0308 ("The non-generic type 'AdHocUnionAttribute' cannot be used with type arguments"). See [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](#regularunion-adhocunion-and-union).

#### Generic approach (recommended for most cases)

```csharp
// class
[AdHocUnion<string, int>]
public partial class TextOrNumber;

// struct
[AdHocUnion<string, int>]
public partial struct TextOrNumber;

// ref struct
[AdHocUnion<string, int>]
public ref partial struct TextOrNumber;
```

The generic `AdHocUnionAttribute` allows up to 5 member types:

```csharp
[AdHocUnion<string, int, bool, Guid, char>]
public partial class MyUnion;
```

#### Non-generic approach (for complex type scenarios)

The non-generic `AdHocUnionAttribute` is useful when you need to specify types that cannot be expressed as generic type parameters, such as nullable reference types (`List<string?>`), or other edge cases where C# generic attribute constraints become limiting.

```csharp
// Using AdHocUnion with typeof()
[AdHocUnion(typeof(string), typeof(int))]
public partial class TextOrNumber;

// Up to 5 types supported
[AdHocUnion(typeof(string), typeof(int), typeof(bool), typeof(Guid), typeof(char))]
public partial class MyUnion;

// Complex scenarios: nullable reference types in generic collections
[AdHocUnion(typeof(List<string?>), typeof(int))]
public partial class ListOrNumber;
```

Both approaches generate identical functionality. Use the generic approach for simplicity, and the non-generic approach when you hit generic attribute limitations.

### What is implemented for you

The source generator creates a comprehensive set of features:

```csharp
// Implicit conversion from one of the member types
TextOrNumber textOrNumberFromString = "text";
TextOrNumber textOrNumberFromInt = 42;

// Type checking
bool isText = textOrNumberFromString.IsString;
bool isNumber = textOrNumberFromString.IsInt32;

// Type-safe value access
// Throws "InvalidOperationException" if type doesn't match
string text = textOrNumberFromString.AsString;
int number = textOrNumberFromInt.AsInt32;

// Alternative: explicit casting
string text = (string)textOrNumberFromString;
int number = (int)textOrNumberFromInt;

// Get untyped value
object value = textOrNumberFromString.Value;

// Built-in equality comparison
bool equals = textOrNumberFromInt.Equals(textOrNumberFromString);
bool equal = textOrNumberFromInt == textOrNumberFromString;
bool notEqual = textOrNumberFromInt != textOrNumberFromString;

// ToString - delegates to the contained value's ToString()
string str = textOrNumberFromInt.ToString();  // "42"

// GetHashCode - delegates to the contained value's GetHashCode()
int hash = textOrNumberFromInt.GetHashCode();
```

> **Note:** C# does not allow user-defined conversion operators from `object` or interface types. If a member type is `object` or an interface, no implicit or explicit conversion operator is generated for that type — use the constructor instead.

> **Accessibility:** Every member type must be at least as accessible as the union itself. A `public` union with an `internal` member type does not compile, because the generated conversion operators, `AsX` properties, `Switch`/`Map` overloads, constructors and factory methods all expose that member type, and C# requires conversion operators to be `public`. The analyzer reports `TTRESG077` for this case. Either make the union `internal` as well, or make the member type `public`.

> **C# union:** In a project that compiles as C# 15, an ad hoc union is a C# union as well. See [Using an ad hoc union as a C# union](#using-an-ad-hoc-union-as-a-c-union).

> **Serialization and model binding:** Ad hoc unions don't carry a type discriminator, so they can't be serialized as polymorphic JSON out of the box. To enable JSON serialization, ASP.NET Core model binding, or EF Core persistence, add `[ObjectFactory<T>]` to define how the union converts to/from a primitive type. See [Framework Integration](Discriminated-Unions-Framework-Integration#object-factory-setup) for a worked example.

### Generic ad hoc unions

Ad hoc unions can be generic. Use the placeholder types `TypeParamRef1` through `TypeParamRef5` (from the `Thinktecture` namespace) to reference the union type's own type parameters. `TypeParamRefN` maps to the Nth type parameter (1-based).

#### Basic usage

Each `TypeParamRef` placeholder becomes the corresponding type parameter in the generated code:

```csharp
using Thinktecture;

[AdHocUnion<TypeParamRef1, TypeParamRef2>]
public partial struct Either<T1, T2>;

// Usage — type parameter members don't get implicit conversion operators,
// use constructors or factory methods instead
Either<string, int> value = new Either<string, int>("hello");        // constructor
Either<string, int> number = Either<string, int>.CreateT2(42);       // factory method
```

#### Mixing type parameters with concrete types

You can combine `TypeParamRef` placeholders with concrete types in the same union:

```csharp
using Thinktecture;

[AdHocUnion<TypeParamRef1, string>]
public partial struct Result<T>;

// Usage
Result<int> success = Result<int>.CreateT(42);  // factory method — T is a type parameter
Result<int> error = "Something failed";          // implicit conversion — string is a concrete type
```

The non-generic `AdHocUnionAttribute` works the same way:

```csharp
using Thinktecture;

[AdHocUnion(typeof(TypeParamRef1), typeof(string))]
public partial struct Result<T>;
```

#### Nested generic usage

`TypeParamRef` placeholders can appear inside constructed generic types. The source generator resolves them to the actual type parameter:

```csharp
using Thinktecture;

[AdHocUnion<TypeParamRef1, List<TypeParamRef1>>]
public partial struct SingleOrMany<T>;

// Usage
SingleOrMany<int> single = SingleOrMany<int>.CreateT(42);  // factory method — T is a type parameter
SingleOrMany<int> many = new List<int> { 1, 2, 3 };        // implicit conversion — List<int> is a concrete constructed type
```

#### What is generated for type parameter members

For union members that are type parameters, the source generator produces **constructors and factory methods** instead of conversion operators. C# allows the declaration of such operators, but their behavior depends on the actual type argument: for specific instantiations the conversion becomes ambiguous or is silently not applied. The generator therefore does not create them. If you control the instantiations of your union, you can declare the operator yourself; see [Conversion operators for type parameter members](Discriminated-Unions-Customization#conversion-operators-for-type-parameter-members).

When any member triggers factory method generation (type parameter, interface, `System.Object`, or duplicate type), factory methods are generated for **all** members — not just the triggering ones. Constructors and conversion operators are still generated for eligible members as usual.

```csharp
[AdHocUnion<TypeParamRef1, string>]
public partial struct Result<T>;

// Type parameter member — use constructor or factory method (no implicit conversion available)
Result<int> success = new Result<int>(42);
Result<int> alsoSuccess = Result<int>.CreateT(42);

// Concrete type member — implicit conversion still works, factory method also available
Result<int> error = "Something failed";
Result<int> alsoError = Result<int>.CreateString("Something failed");
```

You can control factory method generation with the `FactoryMethodGeneration` property. See the [Customization guide](Discriminated-Unions-Customization#factory-method-generation) for details.

The generated `IsT`/`AsT` properties, `Switch`/`Map` methods, and equality members all work with type parameter members the same way they do with concrete types.


---

## Regular unions

While ad hoc unions are quick to set up for combining existing types, regular unions use inheritance to model domain concepts where each case can have its own properties, validation, and behavior.

Regular unions provide more flexibility through inheritance. They're ideal for:

- Domain modeling with distinct subtypes
- Complex hierarchies with shared behavior
- Integration with other features like value objects

### Basic implementation

Simple union using inheritance:

```csharp
[RegularUnion]
public partial class Animal
{
    public sealed class Dog : Animal
    {
        public string Name { get; }

        public Dog(string name) => Name = name;
    }

    public sealed class Cat : Animal
    {
        public string Name { get; }

        public Cat(string name) => Name = name;
    }
}

// Usage
Animal animal = new Animal.Dog("Rover");

// Pattern matching
animal.Switch(
    dog: d => Console.WriteLine($"Dog: {d.Name}"),
    cat: c => Console.WriteLine($"Cat: {c.Name}")
);
```

Same as above but using `records`:

```csharp
[RegularUnion]
public partial record AnimalRecord
{
   public sealed record Dog(string Name) : AnimalRecord;

   public sealed record Cat(string Name) : AnimalRecord;
}
```

The source generator implements an implicit conversion for every unique constructor parameter type. The generation of the conversion can be customized the same way as with ad hoc unions (see [Customizing conversion operators](Discriminated-Unions-Customization#customizing-conversion-operators)).

Regular unions also support **nesting** — a derived type can itself be a `[RegularUnion]` with further sealed subtypes, enabling hierarchical modeling like `ApiResponse > Failure > NotFound | Unauthorized`. See [Nesting Unions](Discriminated-Unions-Customization#nesting-unions) in the Customization guide for the full rules.

### Domain-specific behavior with abstract methods

Regular unions can encapsulate state-specific behavior using abstract methods on the base class, with each derived type providing its own implementation:

```csharp
[RegularUnion]
public partial record OrderState
{
    // Behavior specific to the state
    public abstract bool CanCancel();

    public sealed record Pending(DateTime CreatedAt) : OrderState
    {
        public override bool CanCancel() => true; // Can cancel while pending
    }

    public sealed record Shipped(DateTime ShippedAt, string TrackingNumber) : OrderState
    {
        public override bool CanCancel() => false; // Cannot cancel once shipped
    }

   // more states ...
}

// Usage
OrderState currentState = /* get state */;

if (currentState.CanCancel())
{
    // Proceed with cancellation
}
```

Alternatively, behavior can be implemented externally using the `Switch` method, which is often preferred for state transitions or operations involving multiple domain objects:

```csharp
public bool TryCancelOrder(Order order)
{
    return order.CurrentState.Switch(
        pending: _ =>
        {
            order.SetState(new OrderState.Cancelled(DateTime.UtcNow, "Cancelled by user"));
            return true;
        },
        shipped: _ => false, // Cannot cancel

        // handling of other states
    );
}
```

**When to use each approach:**

- **Abstract methods**: Use when the behavior is inherent to the state itself and requires no external dependencies (e.g., `CanCancel()`, `GetDisplayName()`).
- **External Switch**: Prefer when the operation involves state transitions, interacts with multiple domain objects, or has cross-cutting concerns like logging or authorization.

> **Serialization and persistence:** Regular unions are polymorphic types. For JSON, apply `[JsonDerivedType]` attributes to the base class so System.Text.Json includes a `$type` discriminator. For EF Core, use the standard TPH or TPT inheritance mapping. See [Framework Integration](Discriminated-Unions-Framework-Integration) for configuration details (including a [complete EF Core example](Discriminated-Unions-Framework-Integration#entity-framework-core-1)) and the [Partially Known Date](#partially-known-date) use case below.

### Closed hierarchies (C# 15)

C# 15 adds the modifier `closed` for classes and records. A closed type is implicitly abstract, and the compiler knows all its direct subtypes.

The source generator declares a regular union type `closed` when the project compiles as C# 15 or later and `System.Runtime.CompilerServices.IsClosedTypeAttribute` is available (.NET 11, or a declaration in the project). Otherwise it declares the type `abstract`. You write neither modifier:

```csharp
[RegularUnion]
public partial record AnimalRecord // the generated part declares the type "closed" or "abstract"
{
   public sealed record Dog(string Name) : AnimalRecord;

   public sealed record Cat(string Name) : AnimalRecord;
}

AnimalRecord animal = new AnimalRecord.Dog("Rover");

// The generated Switch/Map methods are the same for a closed and for an abstract union
animal.Switch(
    dog: d => Console.WriteLine($"Dog: {d.Name}"),
    cat: c => Console.WriteLine($"Cat: {c.Name}")
);

// A switch expression needs no discard arm, because the compiler knows that Dog and Cat are the only cases
var description = animal switch
{
    AnimalRecord.Dog d => $"Dog: {d.Name}",
    AnimalRecord.Cat c => $"Cat: {c.Name}"
};

Console.WriteLine(description);
```

**Requirements:**

- The project compiles as C# 15 or later, and the type `System.Runtime.CompilerServices.IsClosedTypeAttribute` is available. A project that targets .NET 11 fulfils both conditions with its default settings.
- There is no setting. The source generator decides when it runs.
- A project that compiles as C# 14 or older, for example a project that targets .NET 9 or .NET 10 with its default settings, gets `abstract` and needs nothing. The generated `Switch` and `Map` methods are the same in both cases.

**Rules:**

- Write no modifier on a type with `[RegularUnion]`.
- A union type that you declare `abstract` is not closed. The analyzer reports warning TTRESG111 on the modifier, and the code fix "Replace 'abstract' with 'closed'" changes it.
- When the type has `abstract` on several partial declarations, every declaration needs the fix. After a single fix, the type has `closed` and `abstract` together, which is error CS9384 until all declarations are changed. Fix-all changes all declarations in one step.
- A `closed` that you write yourself is valid, and one partial declaration with `closed` is enough. You need it when another source generator must see the modifier, because another source generator sees only your declarations and not the generated part. An example is System.Text.Json source generation, see [Framework Integration](Discriminated-Unions-Framework-Integration#systemtextjson-source-generation).
- `closed` and `abstract` together are error CS9384.
- A closed union can have constructors with any accessibility and a primary constructor. The analyzer reports TTRESG009 (constructors must be private) and TTRESG043 (primary constructor) only for a union that is not closed.
- The cases of a closed union can be declared anywhere in the same assembly: in another file, in another namespace, or nested in another type. See [Cases outside the union type (C# 15)](#cases-outside-the-union-type-c-15).
- A derived record must be sealed, and a derived class must be sealed or have private constructors only. A closed intermediate type is the exception (see "Nested unions" below).
- A case must not be generic (TTRESG053), and a case that is not abstract must not be less accessible than the union (TTRESG056).

**Keeping a union as in version 10:**

Declare the union type `abstract` and suppress TTRESG111. The type is then abstract and not closed, as in version 10:

```csharp
#pragma warning disable TTRESG111 // keep the union abstract
[RegularUnion]
public abstract partial record AnimalRecord
#pragma warning restore TTRESG111
{
   public sealed record Dog(string Name) : AnimalRecord;

   public sealed record Cat(string Name) : AnimalRecord;
}
```

You can also suppress TTRESG111 with `<NoWarn>` in the project file or with an `.editorconfig` entry. Reasons to keep a union abstract:

- A case derives from the union type with other type arguments, for example `sealed class IntCase : Gen<int>` inside `Gen<T>`. A closed type does not allow this (error CS9383).
- A record in another assembly derives from a record union. A closed type does not allow this (error CS9382).
- A library has a public union, and consumers that compile as C# 15 must not need to change their code. See "Libraries" below.
- The union type has a `[JsonConverter]`, and the application enables `InferClosedTypePolymorphism` of System.Text.Json. See [Framework Integration](Discriminated-Unions-Framework-Integration#multi-format-serialization-regular).
- A project has several target frameworks, one target cannot compile `closed`, and the union type needs a modifier that you write yourself. See "Multi-target projects" below.

**`Switch`/`Map` or a switch expression:**

`Switch` and `Map` stay the recommended default, also for a closed union. A missing handler is a compile error in every project and with every C# version, and the call looks the same as for Smart Enums and ad hoc unions.

A switch expression is a valid alternative for a closed union. It offers patterns and `when` clauses, and it needs no delegates. Consider these limits:

- A missing case is only warning CS8509. To turn it into an error, add `<WarningsAsErrors>$(WarningsAsErrors);CS8509</WarningsAsErrors>` to the project file.
- The compiler checks switch **expressions** only. A `switch` **statement** with a missing `case` compiles without a diagnostic.
- Do not add a discard arm (`_ => ...`). With a discard arm, the compiler reports no missing case, also when a case is added later.
- A nullable input (`AnimalRecord?`) needs an arm for `null` (warning CS8655).

The compiler knows that nothing is left after the arms for all cases. Code that was written for an abstract union can therefore give new errors and warnings:

- An arm that catches the rest by type after all cases is an error. `AnimalRecord other => ...`, `{ } other => ...` and `not null => ...` are error CS8510, and `case AnimalRecord:` in a `switch` statement is error CS8120. Remove such an arm. A discard arm `_ => ...`, `var other => ...` and `default:` still compile.
- `animal is AnimalRecord.Dog or AnimalRecord.Cat or null` always matches (warning CS8794).
- `animal is not AnimalRecord.Dog and not AnimalRecord.Cat and not null` never matches (warning CS8518).
- In a `switch` statement with a `case` for every case type and `case null`, the code after `default:` is unreachable (warning CS0162).

**Nested unions:**

A nested type with `[RegularUnion]` is closed as well. In a hierarchy such as `ApiResponse > Failure > NotFound | Unauthorized` (see [Nesting unions](Discriminated-Unions-Customization#nesting-unions)), a switch expression over `ApiResponse` can list `NotFound` and `Unauthorized`, or `Failure` as a whole.

An intermediate type without `[RegularUnion]` is not closed, unless you declare it `closed`. Without `closed`, a switch expression over `ApiResponse` needs an arm for the intermediate type. Arms for its subtypes alone give warning CS8509.

A closed intermediate type is a derived type that you declare `closed`, or a derived type with `[RegularUnion]` that is closed and has at least one case. A derived type with `[RegularUnion]` and no case gets no generated code, so it is not closed and keeps TTRESG054 and TTRESG055. A closed intermediate type can have constructors with any accessibility, and it can be a record. The compiler allows the subtypes of a closed type in the same assembly only. An intermediate type that is not closed must have private constructors only (TTRESG054), so its subtypes must be nested in it. A record cannot be such an intermediate type (TTRESG055).

**Multi-target projects:**

In a project with several target frameworks, the union is closed only in the builds that fulfil both conditions. With default settings, a project with `net10.0` and `net11.0` gets an abstract union in the `net10.0` build and a closed union in the `net11.0` build.

- Code that all targets share uses `Switch`/`Map`, or a switch expression with a discard arm such as `_ => throw new InvalidOperationException()`. A switch expression without a discard arm gives warning CS8509 in the builds where the union is abstract.
- To get one form in all targets, set `LangVersion` to 14, so that the union is never closed. Alternatively, set `LangVersion` to 15 and declare `System.Runtime.CompilerServices.IsClosedTypeAttribute` in the project for the targets before .NET 11, so that the union is closed in all targets.
- Do not apply the code fix of TTRESG111 when one target cannot compile `closed`. That target then fails at your declaration with error CS9327 or CS0656. Keep `abstract` and suppress TTRESG111, or remove the modifier.

**Libraries:**

A NuGet package contains one assembly per target framework, and each assembly has its own form of the union. With default settings, the `net10.0` assembly contains an abstract union and the `net11.0` assembly contains a closed union.

- A consumer that compiles as C# 15 and uses the closed assembly gets the errors and warnings above in its own `switch` code. A type of the consumer that derives from the union is error CS9382.
- A consumer that compiles as C# 14 or older keeps working, but the compiler does not check its switch expressions for missing cases.
- The library author decides per union. To keep the form of version 10, keep `abstract` and suppress TTRESG111.

### Cases outside the union type (C# 15)

A closed union does not need nested cases. The compiler allows the direct subtypes of a closed type in the same assembly only, so a case can be declared in another file, in another namespace, or nested in another type. The source generator finds these cases and includes them in `Switch`, `Map`, the conversion operators and the metadata, in the same way as nested cases. A closed union can also have cases outside the union type only.

The rules of this section apply to a closed union only. A union that is not closed still needs nested cases. See [Closed hierarchies (C# 15)](#closed-hierarchies-c-15) for the conditions of a closed union.

**Positional record union:**

A closed union can have a primary constructor. A positional record is therefore a valid union type, and its cases pass the shared values to the base record:

```csharp
[RegularUnion]
public partial record Shape(string Name);

public sealed record Circle(string Name, double Radius) : Shape(Name);
public sealed record Rectangle(string Name, double Width, double Height) : Shape(Name);

Shape shape = new Circle("Wheel", 0.5);

shape.Switch(
    circle: c => Console.WriteLine($"Circle '{c.Name}' with radius {c.Radius}"),
    rectangle: r => Console.WriteLine($"Rectangle '{r.Name}' with size {r.Width} x {r.Height}")
);
```

**Nested cases and cases outside the union type:**

A union can combine nested cases with cases outside the union type. A case outside the union type can also derive from a closed intermediate type:

```csharp
[RegularUnion]
public partial class Result
{
    public sealed class Success : Result;

    public closed class Failure : Result
    {
        public sealed class Timeout : Failure;
    }
}

// Declared in another file
public sealed class NotFound : Result.Failure;

public static class Errors
{
    public sealed class Unauthorized : Result;
}
```

The source generator creates this `Switch` method (shown without attributes and full type names):

```csharp
public void Switch(
    Action<NotFound> notFound,
    Action<Result.Failure.Timeout> failureTimeout,
    Action<Result.Success> success,
    Action<Errors.Unauthorized> errorsUnauthorized)
```

```csharp
Result result = new NotFound();

result.Switch(
    notFound: _ => Console.WriteLine("Not found"),
    failureTimeout: _ => Console.WriteLine("Timeout"),
    success: _ => Console.WriteLine("Success"),
    errorsUnauthorized: _ => Console.WriteLine("Unauthorized")
);
```

**Order of the cases:**

The source generator builds one list of cases. The nested cases come first. The cases outside the union type follow, sorted ordinally by their fully qualified name, which includes the namespace. The order therefore does not depend on file names or on the order of the files in the project. It changes only when a case is renamed or moves to another namespace or type.

The parameters of `Switch` and `Map` follow from this list. A case on a deeper inheritance level comes before the direct cases of the union. In the example, `NotFound` and `Timeout` derive from `Failure`, so their parameters come before `success` and `errorsUnauthorized`. The arguments of `Switch` and `Map` must be named (TTRESG046), so the order does not affect your calls.

**Parameter names:**

The parameter name of a case is built from the containing types of the case and the name of the case. When the case is nested in the union, the containing types of the union and the union itself are left out. The namespace is never part of the name.

| Case                                           | `Default`         | `Simple`   |
|------------------------------------------------|-------------------|------------|
| `Result.Failure.NotFound`, nested in the union | `failureNotFound` | `notFound` |
| `Errors.NotFound`, nested in an unrelated type | `errorsNotFound`  | `notFound` |
| `NotFound`, not nested in any type             | `notFound`        | `notFound` |
| `B.NotFound` for the union `A.Result`          | `bNotFound`       | `notFound` |

`Default` and `Simple` are the values of `NestedUnionParameterNames` (see [Configuring nested union parameter names](Discriminated-Unions-Customization#configuring-nested-union-parameter-names)). When two cases get the same name in one generated method, the source generator reports error TTRESG089 and generates no code for the union.

**Generated constructor:**

When you declare no constructor, the source generator declares a parameterless constructor. For a union whose cases are all nested, this constructor is `private`. When a closed union has at least one case outside the union type, the constructor is `private protected`, because a case outside the union type cannot call a private constructor. When you declare a constructor yourself, the source generator declares none.

**Limits:**

- A case outside the union type must not be generic (TTRESG053). A class that is nested in a generic type counts as generic.
- A generic union can have nested cases only (TTRESG087).
- A case must not be file-local (TTRESG088). The modifier `file` on the class or on one of its containing types is not allowed, because the generated code cannot name the class.
- A case that is not abstract must not be less accessible than the union (TTRESG056). For a case outside the union type, the analyzer includes the containing types of the case and of the union. For example, an `internal` case of a `public` union and a `public` case in an `internal` type are reported.
- A class outside the union type that is neither sealed nor closed must have private constructors only (TTRESG054). A record outside the union type must be sealed or closed (TTRESG055).
- When a case is generic or file-local, or when TTRESG089 is reported, the union gets no generated code until the error is fixed.
- A class that another source generator emits cannot be a case outside the union type, because a source generator does not see the output of other source generators. When the union has generated code, the analyzer reports such a class with error TTRESG090. Declare the class in your own code.
- In a project with several target frameworks, use cases outside the union type, constructors that are not private, and a primary constructor only when every target can compile `closed`. On a target without this support, the union is not closed, and each of them is an error: CS0122 from the generated private constructor, TTRESG009 for a constructor that is not private, TTRESG043 for a primary constructor, or TTRESG090 for a union with cases outside the union type only. See "Multi-target projects" in [Closed hierarchies (C# 15)](#closed-hierarchies-c-15).

## Pattern Matching with Switch/Map

For a regular union in a project that compiles as C# 14 or older, or without .NET 11, the native `switch` expression of C# does not enforce exhaustive handling of all union cases. Without a default case, the compiler warns that the `switch` is not complete. However, a discard arm `_ => ...` that silences the warning hides bugs when new cases are added later:

```csharp
// Native switch: no compile-time safety when new cases are added
return animal switch
{
    Animal.Dog dog => $"Dog: {dog.Name}",
    Animal.Cat cat => $"Cat: {cat.Name}",
    _ => "Unknown" // Hides unhandled cases: when a new case is added, this arm catches it silently
};
```

For an ad hoc union that is no C# union, a native `switch` over the member types does not compile (error CS8121), because a pattern tests the union instance and not its value.

The generated `Switch` and `Map` methods solve this. They require a handler for every case in the union, so adding a new type produces a **compile-time error** at every call site that hasn't been updated.

A regular union in a project that compiles as C# 15 on .NET 11 is the exception: the source generator declares the union type `closed`, and the compiler checks a `switch` expression over it. `Switch` and `Map` stay the recommended default for such a union as well. See [Closed hierarchies (C# 15)](#closed-hierarchies-c-15) for the differences.

An ad hoc union in a project that compiles as C# 15 is the second exception: it is a C# union, and the compiler checks a `switch` expression over its member types. See [Using an ad hoc union as a C# union](#using-an-ad-hoc-union-as-a-c-union).

**Key Advantages:**

- **Compile-time exhaustiveness**: Forgetting a case is a compile error, not a runtime bug
- **Type safety**: Each handler receives the correctly typed value — no casting needed
- **Readability**: Named parameters clearly express which case is being handled

All `Switch`/`Map` methods are exhaustive by default, ensuring all cases are handled correctly.

Both `Switch` and `Map` come in multiple overloads:

- **`Switch` (void)** accepts an `Action` per member — use it for side effects with no return value.
- **`Switch` (with return value)** accepts a `Func<TResult>` per member — use it to compute and return a result.
- **`Map`** accepts a value of `TResult` per member directly (no lambdas) — a concise shorthand when each member maps to a constant.

> **IDE Tip:** Place the cursor on a `Switch`, `Map`, `SwitchPartially`, or `MapPartially` call and use the light bulb (Quick Actions) to auto-generate all missing arguments with the correct lambda signatures.

Each of the above also has an overload that accepts an additional state parameter, allowing the use of `static` lambdas to avoid closure allocations (see [Performance: Avoiding Closures](#performance-avoiding-closures-with-static-lambdas) below).

**Ad hoc union example:**

```csharp
TextOrNumber union = "Hello, World!";

// With "Action"
union.Switch(@string: s => logger.LogInformation("[Switch] String Action: {Text}", s),
             int32: i => logger.LogInformation("[Switch] Int Action: {Number}", i));

// With "Action". Logger is passed as additional parameter to prevent closures.
union.Switch(logger,
             @string: static (l, s) => l.LogInformation("[Switch] String Action with logger: {Text}", s),
             int32: static (l, i) => l.LogInformation("[Switch] Int Action with logger: {Number}", i));

// With "Func<T>"
var switchResponse = union.Switch(@string: static s => $"[Switch] String Func: {s}",
                                  int32: static i => $"[Switch] Int Func: {i}");

// With "Func<T>" and additional argument to prevent closures.
var switchResponseWithContext = union.Switch(123.45,
                                             @string: static (value, s) => $"[Switch] String Func with value: {value} | {s}",
                                             int32: static (value, i) => $"[Switch] Int Func with value: {value} | {i}");
```

Use `Map` instead of `Switch` to return concrete values directly.

```csharp
var mapResponse = union.Map(@string: "[Map] Mapped string",
                            int32: "[Map] Mapped int");
```

**Regular union example:**

```csharp
Animal animal = new Animal.Dog("Rover");

// With "Action"
animal.Switch(
    dog: d => Console.WriteLine($"Dog: {d.Name}"),
    cat: c => Console.WriteLine($"Cat: {c.Name}"));

// With "Func<T>"
var description = animal.Switch(
    dog: d => $"Dog: {d.Name}",
    cat: c => $"Cat: {c.Name}");

// With "Map"
var label = animal.Map(dog: "Dog", cat: "Cat");
```

### Performance: Avoiding Closures with Static Lambdas

The `Switch` and `Map` methods have overloads that accept an additional state/context parameter, allowing you to use `static` lambdas and avoid closure allocations. This is beneficial in performance-sensitive code paths.

```csharp
ILogger logger = /* ILogger instance */;

opResult.Switch(
    logger, // Pass logger as state
    success: static (log, s) => log.LogInformation("Success: {Value}", s.Value), // Static lambda
    failure: static (log, f) => log.LogError("Failure: {Error}", f.Error)        // Static lambda
);
```

### Troubleshooting: Return Type Inference in Switch

When using `Switch` with a return value, all lambdas must return the same type `TResult`. If they return different-but-compatible types, the compiler cannot infer `TResult` and marks the entire `Switch` call as an error — making it hard to spot which lambda is the problem.

For example, this will **not** compile because `List<int>` and `int[]` are different types, even though both are assignable to `IReadOnlyList<int>`:

```csharp
// ERROR: The entire Switch call is flagged red
IReadOnlyList<int> result = union.Switch(
    @string: static s => new List<int> { s.Length },
    int32: static i => new int[] { i }
);
```

**Fix:** Specify the generic type parameter explicitly. This way, only the lambda with the incompatible return type will be flagged:

```csharp
// OK: Explicit TResult tells the compiler what to expect
IReadOnlyList<int> result = union.Switch<IReadOnlyList<int>>(
    @string: static s => new List<int> { s.Length },
    int32: static i => new int[] { i }
);
```

> **Non-exhaustive overloads for regular unions:** For nested union hierarchies, you can generate `SwitchPartially`/`MapPartially` overloads that handle intermediate union types as a single case using `[UnionSwitchMapOverload]`. See [Customization](Discriminated-Unions-Customization#generating-non-exhaustive-switchmap-overloads) for details.

## C# 15 unions and Thinktecture unions

C# 15 and .NET 11 add two language features for the same problem: the `union` declaration (`public union Pet(Cat, Dog);`) and the modifier `closed` for class hierarchies. The unions of this library stay available on every supported target framework. This section describes how the features relate to each other.

- A C# `union` declaration and an ad hoc union both combine existing types. See [Choosing between a C# union and an ad hoc union](#choosing-between-a-c-union-and-an-ad-hoc-union).
- An ad hoc union is a C# union automatically in a project that compiles as C# 15. See [Using an ad hoc union as a C# union](#using-an-ad-hoc-union-as-a-c-union).
- A regular union is closed automatically. See [Closed hierarchies (C# 15)](#closed-hierarchies-c-15).

### Choosing between a C# union and an ad hoc union

| Topic | C# `union` declaration | Ad hoc union |
|---|---|---|
| Platform | C# 15 and .NET 11 | Every supported target framework and C# version |
| Number of case types | Not limited | 2 to 5 |
| Storage | Always a struct with one `object?` field. A value type is always boxed. | Class, struct or `ref struct`. Typed fields, so a value type is not boxed (unless `UseSingleBackingField` is set). |
| Same type twice, stateless members | Not possible (a duplicate case type is error CS0111) | Supported |
| `==`, `IEquatable<T>`, `ToString` | No `==` (CS0019). `ToString` returns the type name. | Generated |
| `default` | Valid and holds `null`. A `switch` expression without a `null` arm throws `SwitchExpressionException` for it. | Compile error TTRESG047 and an exception at run time, or `DefaultValueHandling = MapToFirstMember` |
| Access to a case | Patterns only. There is no conversion back to a case type. | `IsX`/`AsX` properties and explicit conversion operators |
| Exhaustive matching | `switch` expression, checked by the compiler (warning CS8509) | `Switch`/`Map`. A missing handler is a compile error. |
| System.Text.Json | Built in on .NET 11. The JSON contains the case value without a discriminator, and an ambiguous shape throws `JsonException`. | [Object factory](Discriminated-Unions-Framework-Integration#ad-hoc-union-framework-integration) |
| Newtonsoft.Json, MessagePack | Not supported | Object factory |
| Entity Framework Core | EF Core 11 rejects a property of a union type that has no value converter | Object factory with the value converter of this library (EF Core 9 to 11) |
| ASP.NET Core model binding | Request body only | Object factory. Route and query values are supported as well. |

Rule of thumb:

- Use a C# `union` declaration when the case types are reference types, the project targets .NET 11, and pattern matching and System.Text.Json are all you need.
- Use an ad hoc union when you need value types without boxing, equality, protection against `default`, the same type twice, stateless members, an older target framework, or one of the framework integrations.
- An ad hoc union in a project that compiles as C# 15 is a C# union as well and supports C# patterns, unless its configuration needs `SkipCSharpUnion = true`, for example a repeated member type or some stateless members (see [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086)). The next section lists what this means for your code.

### Using an ad hoc union as a C# union

The generated code of an ad hoc union has the members that the C# compiler requires of a union type: one public constructor per member type and a public property `Value` of type `object`. The source generator adds the attribute `System.Runtime.CompilerServices.UnionAttribute` to the generated part when the project compiles as C# 15 or later and the type `System.Runtime.CompilerServices.UnionAttribute` is available. Both conditions hold for a project that targets `net11.0`. A project that targets `net9.0` or `net10.0` compiles as C# 13 or C# 14 by default, and its unions do not change.

You write no attribute. The compiler treats the type as a union:

```csharp
[AdHocUnion<string, int>]
public partial struct TextOrNumber;

TextOrNumber textOrNumber = 42;

// The compiler checks that the switch expression handles every member type
var description = textOrNumber switch
{
    string text => $"Text: {text}",
    int number => $"Number: {number}"
};

Console.WriteLine(description); // Number: 42

if (textOrNumber is int value)
    Console.WriteLine(value + 1); // 43
```

All generated members stay available: `Switch`/`Map`, `IsX`/`AsX`, the equality members, the conversion operators and the object factory integration. For a C# union, the source generator also adds the members `HasValue` and `TryGetValue`. The C# compiler uses them for patterns (see [Patterns and boxing](#patterns-and-boxing)).

A configuration that does not fit a C# union is error TTRESG086. See [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).

**Opting out:**

Set `SkipCSharpUnion = true` on the union attribute. The type is then no C# union and behaves as in version 10: a pattern tests the union instance, and the source generator adds neither the attribute nor the members `HasValue` and `TryGetValue`.

```csharp
[AdHocUnion<string, int>(SkipCSharpUnion = true)]
public partial struct TextOrNumber;
```

`SkipCSharpUnion` is the only way to opt out. `<NoWarn>`, an `.editorconfig` entry and `#pragma warning disable` have no effect on TTRESG086. Never suppress TTRESG086 with `[SuppressMessage]`: the compiler then writes no new assembly. The light bulb on the union attribute offers the action `Set 'SkipCSharpUnion = true'`.

**Writing the attribute yourself:**

You can still write the attribute on an ad hoc union. The source generator then adds no second attribute. Write it yourself when the union has a member of your own that takes part in the union pattern, for example your own `HasValue` property, your own `TryGetValue` method, or the nested interface `IUnionMembers`. These configurations are warning TTRESG112. Suppress the warning when you want this behavior (see [Configurations with different semantics (TTRESG112)](#configurations-with-different-semantics-ttresg112)). The table in [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086) shows which configurations a written attribute accepts. A written attribute together with `SkipCSharpUnion = true` is error TTRESG085.

```csharp
[AdHocUnion<string, int>]
[System.Runtime.CompilerServices.Union]
public partial struct TextOrNumber;
```

Write the attribute with its namespace. The short form `[Union]` conflicts with the attribute `[Union]` of this library (see [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](#regularunion-adhocunion-and-union)).

**Requirements:**

- C# 15 and the attribute type. .NET 11 contains the attribute type. A project with an older target framework must declare the type `System.Runtime.CompilerServices.UnionAttribute` itself and set `LangVersion` to 15 or later.
- Every project that writes a pattern on the union must compile as C# 15. With C# 14, `is null`, `is not null` and `is string` on such a union are error CS9327. With the .NET 10 SDK the error is CS8652. `union is { }`, `union == null`, `ReferenceEquals(union, null)` and `Switch` compile with C# 14 as well.
- A library whose public ad hoc unions are used by projects that compile as C# 14 or older sets `SkipCSharpUnion = true` on these unions.
- In a project with several target frameworks, only the builds that fulfil both conditions get C# unions. Code that all targets share uses `Switch`/`Map`, `ReferenceEquals(union, null)` or `union is { }`.
- The configuration of the union fits a C# union. See [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).
- Prefer a struct. A C# `union` declaration is always a struct, and the caveats about `null` below concern classes.

**Decision rule:** `Switch` and `Map` stay the recommended default, also for a C# union. A missing handler is a compile error in every project and with every C# version, and `Switch`/`Map` never box. A `switch` expression is a valid alternative when you need patterns or `when` clauses. Consider these limits:

- A missing case is only warning CS8509. Turn it into an error with `<WarningsAsErrors>$(WarningsAsErrors);CS8509</WarningsAsErrors>` in the project file.
- Only a `switch` expression is checked. The compiler does not check a `switch` statement.
- Do not add a discard arm (`_ => ...`), because it hides a member type that is added later.
- A pattern boxes a value type in some cases, for example in a generic union. See [Patterns and boxing](#patterns-and-boxing).
- A union with a nullable member needs a `null` arm (warning CS8655). This applies to a nullable reference type and to a nullable value type such as `int?`. The `null` arm cannot tell which member holds `null`. See [Null cases](#null-cases).
- The default value of a struct union is invalid. Do not use a pattern on it. `union is null` is `true` for the default value, so a `null` arm of a `switch` expression also receives it. Every other pattern that tests the content either does not match or throws `InvalidOperationException`, and it is not defined which of the two happens. The run-time protection against the default value covers `Value`, `AsX`, `Switch` and `Map`. It does not cover patterns. TTRESG047 still reports `default(TextOrNumber)` at compile time.

Setting or removing `SkipCSharpUnion` on a public union changes the meaning of patterns in the code that uses the union. It also adds or removes the public members `HasValue` and `TryGetValue`, which the compiled patterns of other assemblies call. Treat it as a breaking change of a library.

#### Pattern semantics

For an ad hoc union that is no C# union, a pattern tests the union instance. For a C# union, most patterns test the content, which is the value of the current member.

| Pattern | No C# union | C# union |
|---|---|---|
| `union is int`, `union is Cat { Name: "Tom" }` | Never matches a member type. `is` gives warning CS0184, and an arm of a `switch` gives error CS8121. | Tests the content |
| `union is null`, `union is not null` (class) | Tests the reference | Tests the content. `is null` is also `true` when the current member holds `null`. |
| `union is null` (struct) | Error CS0037 | Tests the content |
| `n is null` with `n` of type `TUnion?` (struct) | Tests whether `n` has a value | Also `true` when `n` has a value whose content is `null`. `n == null` and `n.HasValue` test only whether `n` has a value. |
| `union is object` | `true` for every instance | `false` when the content is `null` |
| `union is TUnion x`, `union is not TUnion`, `case TUnion x:`, and `n is TUnion u` with `n` of type `TUnion?` (struct) | Compiles | Error CS8121. Write `union is { } x` or `n is { } u`. |
| `union is { }`, `union is var x` | Tests the union instance | Tests the union instance |
| `object o = union; o is int` | `false` | `false`. A boxed union matches only its own type. |

Consequences for a class union:

- An existing check `union is null` changes its result when a member can hold `null`. To test the reference, write `union is { }`, `union == null` or `ReferenceEquals(union, null)`.
- The generated `==` operator and `Equals` test the reference, also for a C# union.

#### Patterns and boxing

A value of a reference type is never boxed. A value of a value type is boxed when a pattern reads the `Value` property. To avoid this boxing, the source generator adds two members to a C# union. The C# compiler calls them for patterns instead of `Value`:

```csharp
// Generated for TextOrNumber
[EditorBrowsable(EditorBrowsableState.Never)]
public bool HasValue { get; }

[EditorBrowsable(EditorBrowsableState.Never)]
public bool TryGetValue(out string value);

[EditorBrowsable(EditorBrowsableState.Never)]
public bool TryGetValue(out int value);
```

- `HasValue` is `true` when the union holds a value that is not `null`. The compiler reads it for `is null`, `is not null` and `is object`.
- `TryGetValue` returns `true` when the union holds a value of the parameter type that is not `null`. The compiler calls it for a pattern of that type. A member of type `int?` gets `TryGetValue(out int value)`.
- Both members carry `[EditorBrowsable(EditorBrowsableState.Never)]`, because they exist for the compiler.

Not every member type gets a `TryGetValue` method. The table shows when a pattern boxes a value of a value type:

| Union or pattern | Boxing |
|---|---|
| Member types that do not convert to each other, for example `[AdHocUnion<string, int>]` or `[AdHocUnion<int, long, Guid>]` | No |
| Generic union with a member type that is or contains a type parameter, for example `Result<T>` with `[AdHocUnion<TypeParamRef1, string>]` and `int` as `T` | Yes. Such a union gets no `TryGetValue` method, because the type parameter can be every type. |
| Member types that convert to each other by a cast: an interface and a type that implements it (`[AdHocUnion<IFormattable, int>]`), `object`, a base class and a derived class | Yes. These member types get no `TryGetValue` method. Another member type of the same union that is distinct gets one. |
| `int` together with `int?` | Yes |
| Pattern for a type that is not a member type, for example `union is IComparable` | Yes |
| Pattern that needs the value as an object, for example `union is object o` | Yes |
| Union with `UseSingleBackingField = true` | No. The value is boxed once, when the union is created. |

Measured with `[AdHocUnion<int, long>]`: 100,000 matches of the `int` member allocate nothing. Without the two members, the same matches allocate 2.4 MB.

Further rules:

- The two members exist for the compiler. In your own code, use `IsX`/`AsX` or `Switch`/`Map`. `HasValue` and `TryGetValue` describe the value and not the member: when the current member holds `null`, `IsX` is `true`, `HasValue` is `false`, and `TryGetValue` returns `false`.
- When you call `TryGetValue` yourself, write the type of the variable, for example `out int number`. With `out var` the call is ambiguous when the union has more than one `TryGetValue` method (error CS0121).
- A public instance property `HasValue` of type `bool`, or a public instance method `TryGetValue` that is not generic, returns `bool` and has one `out` parameter, is error TTRESG086, unless you write the attribute yourself. The member can be declared by the union or inherited from a base class. With a written attribute, the compiler uses your member for patterns, and the source generator reports warning TTRESG112 (see [Configurations with different semantics (TTRESG112)](#configurations-with-different-semantics-ttresg112)).
- Any other member with the name `HasValue` or `TryGetValue` is allowed. It only stops the generation: the source generator then generates no `HasValue`, or no `TryGetValue` method at all, and the pattern reads `Value`.
- The source generator compares the member types by the conversion rules of C#. Arrays with different element types count as distinct types, although the runtime converts some of them into each other (`int[]` and `uint[]`, an array of an enumeration and the array of its underlying type). A pattern for such an array type matches only a value of the member with that type.

#### Matching by type and matching by member

A C# pattern uses the runtime type of the value. `Switch` and `Map` use the member that the union was created with. The two differ when one member type is convertible to another member type: an interface and a type that implements it, `object`, a base class and a derived class, or a generic union whose type argument equals another member type.

```csharp
// int implements IFormattable
[AdHocUnion<IFormattable, int>]
public partial class FormattableOrNumber;

var union = FormattableOrNumber.CreateIFormattable(5);

var bySwitch = union.Switch(iFormattable: _ => "formattable", int32: _ => "number");

var byPattern = union switch
{
    int => "number",
    IFormattable => "formattable"
};

Console.WriteLine(bySwitch);  // formattable
Console.WriteLine(byPattern); // number
```

Use C# patterns for unions whose member types do not convert to each other, and use `Switch`/`Map` for the others. Member types that convert to each other get no `TryGetValue` method (see [Patterns and boxing](#patterns-and-boxing)), so a pattern on them reads `Value` and keeps matching by the runtime type.

#### Null cases

The table shows what happens when there is no value, or when a member holds `null`. It was measured with `[AdHocUnion<string, int>(T1IsNullableReferenceType = true)]` as a class union and as a struct union.

| Case | `Switch`/`Map` | `switch` expression with a `null` arm | `switch` expression without a `null` arm |
|---|---|---|---|
| Class union, the reference is `null` | `NullReferenceException` | The `null` arm | `SwitchExpressionException` |
| Struct union, default value | `InvalidOperationException` | The `null` arm | `SwitchExpressionException` |
| A member holds `null` (class union and struct union) | The handler of the member, with the argument `null` | The `null` arm | `SwitchExpressionException` |
| `union?.Switch(...) ?? fallback`, class union, the reference is `null` | `fallback` | Not applicable | Not applicable |

- For a class union variable that can be `null`, write `union?.Switch(...) ?? fallback`.
- The handler of a nullable member receives `null` and knows which member holds it. The `null` arm of a `switch` expression does not know the member.

With `DefaultValueHandling = MapToFirstMember`, the default value of a struct union is the first member, and `Switch` calls the handler of T1. When T1 is a struct, a pattern for the type of T1 matches the default value. A union whose T1 is a stateless reference type cannot be a C# union (TTRESG086). It needs `SkipCSharpUnion = true`, and its T1 handler receives `null`. See [Treating the default value as the first member](Discriminated-Unions-Customization#treating-the-default-value-as-the-first-member).

#### Conversions

For a C# union, the compiler adds an implicit conversion from every member type that has a public constructor. This conversion exists also when `ConversionFromValue` is `None` or `Explicit`, and also for an interface member and a type parameter member, for which the library generates no conversion operator. The conversion calls the constructor, so the `Normalize` methods run as usual. When the library generates an implicit conversion operator for a member type, the compiler uses that operator.

The new conversions can change which overload a call uses:

```csharp
[AdHocUnion<IFormattable, string>]
public partial class FormattableOrText;

static void Print(object value) => Console.WriteLine("object");
static void Print(FormattableOrText value) => Console.WriteLine("union");

IFormattable formattable = 5;

Print(formattable); // union
Print(5);           // union
```

For a C# union with an `object` member, a call with such overloads can be ambiguous (error CS0121). For an ad hoc union that is no C# union, both calls use `Print(object)`.

For a member that is a type parameter, the conversion exists only for a C# union. For `[AdHocUnion<TypeParamRef1, string>] public partial struct Result<T>;`, the assignment `Result<int> result = 5;` compiles only when `Result<T>` is a C# union.

When a value converts to two member types, the conversion is ambiguous at the place of use (error CS0457). Examples: a class that implements both interfaces of `[AdHocUnion<IFirst, ISecond>]`, or `Result<int, int>` for `[AdHocUnion<TypeParamRef1, TypeParamRef2>]`. Use the constructor or the factory method there.

See [Migration from v10 to v11](Migration-from-v10-to-v11#ad-hoc-unions-are-c-unions-with-c-15) for an upgrade of existing code.

#### Configurations that do not fit a C# union (TTRESG085, TTRESG086)

Some configurations of an ad hoc union do not fit a C# union. Without a written attribute, the source generator adds no attribute to such a union and reports error TTRESG086 at the name of the type. The message lists every configuration of the type that does not fit. The build fails until you change the configuration or set `SkipCSharpUnion = true`. The code fix of TTRESG086 sets `SkipCSharpUnion = true`, and its "Fix all" action changes all affected unions in one step. The light bulb on the union attribute offers the same action. `<NoWarn>`, an `.editorconfig` entry and `#pragma warning disable` have no effect on TTRESG086. Never suppress TTRESG086 with `[SuppressMessage]`: the compiler then writes no new assembly.

With a written attribute, the analyzer reports error TTRESG085 at the attribute for a configuration that does not compile or that gives wrong results. It accepts the other configurations of the table, and for them the source generator reports warning TTRESG112 (see [Configurations with different semantics (TTRESG112)](#configurations-with-different-semantics-ttresg112)).

| Configuration | Problem | Fix | Without a written attribute | With a written attribute |
|---|---|---|---|---|
| `ConstructorAccessModifier` is not `Public` | A C# union needs public constructors (compiler error CS9385) | Use public constructors | TTRESG086 | TTRESG085 |
| `ValueMemberName` is not `Value` | A C# union needs a public property `Value` of type `object` (compiler error CS9386) | Keep the name `Value` | TTRESG086 | TTRESG085, unless you declare a property `Value` yourself |
| `ValueMemberAccessModifier` is not `Public` | Same as above | Keep the property public | TTRESG086 | TTRESG085 |
| `SingleBackingFieldType` is set | The property `Value` then has the configured type instead of `object` (compiler error CS9386) | Remove `SingleBackingFieldType` | TTRESG086 | TTRESG085 |
| A member type occurs more than once | A duplicated member type has no public constructor. It is not a case type of the C# union, so a `switch` expression over the other member types counts as complete and throws `SwitchExpressionException` for it. | Use distinct member types | TTRESG086 | TTRESG085 |
| A stateless member is a reference type (`TXIsStateless = true`), also a type parameter with a `class` constraint | Its value is always `null`. The pattern for its type never matches, and `is null` matches instead. | Use a struct as the stateless member type | TTRESG086 | TTRESG085. A stateless member type that contains `TypeParamRef1` to `TypeParamRef5` is not checked. |
| `ConversionFromValue` is `None` or `Explicit` | The compiler adds an implicit conversion from every member type, so the setting has no effect | Remove the setting | TTRESG086 | Warning TTRESG112 |
| A public constructor of your own with one parameter that is passed by value, with `in`, or as `params` | The parameter type becomes a case type of the C# union. A `switch` expression over the member types gives warning CS8509 for it. | Add a second parameter, make the constructor `internal`, or use a static factory method | TTRESG086 | Warning TTRESG112 |
| A public instance property `HasValue` of type `bool`, declared or inherited | The compiler reads your property instead of the content, for example for `is null` | Rename the property | TTRESG086 | Warning TTRESG112. The compiler uses your property. |
| A public instance method `bool TryGetValue(out T value)` that is not generic, declared or inherited | The compiler calls your method for patterns | Rename the method | TTRESG086 | Warning TTRESG112. The compiler uses your method. |
| The union implements its public nested interface `IUnionMembers` | The compiler takes the members of the C# union from this interface | Write the attribute yourself and suppress TTRESG112 | TTRESG086 | Warning TTRESG112 |
| A stateless member of type `Nullable<T>`, for example `int?` | Its value is always `null` | Use a struct that is not `Nullable<T>` as the stateless member type | TTRESG086 | Warning TTRESG112 |
| A stateless member that is a type parameter without a `struct` or `class` constraint | Its value is `null` for a reference type argument | Add a `struct` constraint, or make the member stateful | TTRESG086 | Warning TTRESG112 |

With a union member provider, TTRESG112 lists only the provider and the stateless members. TTRESG086 then omits the rows for `ConversionFromValue`, the constructor, `HasValue` and `TryGetValue`.

Every row can also be fixed with `SkipCSharpUnion = true`.

A property `Value` of your own together with `ValueMemberName` works with a written attribute only when `Value` is a public instance property of type `object` or `object?`, for example `public object? Value => RawValue;`. With another type, the compiler reports error CS9386. Set `SkipCSharpUnion = true` in that case.

Only with a written attribute, TTRESG085 does not report these cases:

- The union implements a public nested interface `IUnionMembers` (the union member provider of C#). The compiler then takes the creation methods and `Value` from that interface. The rule for stateless reference types still applies. The case is no TTRESG085, but it is warning TTRESG112 (see [Configurations with different semantics (TTRESG112)](#configurations-with-different-semantics-ttresg112)).
- `ValueMemberName` renames the generated property, and you declare a property `Value` yourself.
- A stateless member type that contains `TypeParamRef1` to `TypeParamRef5` is not checked.

The attribute is supported only on ad hoc unions. On a regular union, a Smart Enum or a Value Object it is error TTRESG085 as well. A regular union in a C# 15 project is closed automatically. See [Closed hierarchies (C# 15)](#closed-hierarchies-c-15).

#### Configurations with different semantics (TTRESG112)

Some configurations compile with a written attribute, but the C# compiler treats the union differently from its generated members. These are the rows of the table in [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086) whose last column is "Warning TTRESG112". For these configurations the source generator reports warning TTRESG112 at the name of the type. The message lists every such configuration of the type.

With a union member provider, TTRESG112 lists only the provider and the stateless members, because the compiler takes all other members from the provider.

When you want the behavior of the C# union, for example with your own `HasValue` property, suppress TTRESG112 on purpose: with `#pragma warning disable TTRESG112`, with `<NoWarn>` in the project file, or with an `.editorconfig` entry. The warning is reported at the name of the type in the declaration that carries the ad hoc union attribute. A `#pragma warning disable TTRESG112` and `#pragma warning restore TTRESG112` pair must therefore surround that declaration, and not another partial declaration of the type. Otherwise change the configuration, or replace the written attribute with `SkipCSharpUnion = true`.

#### Serialization and Entity Framework Core

An ad hoc union is serialized through an [object factory](Discriminated-Unions-Framework-Integration#ad-hoc-union-framework-integration). This does not change for a C# union: when the union has an object factory for System.Text.Json and the Thinktecture JSON converter is in use (the package `Thinktecture.Runtime.Extensions.Json`, or `ThinktectureJsonConverterFactory` in the serializer options), the converter of this library is used and the JSON format stays the same.

Without that converter, System.Text.Json of .NET 11 serializes a C# union on its own. In a project that compiles as C# 15 on .NET 11, an ad hoc union is a C# union by default. For an ad hoc union that is no C# union, a missing converter is visible, because serialization throws `InvalidOperationException`. For a C# union it is silent:

- The JSON contains the value of the member without a discriminator, for example `5` instead of the value of the object factory.
- The `Validate` method of an object factory whose converter is not in use is not called.
- JSON `null` gives the default value of a struct union, which is an invalid instance. Serializing such an instance throws `InvalidOperationException`.
- Two members that are JSON objects are ambiguous and throw `JsonException`. With `JsonSerializerOptions.Web`, which ASP.NET Core uses for request bodies, `int` and `string` are ambiguous as well.

System.Text.Json before .NET 11 has no support for union types.

With `AddThinktectureOpenApiFilters`, Swashbuckle on ASP.NET Core 11 produces the same schema for an ad hoc union that is a C# union as on .NET 9 and .NET 10.

Entity Framework Core 11 rejects a property of a union type that has no value converter ("union types are not supported"). This includes an ad hoc union that is a C# union. With a value converter on the property, EF Core 11 accepts the type, also for a C# union. Without a value converter the model is invalid in both cases, so a C# union does not change what EF Core requires. The value converter of this library meets this requirement: give the union an object factory with `UseWithEntityFramework = true` and register the value converters of the package `Thinktecture.Runtime.Extensions.EntityFrameworkCore11`. See [Framework Integration](Discriminated-Unions-Framework-Integration#entity-framework-core).

### Thinktecture types and union declarations

- A Thinktecture attribute on a `union` declaration is an error ([TTRESG083](Analyzer-Diagnostics#general--shared)). No code is generated for a `union` declaration.
- Smart Enums, Value Objects and unions of this library can be nested in a `partial union` since version 10.7.0. A containing `union` without `partial` is compiler error CS0260, the same as for a containing class. A nested type can be a case type of its container:

  ```csharp
  public partial union ProductIdOrNumber(ProductIdOrNumber.ProductId, int)
  {
      [ValueObject<Guid>]
      public partial struct ProductId;
  }
  ```

- A Thinktecture type can be a case type of a `union` declaration, and a `union` can be a member type of an ad hoc union (`[AdHocUnion<Pet, int>]`).

## `[RegularUnion]`, `[AdHocUnion]` and `[Union]`

Each kind of union has two attribute names:

| Union | Recommended attribute | Other attribute |
|---|---|---|
| Regular union | `[RegularUnion]` | `[Union]` |
| Ad hoc union | `[AdHocUnion<T1, T2>]` (2 to 5 member types) or `[AdHocUnion(typeof(T1), typeof(T2))]` | `[Union<T1, T2>]` (2 to 5 member types) |

Both attributes of a kind have the same settings and generate the same code. `[Union]` and `[Union<T1, T2>]` stay supported and are not obsolete. A type must not carry both attributes of a kind. For a regular union this combination is error TTRESG066, for an ad hoc union it is error TTRESG063.

`[RegularUnion]` and the generic `[AdHocUnion<T1, T2>]` exist since version 10.7.0. With an older version of the library, use `[Union]` and `[Union<T1, T2>]`. There `[AdHocUnion<T1, T2>]` fails with error CS0308 ("The non-generic type 'AdHocUnionAttribute' cannot be used with type arguments"), and `[RegularUnion]` fails with error CS0246.

**Why `[RegularUnion]` and `[AdHocUnion]` are recommended**

.NET 11 adds the attribute `System.Runtime.CompilerServices.UnionAttribute` for the native unions of C# 15. When a project targets .NET 11 and a file imports both `Thinktecture` and `System.Runtime.CompilerServices`, the compiler cannot decide which attribute the non-generic `[Union]` means and reports error CS0104. The error depends on the target framework, not on the language version, so it also appears with `LangVersion` 14. `[RegularUnion]` has no such conflict.

The generic `[Union<T1, T2>]` has no such conflict, because the attribute of .NET has no type parameters. `[AdHocUnion<T1, T2>]` is recommended for two other reasons. Both forms of an ad hoc union share the name `AdHocUnion`. A reader cannot confuse the attribute with the `[Union]` attribute of .NET.

**How to switch to the recommended attributes**

The analyzer reports the suggestion TTRESG1002 for every `[Union]` and every `[Union<T1, T2>]`. The suggestion has the severity Info. Therefore it does not fail a build, also in a project with `TreatWarningsAsErrors`.

Apply the code fix. It replaces the attributes of both kinds in one step.

- In Rider or Visual Studio: place the cursor on the attribute and apply the code fix "Replace with 'AdHocUnion'" or "Replace with 'RegularUnion'" of the suggestion TTRESG1002. The fix can be applied to the document, the project or the whole solution.
- On the command line: `dotnet format analyzers --diagnostics TTRESG1002 --severity info`.

To switch only one kind, or to switch without the code fix, use search and replace. Replace `[Union<` with `[AdHocUnion<`. This replacement is safe, because no other library is known to have a generic `Union` attribute. For `[Union]` and `[Union(` prefer the code fix. A search and replace of these two forms must skip the `[Union(...)]` attribute of MessagePack-CSharp and the `[Union]` attribute of .NET 11.

The code fix keeps the type arguments, the attribute arguments and a qualified name such as `[Thinktecture.Union<string, int>]`. The code fix does not change the following code:

- `typeof(UnionAttribute<,>)` and every other usage of the type outside an attribute list. Replace the type with `AdHocUnionAttribute<,>` by hand.
- An attribute that is used through a using alias of a constructed type, for example `using U = Thinktecture.UnionAttribute<string, int>;`.
- The indentation of attribute arguments that continue on the following lines. The new name is 5 characters longer, so these lines start 5 columns left of the first argument.

Code that looks for an attribute by reflection, for example `type.GetCustomAttribute<UnionAttribute>()` or `typeof(UnionAttribute<,>)`, must look for `RegularUnionAttribute` or `AdHocUnionAttribute<,>` after the switch.

**How to keep `[Union]` and `[Union<T1, T2>]`**

To hide the suggestion TTRESG1002, disable it, for example with `dotnet_diagnostic.TTRESG1002.severity = none` in `.editorconfig`. See [Suppressing Diagnostics](Analyzer-Diagnostics#suppressing-diagnostics).

In a file with error CS0104 the compiler cannot bind the non-generic `[Union]`. Therefore the analyzer does not report TTRESG1002 for this attribute, and no code fix is offered. Use one of these fixes:

```csharp
// 1. Alias in the file
using UnionAttribute = Thinktecture.UnionAttribute;

// 2. Alias for the whole project (in one file of the project)
global using UnionAttribute = Thinktecture.UnionAttribute;

// 3. Full name at the declaration
[Thinktecture.Union]
public abstract partial record OrderState
{
    // ...
}
```

Alternatively, replace `[Union]` with `[RegularUnion]` by hand. The generic `[Union<T1, T2>]` is not ambiguous.

## Further Topics

* **[Customization](Discriminated-Unions-Customization)** — Property naming, conversion operators, constructors, nullable types, memory optimization, partial matching, equality, nested parameter names, nesting unions
* **[Framework Integration](Discriminated-Unions-Framework-Integration)** — JSON serialization, ASP.NET Core model binding, Entity Framework Core
* **[Object Factories](Object-Factories)** — Custom serialization, zero-allocation JSON, `ObjectFactoryAttribute<T>` configuration
* **[Source Generator Configuration](Source-Generator-Configuration)** — Logging, JetBrains annotations

## Real-world use cases and ideas

Discriminated unions are particularly valuable in Domain-Driven Design (DDD) for modeling alternatives within a domain. They enforce invariants at the type level, express ubiquitous language directly in code, and make the different states or variations of a concept explicit. Each case can carry its own specific data and validation rules, preventing invalid states by construction rather than by runtime checks.

Here are some examples I used in the past to show the developers the benefits of discriminated unions.

### API Response Handling in Controllers

Ad hoc unions are well-suited for API response handling where the response types already exist and don't share a common class hierarchy:

```csharp
// Existing response types
public record ProductDto(int Id, string Name, decimal Price);
public record ApiError(int StatusCode, string Message);
public record ValidationFailure(string Field, string Message);

// Ad hoc union combining the possible response types
[AdHocUnion<ProductDto, ApiError, List<ValidationFailure>>]
public partial class GetProductResponse;
```

A Web API controller can use `Switch` to transform the union into an `IActionResult`:

```csharp
public IActionResult HandleApiResponse(int productId)
{
    GetProductResponse response = GetProductById(productId);

    // Use Switch to convert the union into an IActionResult
    return response.Switch<IActionResult>(
        productDto: product => Ok(product), // HTTP 200 OK with product data
        apiError: error => StatusCode(error.StatusCode, error.Message), // HTTP 404 or 500
        listOfValidationFailure: errors => BadRequest(errors) // HTTP 400 Bad Request
    );
}
```

### Order State Management with Transitions

Regular unions model order lifecycle states where each state carries specific data. The `Switch` method ensures all states are handled at compile time:

```csharp
[RegularUnion]
public partial record OrderState
{
    public sealed record New(string CreatedBy) : OrderState;
    public sealed record Processing(DateTime StartedAt, string ProcessedBy) : OrderState;
    public sealed record Shipped(DateTime ShippedAt, string TrackingNumber, string Carrier) : OrderState;
    public sealed record Cancelled(DateTime CancelledAt, string Reason, decimal? CancellationFee) : OrderState;
}
```

The `Order` class manages state transitions using `Switch`:

```csharp
public record UserPermissions(bool CanShipOrder);

public class Order
{
   private readonly List<OrderState> _states;

   public int Id { get; }
   public OrderState CurrentState => _states[^1]; // Get the last state in the list

   public Order(int id, string createdBy)
   {
      Id = id;
      _states = [new OrderState.New(createdBy)]; // Initial state
   }

   // Method for state transition
   public bool Ship(string trackingNumber, string carrier, UserPermissions userPermissions)
   {
      // Use Switch to determine the outcome
      return CurrentState.Switch(
         processing: _ =>
         {
            // Check permission
            if (!userPermissions.CanShipOrder)
               return false; // User does not have permission to ship this order

            // Change state
            _states.Add(new OrderState.Shipped(DateTime.UtcNow, trackingNumber, carrier));
            return true;
         },
         @new: static _ => false,       // Order must be processed before shipping
         shipped: static _ => false,    // Order has already been shipped
         cancelled: static _ => false); // Cannot ship a cancelled order
   }

   // Gets summary string
   public string GetStatusSummary()
   {
      return CurrentState.Switch(
         @new: static state => $"Order created by {state.CreatedBy}.",
         processing: static state => $"Order processing since {state.StartedAt}.",
         shipped: static state => $"Order shipped on {state.ShippedAt} via {state.Carrier}.",
         cancelled: static state => $"Order cancelled on {state.CancelledAt}: {state.Reason}"
      );
   }
}
```

### Smart Enum + Union Integration (MessageProcessorType)

Different message types (email, SMS, etc.) need different processing logic but should return a uniform result. Here, each `MessageProcessorType` item holds its own processing delegate (see [Smart Enums — Custom methods](Smart-Enums#custom-methods)), and `ProcessingResult` is a union of `Success` and `Failure`.

```csharp
[RegularUnion]
public partial record ProcessingResult
{
    public sealed record Success(string TransactionId, DateTime Timestamp) : ProcessingResult;
    public sealed record Failure(string ErrorMessage) : ProcessingResult;
}

[SmartEnum<string>]
public partial class MessageProcessorType
{
    public static readonly MessageProcessorType Email = new("EMAIL", ProcessEmail);
    public static readonly MessageProcessorType Sms = new("SMS", ProcessSms);

    [UseDelegateFromConstructor]
    public partial ProcessingResult Process(string message); // Returns a discriminated union

    // Dummy processing logic
    private static ProcessingResult ProcessEmail(string message)
    {
        if (ContainsInvalidCharacter(message))
            return "Email processing failed."; // Failure

        return new ProcessingResult.Success("123", DateTime.UtcNow); // Success
    }

    private static ProcessingResult ProcessSms(string message)
    {
        return new ProcessingResult.Success("123", DateTime.UtcNow); // Success
    }
}
```

Notice that `ProcessEmail` returns a `string` for the failure case — the implicit conversion operator (generated by the union) converts it to `ProcessingResult.Failure` automatically. Each processor item is self-contained: adding a new processor type (e.g., `PushNotification`) is a single field declaration with its own delegate, and the `Switch` on the result ensures all callers handle both outcomes.

Usage:

```csharp
var processorType = MessageProcessorType.Email;

ProcessingResult result = processorType.Process("Your order shipped!");

// Handle result — compile-time exhaustive
result.Switch(
    success: success => Handle(success.TransactionId, success.Timestamp),
    failure: failure => Handle(failure.ErrorMessage)
);
```

### Partially Known Date

Some use-cases need to handle dates with varying levels of precision.
For example, historical dates might only be known by year ("born in 1980") or by year and month ("occurred in June 1995").
The `PartiallyKnownDate` discriminated union provides an elegant solution to this problem.

```csharp
[RegularUnion]
public partial record PartiallyKnownDate
{
   public int Year { get; }

   private PartiallyKnownDate(int year)
   {
      Year = year;
   }

   public sealed record YearOnly(int Year) : PartiallyKnownDate(Year);

   public sealed record YearMonth(int Year, int Month) : PartiallyKnownDate(Year);

   public sealed record Date(int Year, int Month, int Day) : PartiallyKnownDate(Year);

   public static implicit operator PartiallyKnownDate(DateOnly dateOnly) =>
      new Date(dateOnly.Year, dateOnly.Month, dateOnly.Day);

   public static implicit operator PartiallyKnownDate?(DateOnly? dateOnly) =>
      dateOnly is null ? null : dateOnly.Value;
}
```

Usage:

```csharp
// Date with only year known
var historicalEvent = new PartiallyKnownDate.YearOnly(2000);

// Date with year and month known
var approximateBirthdate = new PartiallyKnownDate.YearMonth(1980, 6);

// Fully known date
var preciseDate = new PartiallyKnownDate.Date(2024, 12, 31);

// Implicit conversion from DateOnly to PartiallyKnownDate
PartiallyKnownDate fullDate = new DateOnly(2024, 3, 15);  // Date(2024, 3, 15)

static string FormatDate(PartiallyKnownDate date)
{
   return date.Switch(
      yearOnly: y => y.Year.ToString(),
      yearMonth: ym => $"{ym.Year}-{ym.Month:D2}",
      date: ymd => $"{ymd.Year}-{ymd.Month:D2}-{ymd.Day:D2}"
   );
}

Console.WriteLine($"Historical event: {FormatDate(historicalEvent)}");              // "2000"
Console.WriteLine($"Approximate birthdate: {FormatDate(approximateBirthdate)}");    // "1980-06"
Console.WriteLine($"Precise date: {FormatDate(preciseDate)}");                      // "2024-12-31"
```

### Jurisdiction

This example demonstrates combining discriminated unions with [value objects](Value-Objects) and [smart enums](Smart-Enums) — the union represents the *type* of jurisdiction, value objects represent the *value and rules* of each type, and a smart enum models a fixed set of known continents. Jurisdictions can be a country, a federal state, a district, or a continent. Each case enforces its own invariants (ISO code length, non-empty district name), and the "Unknown" state is modeled explicitly within the union rather than relying on null.

```csharp
[RegularUnion]
public partial class Jurisdiction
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
   /// The complex type adds appropriate equality comparison(i.e. it checks for type only).
   /// </summary>
   [ComplexValueObject(SkipFactoryMethods = true)]
   public partial class Unknown : Jurisdiction
   {
      public static readonly Unknown Instance = new();
   }

   /// <summary>
   /// Continent as a Smart Enum — demonstrates combining Smart Enums with unions.
   /// </summary>
   [SmartEnum<string>]
   public partial class Continent : Jurisdiction
   {
      public static readonly Continent Africa = new("Africa");
      public static readonly Continent Antarctica = new("Antarctica");
      public static readonly Continent Asia = new("Asia");
      public static readonly Continent Australia = new("Australia");
      public static readonly Continent Europe = new("Europe");
      public static readonly Continent NorthAmerica = new("North America");
      public static readonly Continent SouthAmerica = new("South America");
   }
}
```

Usage:

```csharp
// Creating different jurisdictions
var district = Jurisdiction.District.Create("District 42");
var country = Jurisdiction.Country.Create("DE");
var europe = Jurisdiction.Continent.Europe;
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
   var invalidJuristiction = Jurisdiction.Country.Create("DEU"); // Throws ValidationException
}
catch (ValidationException ex)
{
   Console.WriteLine(ex.Message); // "ISO code must be exactly 2 characters long."
}

var description = district.Switch(
   country: c => $"Country: {c}",
   federalState: s => $"Federal state: {s}",
   district: d => $"District: {d}",
   continent: c => $"Continent: {c}",
   unknown: _ => "Unknown"
);

Console.WriteLine(description);
```

If the `Jurisdiction` must be serialized as JSON then it requires a custom JSON converter.
The converter needs to know the type of the object to be serialized. This can be achieved by using a [Smart Enum as a discriminator (JurisdictionJsonConverter)](./Smart-Enums#discriminator-in-a-json-converter).
