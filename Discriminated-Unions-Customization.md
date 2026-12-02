Discriminated unions are highly customizable. This page covers all customization options for both ad hoc and regular unions.

* [Ad Hoc Union Customization](#ad-hoc-union-customization)
    * [Renaming of properties](#renaming-of-properties)
    * [Default string comparison](#default-string-comparison)
    * [Skip implementation of ToString](#skip-implementation-of-tostring)
    * [C# union (C# 15)](#c-union-c-15)
    * [Constructor access modifier](#constructor-access-modifier)
    * [Value property access modifier](#value-property-access-modifier)
    * [Value property name](#value-property-name)
    * [Customizing conversion operators](#customizing-conversion-operators)
    * [Normalizing member values](#normalizing-member-values)
    * [Definition of nullable reference types](#definition-of-nullable-reference-types)
    * [Single backing field](#single-backing-field)
    * [Typed single backing field](#typed-single-backing-field)
    * [Stateless types for memory optimization](#stateless-types-for-memory-optimization)
    * [Pattern matching with partial coverage](#pattern-matching-with-partial-coverage)
    * [Factory method generation](#factory-method-generation)
    * [Skipping equality comparison](#skipping-equality-comparison)
* [Regular Union Customization](#regular-union-customization)
    * [Nesting unions](#nesting-unions)
    * [Generating non-exhaustive Switch/Map overloads](#generating-non-exhaustive-switchmap-overloads)
    * [Configuring nested union parameter names](#configuring-nested-union-parameter-names)
* [Setting Dependencies](#setting-dependencies)

## Ad Hoc Union Customization

Both forms of the attribute, `[AdHocUnion<T1, T2>]` (member types as type arguments) and `[AdHocUnion(typeof(T1), typeof(T2))]` (member types as constructor arguments), support the same customization options. These options also apply to [generic ad hoc unions](Discriminated-Unions#generic-ad-hoc-unions) that use `TypeParamRef` placeholders.

The samples of this page use `[AdHocUnion<T1, T2>]`, which exists since version 10.7.0. With an older version of the library, write `[Union<T1, T2>]` instead. See [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](Discriminated-Unions#regularunion-adhocunion-and-union).

### Renaming of properties

Use `T1Name`/`T2Name`/../`T5Name` to create more meaningful property names:

```csharp
// Generic approach
[AdHocUnion<string, int>(T1Name = "Text", T2Name = "Number")]
public partial class TextOrNumber;

// Non-generic approach
[AdHocUnion(typeof(string), typeof(int), T1Name = "Text", T2Name = "Number")]
public partial class TextOrNumber;

// Properties use the custom names
bool isText = union.IsText;
bool isNumber = union.IsNumber;
string text = union.AsText;
int number = union.AsNumber;
```

### Default string comparison

Configure string comparison behavior:

```csharp
[AdHocUnion<string, int>(DefaultStringComparison = StringComparison.Ordinal)]
public partial class TextOrNumber;
```

### Skip implementation of ToString

Disable ToString generation:

```csharp
[AdHocUnion<string, int>(SkipToString = true)]
public partial class TextOrNumber;
```

### C# union (C# 15)

The source generator makes an ad hoc union a C# union when the project compiles as C# 15 or later and the type `System.Runtime.CompilerServices.UnionAttribute` is available. Both conditions hold for a project that targets `net11.0`. Set `SkipCSharpUnion = true` to keep the type as in version 10:

```csharp
[AdHocUnion<string, int>(SkipCSharpUnion = true)]
public partial class TextOrNumber;
```

With `SkipCSharpUnion = true` the type is no C# union. A pattern tests the union instance and not its content, and the members `HasValue` and `TryGetValue` are not generated. Use the setting in these cases:

- The configuration of the union does not fit a C# union, and the source generator reports error TTRESG086. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).
- The union is part of a library whose users compile with C# 14 or older.
- Your code needs the meaning that `is null` had in version 10.

Changing the setting on a public type is a breaking change. See [Using an ad hoc union as a C# union](Discriminated-Unions#using-an-ad-hoc-union-as-a-c-union).

### Constructor access modifier

Control constructor accessibility:

> This feature is useful in conjunction with `ConversionFromValue = ConversionOperatorsGeneration.None` for creation of unions with additional properties. See the [TextOrNumberExtended example](#customizing-conversion-operators) below.

```csharp
[AdHocUnion<string, int>(
    ConstructorAccessModifier = UnionConstructorAccessModifier.Private,
    SkipCSharpUnion = true)]
public partial class TextOrNumber;
```

In a project that compiles as C# 15, this configuration needs `SkipCSharpUnion = true`, because it does not fit a C# union. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).

Available values for `UnionConstructorAccessModifier`:

- `Private` -- constructor is private (useful when providing custom factory methods)
- `Internal` -- constructor is internal (accessible within the same assembly)
- `Public` -- constructor is public (the default)

### Value property access modifier

An ad-hoc union generates a `Value` property that returns the currently held member value (typed as `object`, or as the base type when you set a [typed single backing field](#typed-single-backing-field)). By default this property is `public`. Use `ValueMemberAccessModifier` to change its accessibility, for example to hide the raw value from consumers and expose the members only through `IsText`/`AsText`, `Switch`, and `Map`:

```csharp
[AdHocUnion<string, int>(
    ValueMemberAccessModifier = AccessModifier.Private,
    SkipCSharpUnion = true)]
public partial class TextOrNumber;
```

In a project that compiles as C# 15, this configuration needs `SkipCSharpUnion = true`, because it does not fit a C# union. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).

The property is only hidden from outside callers. The generated code still reads `Value` internally, for example in the runtime metadata used by serializers and in the default callback of `SwitchPartially`/`MapPartially`. Serialization therefore keeps working even when `Value` is not public, because the serializers use that internal metadata rather than the property itself.

`AccessModifier` supports `Private`, `Protected`, `Internal`, `Public`, `PrivateProtected`, and `ProtectedInternal`.

### Value property name

By default the generated raw-value property is named `Value`. Use `ValueMemberName` to rename it. This frees the `Value` identifier so you can hand-write your own `Value` property, possibly of a different type, in the partial part of the union:

```csharp
[AdHocUnion<string, int>(ValueMemberName = "RawValue", SkipCSharpUnion = true)]
public partial class TextOrNumber
{
   // Your own Value property, exposing a different type than the raw object value.
   public string Value => RawValue?.ToString() ?? string.Empty;
}
```

In a project that compiles as C# 15, this configuration needs `SkipCSharpUnion = true`, because it does not fit a C# union. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).

The generator now emits the raw accessor as `RawValue` instead of `Value`, so the two properties no longer collide. All generated internal references follow the rename: the runtime metadata used by serializers and the default callback of `SwitchPartially`/`MapPartially` read `RawValue`. Serialization therefore keeps working, because the serializers use that metadata rather than a fixed property name.

The name is emitted as-is. An invalid identifier or a name that collides with another member surfaces as a normal C# compiler error in your build, which is the same behavior as `KeyMemberName`.

### Customizing conversion operators

The generation of conversion operators (implicit/explicit casts) between member types and the union type can be customized using `ConversionFromValue` and `ConversionToValue`.

`ConversionFromValue` controls conversions FROM member values TO the union type. Default is `ConversionOperatorsGeneration.Implicit`. For a C# union, the compiler adds an implicit conversion from every member type, so `None` and `Explicit` need `SkipCSharpUnion = true` in a project that compiles as C# 15. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086). With a written `[System.Runtime.CompilerServices.Union]`, `None` and `Explicit` do not restrict the conversion and are warning TTRESG112.

`ConversionToValue` controls conversions FROM the union type TO the member value type. Default is `ConversionOperatorsGeneration.Explicit`.

The `ConversionOperatorsGeneration` enum has the following values:

- `None` -- no conversion operators are generated
- `Implicit` -- implicit cast operators are generated
- `Explicit` -- explicit cast operators are generated

> **Note:** C# does not allow user-defined conversion operators from `object` or interface types. If a member type is `object` or an interface, no conversion operator is generated regardless of these settings — use the constructor instead. Conversion operators are also not generated for type parameter members and duplicate member types; for type parameters see [Conversion operators for type parameter members](#conversion-operators-for-type-parameter-members).

Disable all inbound conversions:

```csharp
[AdHocUnion<string, int>(
    ConversionFromValue = ConversionOperatorsGeneration.None,
    ConstructorAccessModifier = UnionConstructorAccessModifier.Private,
    SkipCSharpUnion = true)]
public partial class TextOrNumberExtended
{
    public required string AdditionalProperty { get; init; }

    public TextOrNumberExtended(string text, string additionalProperty)
        : this(text)
    {
        AdditionalProperty = additionalProperty;
    }

    public TextOrNumberExtended(int number, string additionalProperty)
        : this(number)
    {
        AdditionalProperty = additionalProperty;
    }
}
```

### Conversion operators for type parameter members

For members that are type parameters of a [generic union](Discriminated-Unions#generic-ad-hoc-unions) (`TypeParamRef1`–`TypeParamRef5`), the source generator creates factory methods instead of conversion operators. C# allows the declaration of such operators, but their behavior depends on the actual type argument, which is unknown at generation time:

- If the type parameter is instantiated with the type of another member (for example `Result<string>` for `[AdHocUnion<TypeParamRef1, string>]`), every use of the conversion fails with `CS0457` (ambiguous user-defined conversion). The type itself stays valid, and the factory methods keep working; only the conversion becomes unusable.
- If the type parameter is instantiated with an interface, the conversion from a variable typed as that interface fails with `CS0029`, as if the operator did not exist, because C# never applies a user-defined conversion whose source or target type is an interface. A conversion from a concrete class that implements the interface still works.
- If the type parameter is instantiated with `object`, the conversion from the union to `object` bypasses the operator: `(object)union` returns the boxed union instead of the member value. In addition, an assignment like `Result<object> r = "text"` picks the operator with the most specific parameter type, so the value lands in the `string` member, not in the `T` member.

Because these problems appear only for specific instantiations, the generator does not create the operators. If you control the instantiations of your union and none of them run into the cases above, you can declare the operator yourself in the partial type. Delegate to the generated factory method so that null checks and [normalization](#normalizing-member-values) are applied:

```csharp
[AdHocUnion<TypeParamRef1, string>]
public partial struct Result<T>
{
    public static implicit operator Result<T>(T value)
    {
        return CreateT(value);
    }
}

// Usage
Result<int> success = 42;               // hand-written operator
Result<int> error = "Something failed"; // generated operator for the concrete member
```

### Normalizing member values

For each non-stateless member of an ad hoc union, the source generator emits a `static partial` method that lets you transform a value before it is stored. This is useful for trimming strings, lowercasing identifiers, replacing `null` with a default, or any other normalization that should be applied consistently — regardless of whether the union is constructed directly, via implicit conversion, deserialized from JSON, materialized by EF Core, or model-bound from an HTTP request.

**Signature:**

```csharp
static partial void Normalize{MemberName}(ref TMember value);
```

- `{MemberName}` matches the name used by `Create{MemberName}`, `As{MemberName}`, and `Is{MemberName}` (defaults to the type-based name, or the value of `T1Name`/`T2Name`/.../`T5Name` if set).
- The parameter is passed by `ref` so the implementation can replace the value in place.
- Implementing the method is optional. If you don't implement it, the C# compiler erases the call entirely — there is no runtime cost.

**Example — trim and lowercase a string member:**

```csharp
[AdHocUnion<string, int>(T1Name = "Text", T2Name = "Number")]
public partial class TextOrNumber
{
   static partial void NormalizeText(ref string value)
   {
      value = value?.Trim().ToLowerInvariant() ?? string.Empty;
   }
}

TextOrNumber union = "  HELLO  ";
Console.WriteLine(union.AsText);      // "hello"
Console.WriteLine(union.ToString());  // "hello"
```

Because normalization runs before the backing field is written, every observer — equality (`==`, `Equals`, `GetHashCode`), `ToString`, `Switch`/`Map`, the `Value` property, and all serialization round-trips — sees the normalized value.

**Where the hook fires:**

- For a typical member, the call is emitted as the first statement of the generated public constructor. Implicit/explicit conversion operators delegate to that constructor, so they also trigger normalization.
- For members that share their type with another member (the second and later occurrences of a duplicate type), the public constructor is replaced by a `Create{MemberName}` factory method, and the call is emitted there instead.
- All framework integrations (System.Text.Json, MessagePack, Newtonsoft.Json, EF Core, ASP.NET Core model binding) route deserialization through your `Validate` method, which constructs the union via the constructor or factory — so the hook fires automatically on every read path.

### Definition of nullable reference types

Enable nullable reference types with `T1IsNullableReferenceType`:

```csharp
// Generic approach
[AdHocUnion<string, int>(T1IsNullableReferenceType = true)]
public partial class TextOrNumber;

// Non-generic approach
[AdHocUnion(typeof(string), typeof(int), T1IsNullableReferenceType = true)]
public partial class TextOrNumber;

// Now string is treated as nullable
TextOrNumber union = (string?)null;
string? text = union.AsString; // Type is string?
```

### Single backing field

The generator automatically optimizes how backing fields are laid out depending on the member types:

**Separate fields (default):** When a union has only one reference type (or none), each member type gets its own strongly-typed backing field. No casting is needed at runtime.

```csharp
[AdHocUnion<string, int>]
public partial class TextOrNumber;
// Generated fields: string _string; int _int32;
```

**Shared reference field (automatic):** When a union has two or more reference types, the generator automatically combines them into a single `object?` field. Value types still keep their own typed fields, so no boxing occurs.

```csharp
[AdHocUnion<string, int, Exception>]
public partial class MyUnion;
// Generated fields: object? _obj; int _int32;
// string and Exception share _obj; int keeps its own field
```

> **Note:** When all members are reference types, they all use `_obj`, and the generated `Value` property returns `_obj` directly. As soon as one member keeps its own typed field, as `int` does above, `Value` selects the field by discriminator. This changes only the generated code, not the behaviour.

**`UseSingleBackingField = true`:** Forces all types — including value types — into a single `object?` field. This minimizes field count but causes boxing for value types.

```csharp
[AdHocUnion<string, int, bool>(UseSingleBackingField = true)]
public partial class MyUnion;
// Generated fields: object? _obj;
```

> **Note:** Because reference types are already merged automatically when there are two or more, `UseSingleBackingField` mainly affects value types — it forces them into the shared field as well, at the cost of boxing.

### Typed single backing field

When all union members share a common base class or interface, you can type the single backing field — and therefore the `Value` property — as that base type via `SingleBackingFieldType`. This eliminates the `Switch`/`Map` boilerplate for accessing properties that all members expose.

A C# union needs a property `Value` of type `object`. Therefore the examples of this section set `SkipCSharpUnion = true`, which a project that compiles as C# 15 needs. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).

```csharp
public interface IShape
{
    double Area { get; }
}

public sealed class Circle(double radius) : IShape
{
    public double Radius { get; } = radius;
    public double Area => Math.PI * Radius * Radius;
}

public sealed class Rectangle(double width, double height) : IShape
{
    public double Width { get; } = width;
    public double Height { get; } = height;
    public double Area => Width * Height;
}

[AdHocUnion<Circle, Rectangle>(SingleBackingFieldType = typeof(IShape), SkipCSharpUnion = true)]
public partial class Shape;

// Direct typed access — no Switch/Map needed for shared members
Shape shape = new Circle(5);
double area = shape.Value.Area; // Value is typed as IShape, not object

// Discriminator-based access still works as before
if (shape.IsCircle)
    Console.WriteLine(shape.AsCircle.Radius);

// Switch/Map remain available for member-specific access
shape.Switch(
    circle: c => Console.WriteLine($"Circle: r={c.Radius}, area={c.Area}"),
    rectangle: r => Console.WriteLine($"Rectangle: {r.Width}x{r.Height}, area={r.Area}"));
```

**Generated layout:**

```csharp
private readonly IShape _obj;
public IShape Value => _obj;
```

**Cascade:** Setting `SingleBackingFieldType` implies `UseSingleBackingField = true` — you do not need to set both. Setting `UseSingleBackingField = false` together with `SingleBackingFieldType` produces diagnostic `TTRESG075`.

**Normalization:** `SingleBackingFieldType = typeof(object)` behaves identically to setting `UseSingleBackingField = true` alone. This is convenient when migrating between the two settings.

**Value-type members:** Value-type members are boxed into the typed field, just like with the untyped single backing field:

```csharp
[AdHocUnion<int, double>(SingleBackingFieldType = typeof(IComparable), SkipCSharpUnion = true)]
public partial struct NumberUnion;

NumberUnion union = 42;
IComparable value = union.Value; // boxed int
```

**Struct unions and `default`:** For a `partial struct` union, accessing `Value` on `default(TUnion)` throws `InvalidOperationException` — the same contract as `AsTx`, `Switch`, and `Map`. The discriminator is checked on every access; an uninitialized union never silently returns `null` or a default backing-field value.

**Generic unions:** Use `TypeParamRef1`–`TypeParamRef5` placeholders inside `SingleBackingFieldType` for generic unions:

```csharp
public interface IContainer<T>
{
    T Value { get; }
}

[AdHocUnion<Plain<TypeParamRef1>, Tagged<TypeParamRef1>>(
    SingleBackingFieldType = typeof(IContainer<TypeParamRef1>),
    SkipCSharpUnion = true)]
public partial class Container<T>;
```

The placeholder is resolved to the union's own type parameter at generation time.

> **Caveat — custom conversion operators:** The C# compiler verifies that every member type is assignable to `SingleBackingFieldType` (via inheritance, interface implementation, or a user-defined conversion operator). The generator does not pre-validate this — it relies on the compiler. However, if a member type uses a wrapping `implicit operator TBackingField(TMember)` rather than inheritance, the round-trip via `AsTx` will fail at runtime because the reverse cast `(TMember)_obj` cannot unwrap. **Prefer inheritance-based bases (interfaces or abstract classes) over user-defined conversion operators** for `SingleBackingFieldType`.

### Stateless types for memory optimization

Stateless types are union member types that represent states or sentinels without carrying meaningful instance data. When a type is marked as stateless, the union stores only the discriminator index rather than allocating storage for the instance itself.

**Memory benefits:**

- No backing field allocated for stateless type members
- Reduced memory footprint, especially beneficial for unions with multiple "state" types
- Lower GC pressure due to fewer heap allocations

**Usage:**

```csharp
// Generic approach
[AdHocUnion<EmptyState, string, int>(T1IsStateless = true)]
public partial struct DataOrEmpty;

public readonly record struct EmptyState;  // Carries no data, just represents "empty" state

// Non-generic approach
[AdHocUnion(typeof(EmptyState), typeof(string), T1IsStateless = true)]
public partial struct DataOrEmpty;

// Usage
DataOrEmpty empty = new EmptyState();  // Memory efficient: only stores index
DataOrEmpty withData = "hello";

// Accessors return default(T) for stateless types
EmptyState emptyInstance = empty.AsEmptyState;  // Returns default(EmptyState)
```

**Real-world example: API Response with stateless states**

```csharp
[AdHocUnion<SuccessResponse, NotFoundError, UnauthorizedError>(
    T1Name = "Success",
    T2Name = "NotFound", T2IsStateless = true,
    T3Name = "Unauthorized", T3IsStateless = true)]
public partial class ApiResponse
{
    public class SuccessResponse
    {
        public required string Data { get; init; }
    }

    public readonly record struct NotFoundError;  // Stateless: presence of this type IS the information
    public readonly record struct UnauthorizedError;  // Stateless: presence of this type IS the information
}

// Memory efficient: NotFound and Unauthorized don't allocate backing fields
ApiResponse response = new ApiResponse.NotFoundError();

response.Switch(
    success: s => Console.WriteLine($"Data: {s.Data}"),
    notFound: _ => Console.WriteLine("Resource not found"),
    unauthorized: _ => Console.WriteLine("Not authorized")
);
```

**When to use stateless types:**

- Empty state structs or classes that represent "none," "empty," "unknown," etc.
- Error types that need no additional information beyond their presence
- State machine states that carry no payload
- Sentinel types in unions where the type discriminator itself conveys all necessary information

**Why prefer structs for stateless types:**

While reference types can also be marked as stateless, **using `readonly struct` types is strongly recommended** for stateless members. The key advantage is **usability**, not memory:

- **Avoid null-handling complexity**: `default(MyStruct)` is a valid value, whereas `default(MyClass)` is `null`, requiring null checks
- Simpler code: No need to handle nullable reference types or worry about null dereference
- **C# union**: A stateless member of a reference type, of a `Nullable<T>` type, or of a type parameter without a `struct` constraint does not fit a C# union. In a project that compiles as C# 15, such a union needs `SkipCSharpUnion = true`. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086).

**Important notes:**

- Stateless types automatically set `TXIsNullableReferenceType = true` for reference types (since `default(T)` for reference types is `null`)
- A stateless member that is a type parameter without a `struct` or `class` constraint is annotated as nullable as well (`T?`, since 10.7.0), because `default(T)` is `null` for a reference type argument. `AsT1` returns `T?`, the constructor takes `T?`, the delegates of `Switch` and `SwitchPartially` get `T?`, and `Value` is declared nullable. For a value type argument `T?` is `T`. With a `struct` or `unmanaged` constraint nothing is annotated, and `Value` stays non-nullable. Code that reads such a member for a reference type argument needs a null check; otherwise the compiler reports a nullable warning (CS8602, or CS8622 for a method group or a lambda with an explicit non-nullable parameter type).
- Accessors like `AsT1` and `Value` return `default(T)` for stateless types
- Equality comparison for stateless types is based solely on discriminator matching
- Structs used as stateless types are typically empty `readonly struct` types

### Treating the default value as the first member

By default, an ad hoc union struct treats its `default` value as invalid: the analyzer reports `TTRESG047` on `default(TUnion)` and `new TUnion()`, and the generated `Value` property, `Switch`, `Map`, and `ToString` throw at runtime because no member has been assigned. Set `DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember` to change this. With this setting, `default(TUnion)` represents the first member (T1), and the value is fully functional.

This is the classic `MaybeOf<T>` (or `Option<T>`) shape: the first member is a stateless "Null" marker, and `default` is a valid, usable "no value" state.

```csharp
public readonly record struct Null;  // Stateless marker: presence of this type IS the "no value" state

[AdHocUnion<Null, int>(
    T1IsStateless = true,
    DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember)]
public partial struct MaybeInt;

// 'default' and 'new()' are valid and represent the first member (Null)
MaybeInt none = default;
Console.WriteLine(none.IsNull);   // True
Console.WriteLine(none.IsInt32);  // False
Console.WriteLine(none.Value);    // new Null() — does not throw

MaybeInt some = 42;
Console.WriteLine(some.IsInt32);  // True
Console.WriteLine(some.AsInt32);  // 42

// 'default' equals a constructed first member, and their hash codes match
MaybeInt constructed = new Null();
Console.WriteLine(none == constructed);                        // True
Console.WriteLine(none.GetHashCode() == constructed.GetHashCode()); // True
```

The same works for generic unions via `TypeParamRef1`:

```csharp
[AdHocUnion<Null, TypeParamRef1>(
    T1IsStateless = true,
    DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember)]
public partial struct MaybeOf<T>;

MaybeOf<string> none = default;      // Represents the Null state
MaybeOf<string> some = "hello";
```

**Constraints:**

- The union must be a `struct`. On a reference type the default value is `null` (handled by nullability), so the setting has no effect. A class union with `MapToFirstMember` reports `TTRESG081`.
- The first member (T1) must be stateless (`T1IsStateless = true`), because the default value carries no state. A non-stateless T1 reports `TTRESG082`.
- Only T1 can act as the default state. If a different member should represent "no value," reorder the type parameters so that member becomes T1.

**No named accessor is generated.** The generator emits `IsNull`, `AsNull`, and the `Switch`/`Map` arms for the first member, but it does not add a convenience factory like a static `MaybeInt.Null` property. If you want a named entry point, hand-write it in the partial part:

```csharp
[AdHocUnion<Null, int>(
    T1IsStateless = true,
    DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember)]
public partial struct MaybeInt
{
    public static MaybeInt None => default;  // Your own named accessor for the default state
}
```

**Keep banning the `default` keyword while the default state stays valid.** With `MapToFirstMember` the generator no longer emits `IDisallowDefaultValue`, so `TTRESG047` no longer fires on `default(TUnion)`. If you still want authors to construct the union through a named accessor instead of writing `default` or `new()` directly — while the default value remains a valid first member at runtime — implement `IDisallowDefaultValue` manually:

```csharp
[AdHocUnion<Null, int>(
    T1IsStateless = true,
    DefaultValueHandling = UnionDefaultValueHandling.MapToFirstMember)]
public partial struct MaybeInt : IDisallowDefaultValue
{
    public static MaybeInt None => default;
}

MaybeInt none = default;      // TTRESG047: reported by the analyzer
MaybeInt ok = MaybeInt.None;  // Allowed
```

The manual interface only drives the analyzer's `default`/`new()` check. The runtime value produced by `default(TUnion)` stays a valid first member, so any instance that does slip through (for example an uninitialized array element) still behaves as T1 rather than throwing.

### Pattern matching with partial coverage

Enable partial matching with `SwitchPartially` and `MapPartially`:

```csharp
[AdHocUnion<string, int>(
   SwitchMethods = SwitchMapMethodsGeneration.DefaultWithPartialOverloads,
   MapMethods = SwitchMapMethodsGeneration.DefaultWithPartialOverloads)]
public partial class TextOrNumber;

// Use partial coverage with default case
union.SwitchPartially(
   @default: value => Console.WriteLine($"Default: {value}"),
   @string: text => Console.WriteLine($"Text: {text}")
);

var result = union.MapPartially(
   @default: "Default case",
   @string: "Text"
);
```

To completely disable the generation of `Switch` or `Map` methods, use `SwitchMapMethodsGeneration.None`:

```csharp
[AdHocUnion<string, int>(
   SwitchMethods = SwitchMapMethodsGeneration.None,
   MapMethods = SwitchMapMethodsGeneration.None)]
public partial class TextOrNumber;
```

The `SwitchMapMethodsGeneration` enum values are:

- `None` -- no Switch/Map methods are generated
- `Default` -- only exhaustive overloads are generated (the default)
- `DefaultWithPartialOverloads` -- both exhaustive and partial overloads are generated

The state parameter in generated `Switch`/`Map` methods (used to avoid closures) is named `state` by default. You can customize this name using `SwitchMapStateParameterName`. This property is available on both ad-hoc unions (`[AdHocUnion<T1, T2>]` and `[AdHocUnion(typeof(T1), typeof(T2))]`) and regular unions (`RegularUnionAttribute`).

```csharp
[AdHocUnion<string, int>(SwitchMapStateParameterName = "context")]
public partial class TextOrNumber;
```

### Factory method generation

The source generator creates factory methods (`Create{MemberName}`) for ad-hoc union members under certain conditions. By default, factory methods are generated for **all** members whenever any member triggers their generation. The trigger conditions are:

- A member is a **type parameter** (no conversion operators are generated for type parameters; see [Conversion operators for type parameter members](#conversion-operators-for-type-parameter-members))
- A member is an **interface** type
- A member is `System.Object`
- Two or more members share the **same type** (duplicate)

```csharp
// T is a type parameter, which triggers factory methods for ALL members
[AdHocUnion<TypeParamRef1, string>]
public partial struct Result<T>;

// Generated factory methods:
// Result<T>.CreateT(T value)       — for the type parameter member
// Result<T>.CreateString(string value) — for the concrete type member (also has implicit conversion)

// Usage
Result<int> success = Result<int>.CreateT(42);          // factory method (no implicit conversion for type params)
Result<int> error = "Something failed";                  // implicit conversion still works for string
Result<int> alsoError = Result<int>.CreateString("err"); // factory method also available
```

You can control this behavior with the `FactoryMethodGeneration` property on the union attribute:

**`FactoryMethodGeneration.Always`** -- generate factory methods for all members unconditionally, even when no trigger condition is present:

```csharp
[AdHocUnion<string, int>(FactoryMethodGeneration = FactoryMethodGeneration.Always)]
public partial class TextOrNumber;

// Generated factory methods:
// TextOrNumber.CreateString(string value)
// TextOrNumber.CreateInt32(int value)

// Implicit conversions are still generated as usual
TextOrNumber fromString = "hello";                          // implicit conversion
TextOrNumber alsoFromString = TextOrNumber.CreateString("hello"); // factory method
```

**`FactoryMethodGeneration.None`** -- suppress all factory method generation, even when triggers are present:

```csharp
[AdHocUnion<TypeParamRef1, string>(FactoryMethodGeneration = FactoryMethodGeneration.None)]
public partial struct Result<T>;

// No factory methods generated — only constructors are available for type parameter members
Result<int> success = new Result<int>(42); // constructor
Result<int> error = "Something failed";     // implicit conversion for string
```

> **Note:** When using `FactoryMethodGeneration.None` with type parameter or duplicate members, you are responsible for providing your own creation methods if needed, because the generator does not create conversion operators for those members.

Factory methods for **stateless** members (marked with `TXIsStateless = true`) are parameterless:

```csharp
[AdHocUnion<string, EmptyState>(
    T2IsStateless = true,
    FactoryMethodGeneration = FactoryMethodGeneration.Always)]
public partial class TextOrEmpty;

public readonly record struct EmptyState;

// Generated:
// TextOrEmpty.CreateString(string value)
// TextOrEmpty.CreateEmptyState()  — parameterless because EmptyState is stateless
```

The access modifier of factory methods follows the `ConstructorAccessModifier` setting.

### Skipping equality comparison

You can completely disable generation of equality comparison members using `SkipEqualityComparison`:

```csharp
// Generic approach
[AdHocUnion<string, int>(SkipEqualityComparison = true)]
public partial class TextOrNumber;

// Non-generic approach
[AdHocUnion(typeof(string), typeof(int), SkipEqualityComparison = true)]
public partial class TextOrNumber;
```

When `SkipEqualityComparison` is set to `true`, the source generator **will not generate**:

- `Equals` method overrides (both `Equals(object?)` and `Equals(T)`)
- `GetHashCode` method override
- Equality operators (`==` and `!=`)
- `IEquatable<T>` interface implementation
- `IEqualityOperators<T, T, bool>` interface implementation

> **Use with caution**: After setting `SkipEqualityComparison = true`, you are responsible for implementing custom equality members if needed.

**Use cases**:

- When you need custom equality logic that differs from structural equality
- When integrating with systems that require reference equality
- When implementing wrapper types with specific equality semantics

> **Note**: `SkipEqualityComparison` only applies to ad-hoc unions. Regular (inheritance-based) unions do not support this option as their equality behavior is controlled by standard C# inheritance rules.

## Regular Union Customization

### Nesting unions

Regular unions support nesting (unions within unions) but have specific rules that differ between classes and records.

A closed intermediate type does not need to be sealed and does not need private constructors (TTRESG054, TTRESG055). A closed intermediate type is a derived type that you declare `closed` (C# 15), or a derived type with `[RegularUnion]` that the source generator declares `closed`. The source generator declares such a type `closed` only when it has at least one case. A derived type with `[RegularUnion]` and no case gets no generated code, so it is not closed and keeps TTRESG054 and TTRESG055. A closed intermediate type can have constructors with any accessibility, and it can be a record. The compiler allows the subtypes of a closed type in the same assembly only. In a closed union, the subtypes of a closed intermediate type can also be declared outside of it (see [Cases outside the union type (C# 15)](Discriminated-Unions#cases-outside-the-union-type-c-15)).

#### Nesting rules for classes

When using classes for nested unions, derived types must follow these rules:

- Non-sealed derived classes that are not closed must have **all constructors private** (TTRESG054)
- Classes can contain further nested unions (both with and without `[RegularUnion]` attribute)
- All derived types must be **non-generic**
- Non-abstract derived types cannot have **lower accessibility** than the base union

```csharp
[RegularUnion]
public partial class ApiResponse
{
    public sealed class Success : ApiResponse
    {
        public string Data { get; }
        public Success(string data) => Data = data;
    }

    // Classes can be used for intermediate nesting
    // Note: This class can optionally have [RegularUnion] attribute, or be abstract or closed (C# 15)
    // Only a class with [RegularUnion] is closed automatically (C# 15)
    public class Error : ApiResponse
    {
        private Error() { } // Private constructor required for non-sealed classes that are not closed

        public sealed class ValidationError : Error
        {
            public string Message { get; }
            public ValidationError(string message) => Message = message;
        }

        public sealed class ServerError : Error
        {
            public int StatusCode { get; }
            public ServerError(int statusCode) => StatusCode = statusCode;
        }
    }
}
```

**Alternative with explicit union attribute:**

```csharp
[RegularUnion]
public partial class ApiResponse
{
    public sealed class Success : ApiResponse { /* ... */ }

    // When [RegularUnion] attribute is applied, the source generator makes the class abstract, or closed with C# 15
    [RegularUnion]
    public partial class Error : ApiResponse  // Will be generated as abstract, or closed with C# 15
    {
        // Private constructor will be generated automatically

        public sealed class ValidationError : Error { /* ... */ }
        public sealed class ServerError : Error { /* ... */ }
    }
}
```

`Switch` and `Map` of `ApiResponse` have parameters for `Success` and for the cases of `Error` (`errorValidationError`, `errorServerError`), but not for `Error` itself. Every instance of `Error` is one of its cases, so a handler for `Error` could never run.

`SwitchPartially` and `MapPartially` (generated with `SwitchMapMethodsGeneration.DefaultWithPartialOverloads`) have an additional optional parameter `error` at the position of `Error`. It is the fallback for the cases of `Error` that have no handler of their own. A nested union that is declared `abstract` or `closed` has no such parameter.

#### Nesting rules for records

Records have stricter nesting rules due to C# language limitations:

- **All derived records must be sealed**, unless they are closed (TTRESG055)
- Records that are not closed **cannot contain nested unions** because they must be sealed
- Use classes, or closed records (C# 15), if you need nested unions

```csharp
[RegularUnion]
public partial record ApiResponse
{
    public sealed record Success(string Data) : ApiResponse;

    // This will cause a compile error - records must be sealed
    public abstract record Error : ApiResponse; // Error: UnionRecordMustBeSealed

    // Correct approach - use sealed records, or a closed record (C# 15) for nesting
    public sealed record ValidationError(string Message) : ApiResponse;
    public sealed record ServerError(int StatusCode) : ApiResponse;
}
```

### Generating non-exhaustive Switch/Map overloads

In some cases, you may want to handle a subset of union cases without providing handlers for all of them.
This is especially useful in nested union scenarios where you want to delegate the handling of a group of cases to a separate method.
The `[UnionSwitchMapOverload]` attribute allows you to generate non-exhaustive `Switch` and `Map` overloads that only handle a specific set of union cases.

The attribute takes an array of types (`StopAt`) that defines the "boundary" for the generated overloads.
The overloads will include the specified types and their siblings, but not any types that derive from them.

> **Use with caution**: The non-exhaustive overloads sacrifice compile-time exhaustiveness -- the main safety benefit of discriminated unions. If new derived types are added to the union later, the compiler will **not** warn you that the non-exhaustive overload doesn't handle them. Prefer the default exhaustive `Switch`/`Map` methods whenever possible, and limit `[UnionSwitchMapOverload]` to cases where delegating a group of types to a dedicated handler (as shown below) genuinely simplifies the code.

Consider the following `ApiResponse` union, which has a nested `Failure` union:

```csharp
[RegularUnion]
[UnionSwitchMapOverload(StopAt = [typeof(Failure)])]
public partial class ApiResponse
{
   public sealed class Success : ApiResponse;

   [RegularUnion]
   public partial class Failure : ApiResponse
   {
      private Failure()
      {
      }

      public sealed class NotFound : Failure;

      public sealed class Unauthorized : Failure;
   }
}
```

By applying `[UnionSwitchMapOverload(StopAt = [typeof(Failure)])]`, the source generator will create an additional `Switch`/`Map` overload that accepts handlers for `Success` and `Failure`, but not for `NotFound` or `Unauthorized`.

This allows you to handle the `Failure` case in a dedicated method, like this:

```csharp
var apiResponse = new ApiResponse.Failure.Unauthorized();

apiResponse.Switch(
   success: success => logger.Information("[Switch] Success"),
   failure: HandleFailure);

void HandleFailure(ApiResponse.Failure failure)
{
   failure.Switch(
      failureNotFound: notFound => logger.Information("[Switch] Not Found"),
      failureUnauthorized: unauthorized => logger.Information("[Switch] Unauthorized")
   );
}
```

Without the `[UnionSwitchMapOverload]` attribute, you would have to handle all leaf-level cases (`Success`, `NotFound`, `Unauthorized`) in a single `Switch` statement, which can become cumbersome in more complex scenarios.

Notes on the generated overloads:

- With `SwitchMapMethodsGeneration.DefaultWithPartialOverloads`, `SwitchPartially` and `MapPartially` exist for the leaf level and for the `StopAt` level, and both have the optional parameter `failure`. A call that sets only parameters that both overloads have, for example `@default` and `failure`, is ambiguous (error CS0121). To call the `StopAt` overload, set every parameter of it.
- Every parameter of `Map` and of `MapPartially` has the same type, so two overloads with the same number of parameters would have the same signature. The source generator therefore does not generate a `Map` or `MapPartially` overload whose number of parameters equals that of an earlier overload. An example is `StopAt` at a nested union with exactly one case: the leaf-level `Map` with `success` and `failureNotFound` is generated, and the `StopAt` overload with `success` and `failure` is not.

### Configuring nested union parameter names

When you have nested Regular Unions, the generated Switch and Map methods include parameters for each possible type. By default, parameter names include intermediate type names to avoid conflicts, but you can configure this behavior using the `NestedUnionParameterNames` property.

With `Default`, the parameter name of a case is built from the containing types of the case and the name of the case. When the case is nested in the union, the containing types of the union and the union itself are left out. This rule also applies to the cases of a closed union that are declared outside the union type (see [Cases outside the union type (C# 15)](Discriminated-Unions#cases-outside-the-union-type-c-15)). With `Simple`, the parameter name is the name of the case only. The namespace is never part of the name.

| Case                                           | `Default`         | `Simple`   |
|------------------------------------------------|-------------------|------------|
| `Result.Failure.NotFound`, nested in the union | `failureNotFound` | `notFound` |
| `Errors.NotFound`, nested in an unrelated type | `errorsNotFound`  | `notFound` |
| `NotFound`, not nested in any type             | `notFound`        | `notFound` |
| `B.NotFound` for the union `A.Result`          | `bNotFound`       | `notFound` |

#### Default Mode

By default, nested types include their parent union names in parameter names to ensure uniqueness:

```csharp
[RegularUnion]
public partial class ApiResponse
{
   public sealed class Success : ApiResponse;

   public abstract partial class Failure : ApiResponse
   {
      private Failure() { }

      public sealed class NotFound : Failure;
      public sealed class Unauthorized : Failure;
   }
}

// Usage - note the parameter names include "failure" prefix
response.Switch(
   success: () => Console.WriteLine("Success!"),
   failureNotFound: () => Console.WriteLine("Not found"),      // Includes "failure" prefix
   failureUnauthorized: () => Console.WriteLine("Unauthorized")  // Includes "failure" prefix
);
```

This naming strategy ensures that even if you have multiple nested unions with types of the same name, the generated parameter names won't conflict.

#### Simple Mode

For shorter, more concise parameter names, use `NestedUnionParameterNameGeneration.Simple`:

```csharp
[RegularUnion(NestedUnionParameterNames = NestedUnionParameterNameGeneration.Simple)]
public partial class ApiResponse
{
   public sealed class Success : ApiResponse;

   public abstract partial class Failure : ApiResponse
   {
      private Failure() { }

      public sealed class NotFound : Failure;
      public sealed class Unauthorized : Failure;
   }
}

// Usage - note the simpler parameter names
response.Switch(
   success: () => Console.WriteLine("Success!"),
   notFound: () => Console.WriteLine("Not found"),      // Simple type name only
   unauthorized: () => Console.WriteLine("Unauthorized")  // Simple type name only
);
```

#### When to Use Each Mode

- **Default**: Best for complex union hierarchies with many nested unions where name conflicts are likely. This is the safer choice and maintains backward compatibility.
- **Simple**: Best for simpler hierarchies where type names are unique and you prefer shorter, more readable parameter names.

#### Warning: Potential Name Conflicts

**Simple mode can cause an error if two cases of the union have the same name.**

This example will fail to compile:

```csharp
[RegularUnion(NestedUnionParameterNames = NestedUnionParameterNameGeneration.Simple)]
public partial class Response
{
   public abstract partial class ErrorA : Response
   {
      private ErrorA() { }
      public sealed class NotFound : ErrorA;  // Parameter: notFound
   }

   public abstract partial class ErrorB : Response
   {
      private ErrorB() { }
      public sealed class NotFound : ErrorB;  // Parameter: notFound (CONFLICT!)
   }
}
```

**Error**: The source generator reports error TTRESG089 at the name of the union type. The message names both cases and the parameter name `notFound`. The source generator generates no code for the union until the conflict is resolved.

TTRESG089 counts only the parameter names that meet in one generated `Switch` or `Map` method. For example, a nested union has no parameter of its own in the full overloads, so its name does not conflict with the name of a case in these overloads.

`Default` mode can conflict as well, when a case outside the union type has the same name as the parameter of a nested case. For example, the outside case `FailureNotFound` and the nested case `Failure.NotFound` both get `failureNotFound`.

If you encounter this error, either:

1. Switch back to `Default` mode (or remove the property entirely)
2. Rename one of the conflicting types
3. Set `SwitchMethods` and `MapMethods` to `None` when you do not need the generated methods. `UnionSwitchMapOverload` adds overloads and does not remove the overload with all cases

#### Combining with UnionSwitchMapOverload

The `NestedUnionParameterNames` property works correctly with `UnionSwitchMapOverload`:

```csharp
[RegularUnion(NestedUnionParameterNames = NestedUnionParameterNameGeneration.Simple)]
[UnionSwitchMapOverload(StopAt = [typeof(Failure)])]
public partial class ApiResponse
{
   public sealed class Success : ApiResponse;

   [RegularUnion]
   public partial class Failure : ApiResponse
   {
      private Failure() { }
      public sealed class NotFound : Failure;
      public sealed class Unauthorized : Failure;
   }
}

// Two overloads are generated:
// 1. Stopped at Failure level (default parameter names)
response.Switch(
   success: () => Console.WriteLine("Success!"),
   failure: HandleFailure  // Accepts any Failure type
);

// 2. Full expansion (uses simple parameter names)
response.Switch(
   success: () => Console.WriteLine("Success!"),
   notFound: () => Console.WriteLine("Not found"),      // Simple name
   unauthorized: () => Console.WriteLine("Unauthorized")  // Simple name
);
```

## Setting Dependencies

Several attribute settings have cascading effects on other settings:

| Setting                     | Cascading Effect                                                                                                                      |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `TXIsStateless = true`      | Automatically sets `TXIsNullableReferenceType = true` for reference types (since `default(T)` for reference types is `null`). A type parameter without a `struct` or `class` constraint is annotated as `T?`. |
| `ConstructorAccessModifier` | Also applies to the generated factory methods — e.g. `Private` makes both constructors and factory methods private. It does **not** apply to conversion operators, because C# requires them to be `public`. To also prevent creation via implicit/explicit casts, additionally set `ConversionFromValue = ConversionOperatorsGeneration.None` |
| `FactoryMethodGeneration`   | `None` suppresses all factory methods — including for type parameters and duplicates. `Always` generates for all members even without triggers. `Default` auto-detects based on trigger conditions and generates for all members when any trigger is present |
| `DefaultValueHandling`      | `MapToFirstMember` makes `default(TUnion)` represent the first member (T1) instead of an invalid state. Requires a struct union (`TTRESG081`) with a stateless T1 (`TTRESG082`). The generator drops the `IDisallowDefaultValue` interface and the uninitialized-state throw branches, so `TTRESG047` no longer fires on `default`. See [Treating the default value as the first member](#treating-the-default-value-as-the-first-member) |
| `SkipCSharpUnion`           | `false` (the default): in a project that compiles as C# 15 with the type `System.Runtime.CompilerServices.UnionAttribute`, the source generator adds this attribute and the members `HasValue` and `TryGetValue`. A non-public `ConstructorAccessModifier`, a renamed or non-public `Value` property (`ValueMemberName`, `ValueMemberAccessModifier`), `SingleBackingFieldType`, `ConversionFromValue = None` or `Explicit`, a duplicated member type, and a stateless member that is a reference type, a `Nullable<T>` or a type parameter without a `struct` constraint are then error `TTRESG086`, together with the other configurations of the linked table. `true`: no attribute, no `HasValue` and no `TryGetValue`. See [Configurations that do not fit a C# union](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086) |
| `[System.Runtime.CompilerServices.Union]` | Written by you, the attribute makes the ad hoc union a C# union, and the source generator adds no second attribute. It is not compatible with a non-public `ConstructorAccessModifier`, a renamed or non-public `Value` property (`ValueMemberName`, `ValueMemberAccessModifier`), `SingleBackingFieldType`, a duplicated member type, a stateless member that is a reference type, and `SkipCSharpUnion = true` (`TTRESG085`). `ConversionFromValue = None` or `Explicit` does not remove the implicit conversion that the compiler adds for a C# union. See [Using an ad hoc union as a C# union](Discriminated-Unions#using-an-ad-hoc-union-as-a-c-union). The configurations that the C# compiler treats differently from the generated members are warning TTRESG112. See [Configurations with different semantics (TTRESG112)](Discriminated-Unions#configurations-with-different-semantics-ttresg112). |
