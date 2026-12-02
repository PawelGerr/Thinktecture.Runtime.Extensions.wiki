The Thinktecture.Runtime.Extensions library includes Roslyn analyzers that validate correct usage of Smart Enums, Value Objects, and Discriminated Unions at compile time. These analyzers catch common mistakes early, before they become runtime errors. There are 82 diagnostic rules across the categories below.

The library ships three analyzers:

- **ThinktectureRuntimeExtensionsAnalyzer** -- Validates correct declaration and usage of all type categories.
- **ThinktectureRuntimeExtensionsRegularUnionCoverageAnalyzer** -- Reports a class that derives from a regular union but that the generated code of the union does not cover (TTRESG090).
- **ThinktectureRuntimeExtensionsInternalUsageAnalyzer** -- Prevents external use of internal infrastructure APIs.

Some rules are reported by the source generators and not by an analyzer. The guidance of such a rule says so.

* [Diagnostic Rules](#diagnostic-rules)
    * [General / Shared](#general--shared)
    * [Smart Enum](#smart-enum)
    * [Value Object](#value-object)
    * [Discriminated Union](#discriminated-union)
    * [Object Factory](#object-factory)
    * [Internal Errors](#internal-errors)
    * [Internal API Usage](#internal-api-usage)
    * [Switch/Map Usage](#switchmap-usage)
* [Suppressing Diagnostics](#suppressing-diagnostics)

## Diagnostic Rules

### General / Shared

These rules apply across multiple type categories (Smart Enums, Value Objects, Unions).

| ID        | Severity | Title                                                                  | Guidance                                                                              |
|-----------|----------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| TTRESG001 | Error    | Field must be read-only                                                | Add the `readonly` modifier to the field.                                             |
| TTRESG003 | Error    | Property must be read-only                                             | Remove the setter or make the property get-only.                                      |
| TTRESG004 | Error    | The type must be a class or a struct                                   | Change the type declaration to a `class` or `struct`.                                 |
| TTRESG006 | Error    | Type must be partial                                                   | Add the `partial` modifier to the type declaration.                                   |
| TTRESG009 | Error    | The constructors must be private                                       | Mark all constructors as `private`. A closed regular union (C# 15) can have constructors with any accessibility, see [Closed hierarchies (C# 15)](Discriminated-Unions#closed-hierarchies-c-15). |
| TTRESG017 | Error    | The key member must not be nullable                                    | Change the key member type to a non-nullable type.                                    |
| TTRESG034 | Error    | Field of the base class must be read-only                              | Add the `readonly` modifier to the base class field.                                  |
| TTRESG035 | Error    | Property of the base class must be read-only                           | Remove the setter from the base class property.                                       |
| TTRESG041 | Error    | The type of the comparer doesn't match the type of the member          | Ensure the comparer generic type argument matches the member type.                    |
| TTRESG042 | Error    | Property 'init' accessor must be private                               | Mark the `init` accessor as `private`.                                                |
| TTRESG043 | Error    | Primary constructor is not allowed                                     | Remove the primary constructor and use a regular private constructor instead. A closed regular union (C# 15) can have a primary constructor, for example `partial record Shape(string Name)`. |
| TTRESG046 | Error    | The arguments of 'Switch' and 'Map' must be named                      | Use named arguments when calling `Switch` or `Map` methods. See also [Switch/Map Usage](#switchmap-usage). |
| TTRESG047 | Error    | Variable must be initialized with non-default value                    | Initialize the variable using a factory method (e.g., `Create`) instead of `default`. |
| TTRESG063 | Error    | Type must not have more than one ValueObject/SmartEnum/Union-attribute | Remove duplicate attributes; only one category attribute is allowed per type. A type must not carry `[AdHocUnion<T1, T2>]` together with `[Union<T1, T2>]`. |
| TTRESG083 | Error    | Attribute is not supported on a C# `union` declaration                 | A Thinktecture attribute has no effect on a C# 15 `union` declaration, and no code is generated. Remove the attribute to keep the native union. To use the attribute, declare a `partial class` or `partial struct` and move the case types into the attribute: `union Pet(Cat, Dog)` becomes `[AdHocUnion<Cat, Dog>] public partial struct Pet;`. A Smart Enum and a regular union need a `partial class`. |
| TTRESG084 | Error    | The type must not be abstract or closed                                | The source generator declares a Value Object class, an ad hoc union class and a Smart Enum without derived inner types as `sealed`. Remove the modifier `abstract` or `closed` (C# 15), or add derived inner types to the Smart Enum. A Smart Enum with derived inner types and the base type of a regular union can be `abstract` or `closed`. A class that has only `[ObjectFactory<T>]` is not affected. |
| TTRESG110 | Warning  | `IDisallowDefaultValue` has no effect on reference types               | The interface only rejects the default value of value types (on a reference type the default is `null`, handled by nullability). Remove the interface, or change the type to a `struct`. |

### Smart Enum

See [Smart Enums](Smart-Enums) and [Smart Enums Customization](Smart-Enums-Customization) for detailed documentation.

| ID        | Severity | Title                                                                                    | Guidance                                                                                                                 |
|-----------|----------|------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| TTRESG002 | Error    | Smart Enum item must be public                                                           | Mark the `static readonly` field as `public`.                                                                            |
| TTRESG012 | Error    | Provided key member name is not allowed                                                  | Choose a different key member name via `KeyMemberName`.                                                                  |
| TTRESG014 | Error    | Inner Smart Enum on first level must be private                                          | Mark the first-level derived inner Smart Enum as `private`.                                                              |
| TTRESG015 | Error    | Inner Smart Enum on non-first level must be public                                       | Mark deeper-level derived inner Smart Enums as `public`.                                                                 |
| TTRESG036 | Error    | The key type must not be nullable                                                        | Use a non-nullable type for the `SmartEnumAttribute<T>` type argument.                                                   |
| TTRESG037 | Error    | Smart Enum without derived types must be sealed                                          | Add the `sealed` modifier to the Smart Enum, or add derived inner types.                                                 |
| TTRESG060 | Error    | Smart Enums with ObjectFactoryAttribute must not have HasCorrespondingConstructor = true | Set `HasCorrespondingConstructor = false` or remove the property. Smart Enums do not use constructors for item creation. |
| TTRESG064 | Error    | Type must not have more than one SmartEnumAttribute                                      | Remove duplicate `SmartEnumAttribute` declarations.                                                                      |
| TTRESG100 | Warning  | The Smart Enum has no items                                                              | Add at least one `public static readonly` field of the Smart Enum type.                                                  |
| TTRESG101 | Warning  | Static properties are not considered Smart Enum items, use a field instead                | Change the static property to a `static readonly` field.                                                                 |

### Value Object

See [Value Objects](Value-Objects) and [Value Objects Customization](Value-Objects-Customization) for detailed documentation.

| ID        | Severity | Title                                                                                              | Guidance                                                                                                                                    |
|-----------|----------|----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| TTRESG044 | Error    | Custom implementation of the key member not found                                                  | Implement a field or property matching the expected key member name. Use `KeyMemberName` to change the name.                                |
| TTRESG045 | Error    | Key member type mismatch                                                                           | Change the key member type to match the type specified in the attribute.                                                                    |
| TTRESG048 | Warning  | String-based Value Object needs equality comparer                                                  | Add `[KeyMemberEqualityComparer<ComparerAccessors.StringOrdinalIgnoreCase, string>]` or another appropriate comparer.                       |
| TTRESG049 | Warning  | Complex Value Object with string members needs equality comparer                                   | Set `DefaultStringComparison` on the attribute, e.g., `[ComplexValueObject(DefaultStringComparison = StringComparison.OrdinalIgnoreCase)]`. |
| TTRESG057 | Error    | 'AllowDefaultStructs' must be 'false' if Value Object is a struct but key type is a reference type | Set `AllowDefaultStructs = false` because `default` would produce a `null` key.                                                             |
| TTRESG058 | Error    | 'AllowDefaultStructs' must be 'false' if some members disallow default values                      | Set `AllowDefaultStructs = false` because some members implement `IDisallowDefaultValue`.                                                   |
| TTRESG080 | Error    | 'AllowDefaultStructs' must be 'false' if the type implements 'IDisallowDefaultValue'               | The manually implemented `IDisallowDefaultValue` disallows the default value, which conflicts with `AllowDefaultStructs = true`. Set `AllowDefaultStructs = false`, or remove the interface. |
| TTRESG065 | Error    | Type must not have more than one ValueObjectAttribute/ComplexValueObjectAttribute                  | Remove duplicate Value Object attributes.                                                                                                   |
| TTRESG102 | Warning  | The type has a comparer defined but no equality comparer                                           | Add an equality comparer alongside the comparer for consistent behavior.                                                                    |
| TTRESG103 | Warning  | The type has an equality comparer defined but no comparer                                          | Add a comparer alongside the equality comparer for consistent behavior.                                                                     |
| TTRESG104 | Warning  | The member must be marked as 'required' to ensure proper initialization                            | Add the `required` modifier to the member to prevent uninitialized usage. Does not apply to interface properties, which cannot be `required`. |
| TTRESG105 | Warning  | Comparison and equality operators settings mismatch                                                | Set `ComparisonOperators` and `EqualityComparisonOperators` to the same value.                                                              |
| TTRESG109 | Warning  | `EmptyStringInFactoryMethodsYieldsNull` has no effect on structs                                   | The source generator ignores the setting on a struct, together with the implied `NullInFactoryMethodsYieldsNull`, because a struct cannot be `null`. Remove the setting or change the Value Object to a class. |

### Discriminated Union

See [Discriminated Unions](Discriminated-Unions) and [Discriminated Unions Customization](Discriminated-Unions-Customization) for detailed documentation.

| ID        | Severity | Title                                                                | Guidance                                                                           |
|-----------|----------|----------------------------------------------------------------------|------------------------------------------------------------------------------------|
| TTRESG053 | Error    | Derived type of a union must not be generic                          | Remove generic type parameters from the derived union type. The rule applies to nested cases and to the cases of a closed union outside the union type. A case outside the union type that is nested in a generic type counts as generic. |
| TTRESG054 | Error    | Discriminated union must be sealed or have private constructors only | Either seal the union type or make all constructors private. A closed intermediate type is not reported: a derived type that you declare `closed` (C# 15), or a derived type with `[RegularUnion]` that the source generator declares `closed`, which requires at least one case. A derived type with `[RegularUnion]` and no case is reported. The rule applies to nested cases and to the cases of a closed union outside the union type. |
| TTRESG055 | Error    | Discriminated union implemented using a record must be sealed        | Seal the record-based union. Use a class instead if you need nested unions. A closed intermediate record (C# 15) is not reported and can have nested unions. A derived record with `[RegularUnion]` and no case is not closed and is reported. The rule applies to nested cases and to the cases of a closed union outside the union type. |
| TTRESG056 | Error    | Non-abstract derived union is less accessible than base union        | Increase the accessibility of the derived union to match or exceed the base union. For a case of a closed union outside the union type, the check includes the containing types of the case and of the union. For example, an `internal` case of a `public` union and a `public` case in an `internal` type are reported. |
| TTRESG066 | Error    | Type must not have more than one RegularUnionAttribute/UnionAttribute/AdHocUnionAttribute | Remove duplicate union attributes. A type must not carry `[RegularUnion]` together with `[Union]`. `[AdHocUnion<T1, T2>]` together with `[Union<T1, T2>]` on one type is reported as TTRESG063. |
| TTRESG067 | Error    | Ad hoc union must define at least two member types                   | Add at least two type arguments to the union attribute.                            |
| TTRESG071 | Error    | TypeParamRef index exceeds the number of type parameters             | The `TypeParamRef` index is higher than the union's type parameter count. Use a `TypeParamRef` that matches an existing type parameter. |
| TTRESG072 | Error    | TypeParamRef cannot be used on non-generic ad-hoc union              | The union must declare its own type parameters for `TypeParamRef` placeholders to reference. Either make the union generic or replace the `TypeParamRef` with a concrete type. |
| TTRESG073 | Error    | Ad-hoc unions do not support `allows ref struct` type parameters     | Remove the `allows ref struct` anti-constraint from the type parameter. Ref structs cannot be boxed, which conflicts with equality, the `Value` property, and Switch/Map delegate patterns. |
| TTRESG074 | Error    | Type parameter used via TypeParamRef must have `notnull` constraint  | When using `TypeParamRef` to reference a generic type parameter as the key type of a Smart Enum or keyed Value Object, the type parameter must have a `notnull` constraint (or `struct`/`class`, which imply non-null). Add `where T : notnull` to the type declaration. |
| TTRESG075 | Error    | `SingleBackingFieldType` conflicts with `UseSingleBackingField = false` | Setting `SingleBackingFieldType` implies `UseSingleBackingField = true`. Either remove `UseSingleBackingField = false`, or remove `SingleBackingFieldType`. |
| TTRESG076 | Error    | Additional `ValidateFactoryArguments` parameter must not be `ref`/`out` or have a default value | An additional trailing parameter of `ValidateFactoryArguments` must be passed by value and must not declare a default value. The source generator supplies the default on its own declaration; a default here has no effect (`CS1066`). Remove the `ref`/`out` modifier and the default value, and provide fallback behavior in the method body. |
| TTRESG077 | Error    | Ad-hoc union member type is less accessible than the union           | The generated conversion operators, `As` properties, `Switch`/`Map` overloads, constructors and factory methods all expose the member type, and C# requires conversion operators to be `public`. Either lower the accessibility of the union or raise the accessibility of the member type. |
| TTRESG079 | Error    | Ad-hoc union member type is not implicitly convertible to `SingleBackingFieldType` | The generated code stores every member value in a single backing field of the configured type, so each member type needs a built-in implicit conversion (identity, reference, boxing, or value conversion) to that type. User-defined conversions are rejected because the stored value must remain the original instance. Use a common base class or interface as `SingleBackingFieldType`, or remove `SingleBackingFieldType` so the field is typed as `object`. A stateless reference-type member is exempt as long as the union has at least one non-stateless member, because the value of such a member never reaches the backing field. |
| TTRESG081 | Error    | `DefaultValueHandling = MapToFirstMember` requires a struct union    | The setting maps the default value of a struct union to its first member. On a reference type the default is `null`, so it has no effect. Change the union to a `struct`, or remove the setting. |
| TTRESG082 | Error    | `DefaultValueHandling = MapToFirstMember` requires a stateless first member | The default value carries no state, so the first member (T1) must be stateless. Set `T1IsStateless = true`, or remove the setting. |
| TTRESG085 | Error    | The type is not compatible with the attribute `System.Runtime.CompilerServices.UnionAttribute` | Reported for the union attribute of C# 15 that you write yourself. The attribute is supported only on an ad hoc union with public constructors, a public property `Value` of type `object`, distinct member types and no stateless member that is a reference type. The attribute together with `SkipCSharpUnion = true` is reported as well. Change the configuration, remove the attribute, or remove `SkipCSharpUnion`. See [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086). |
| TTRESG086 | Error    | The ad hoc union does not fit a C# union | Reported by the source generator at the name of the type, in a project that compiles as C# 15 with the type `System.Runtime.CompilerServices.UnionAttribute`, when you did not write the attribute. The message lists every configuration that does not fit: a non-public `ConstructorAccessModifier`, `ValueMemberName` other than `Value`, a non-public `ValueMemberAccessModifier`, `SingleBackingFieldType`, a duplicated member type, `ConversionFromValue = None` or `Explicit`, a public constructor of your own with one parameter that is passed by value, with `in`, or as `params`, a public property `HasValue` of type `bool`, a public method `bool TryGetValue(out T)`, the nested interface `IUnionMembers`, and a stateless member that is a reference type, a `Nullable<T>` or a type parameter without a `struct` constraint. Change the configuration, or set `SkipCSharpUnion = true`: the code fix "Set 'SkipCSharpUnion = true'" does this and supports "Fix all", and the light bulb on the attribute offers the same action. For a configuration that only TTRESG086 reports, you can also write the attribute yourself and suppress warning TTRESG112. In `dotnet build`, TTRESG086 hides the analyzer diagnostics of the same build, so other analyzer findings appear after the TTRESG086 errors are fixed. `<NoWarn>`, `.editorconfig` and `#pragma warning disable` have no effect. Never suppress TTRESG086 with `[SuppressMessage]`: the compiler then writes no new assembly. See [Configurations that do not fit a C# union (TTRESG085, TTRESG086)](Discriminated-Unions#configurations-that-do-not-fit-a-c-union-ttresg085-ttresg086). |
| TTRESG087 | Error    | A generic regular union can have nested cases only | A class derives from a closed regular union that has type parameters, and the class is not nested in the union type. The source generator cannot include such a class in the generated code. Nest the class in the union type. See [Cases outside the union type (C# 15)](Discriminated-Unions#cases-outside-the-union-type-c-15). |
| TTRESG088 | Error    | A case of a closed regular union must not be file-local | A class with the modifier `file`, or a class nested in a type with the modifier `file`, derives from a closed regular union. The generated code cannot name such a class, so the union gets no generated code. Remove the modifier `file`. |
| TTRESG089 | Error    | Two cases of a regular union get the same parameter name | Reported by the source generator at the name of the union type. Two cases get the same parameter name in one generated `Switch` or `Map` method, and the message names both cases. The union gets no generated code. Rename a case or change `NestedUnionParameterNames`. Names that never meet in one generated method are not reported. See [Configuring nested union parameter names](Discriminated-Unions-Customization#configuring-nested-union-parameter-names). |
| TTRESG090 | Error    | The generated code of the regular union does not cover the type | Reported by `ThinktectureRuntimeExtensionsRegularUnionCoverageAnalyzer` for a class that is neither abstract nor closed and that derives from a regular union of the same project. It is reported in two situations. In the first situation, the union has generated code, and the list of cases in the generated code does not contain the class. An example is a class that another source generator emits, because a source generator does not see the output of other source generators. In the second situation, the union is not closed, has no generated code, and the class is not nested in the union type. An example is a union that is not closed and has derived classes outside the union type only. The diagnostic is at the class. When the class exists only in generated code, for example in the output of another source generator, the diagnostic is at the union type. Nest the class in the union type, use a closed union (C# 15) for a case outside the union type, or declare the class in your own code. |
| TTRESG106 | Warning  | Inner type should derive from union type                             | Make the inner type derive from the enclosing union type.                          |
| TTRESG107 | Warning  | Generic ad-hoc union does not reference any type parameter via TypeParamRef | The union is generic but none of its member types use `TypeParamRef`. Reference at least one type parameter via `TypeParamRef1`–`TypeParamRef5`. |
| TTRESG111 | Warning  | The modifier 'abstract' prevents a closed regular union | The source generator declares a regular union type `closed` when the project compiles as C# 15 or later and `IsClosedTypeAttribute` is available. A union type that you declare `abstract` stays abstract and is not closed. The code fix "Replace 'abstract' with 'closed'" changes the modifier. To keep the union as in version 10, keep `abstract` and suppress the warning. Do not apply the fix in a project with several target frameworks when one target cannot compile `closed`. See [Closed hierarchies (C# 15)](Discriminated-Unions#closed-hierarchies-c-15). |
| TTRESG112 | Warning  | The C# union behaves differently from the ad hoc union | Reported by the source generator at the name of the type, for an ad hoc union with the attribute `System.Runtime.CompilerServices.UnionAttribute` that you write yourself. The configuration compiles, but the C# compiler treats the union differently from its generated members. The message lists every such configuration of the type: `ConversionFromValue = None` or `Explicit`, a public constructor of your own with one parameter that is passed by value, with `in`, or as `params`, a public property `HasValue` of type `bool`, a public method `bool TryGetValue(out T)`, the nested interface `IUnionMembers`, and a stateless member that is a `Nullable<T>` or a type parameter without a `struct` or `class` constraint. With the interface `IUnionMembers`, the message lists only the interface and the stateless members. Change the configuration, or replace the attribute with `SkipCSharpUnion = true`. When you want the behavior of the C# union, suppress the warning on purpose. See [Configurations with different semantics (TTRESG112)](Discriminated-Unions#configurations-with-different-semantics-ttresg112). |
| TTRESG1002 | Info     | `RegularUnionAttribute` and `AdHocUnionAttribute` are recommended instead of `UnionAttribute` | `[RegularUnion]` is the recommended attribute for regular unions, and `[AdHocUnion<T1, T2>]` for ad hoc unions. A code fix replaces `[Union]` and `[Union<T1, T2>]`. Both attributes stay supported, so the suggestion can be disabled. See [`[RegularUnion]`, `[AdHocUnion]` and `[Union]`](Discriminated-Unions#regularunion-adhocunion-and-union). |

### Object Factory

See [Object Factories](Object-Factories) for detailed documentation.

| ID        | Severity | Title                                                                                                    | Guidance                                                                                                           |
|-----------|----------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| TTRESG050 | Error    | Method with UseDelegateFromConstructorAttribute must be partial                                          | Add the `partial` modifier to the method.                                                                          |
| TTRESG051 | Error    | Method with UseDelegateFromConstructorAttribute must not have generics                                   | Remove generic type parameters from the method. Use the inheritance approach instead.                              |
| TTRESG059 | Error    | Type with ObjectFactoryAttribute and HasCorrespondingConstructor = true must have a matching constructor | Add a constructor with a single parameter of the object factory's type argument.                                   |
| TTRESG061 | Error    | Type with ObjectFactoryAttribute must implement static Validate method                                   | Add a static `Validate` method with the required signature (see error message for details).                        |
| TTRESG062 | Error    | Type with ObjectFactoryAttribute must implement ToValue method                                           | Add an instance `ToValue()` method when `UseForSerialization` is not `None` or `UseWithEntityFramework` is `true`. |
| TTRESG068 | Error    | Multiple ObjectFactoryAttribute instances cannot have UseWithEntityFramework = true                      | Set `UseWithEntityFramework = true` on only one `ObjectFactoryAttribute`.                                          |
| TTRESG069 | Error    | Multiple ObjectFactoryAttribute instances cannot have UseForModelBinding = true                          | Set `UseForModelBinding = true` on only one `ObjectFactoryAttribute`.                                              |
| TTRESG070 | Error    | Multiple ObjectFactoryAttribute instances cannot specify overlapping serialization frameworks            | Ensure each serialization framework is used by only one `ObjectFactoryAttribute`.                                  |
| TTRESG078 | Error    | Object factories with a ref struct value type must not enable `UseWithEntityFramework` or `UseForModelBinding` | A ref struct, for example `ReadOnlySpan<char>` or `ReadOnlySpan<byte>`, cannot be used as the generic value type argument required by Entity Framework Core value converters or ASP.NET Core model binding, so such a configuration fails at runtime. Remove `UseWithEntityFramework = true` and `UseForModelBinding = true` from the ref-struct factory, or use a non-ref-struct value type (for example `string`) for that factory. A `ReadOnlySpan<char>` factory may still set `UseForSerialization = SerializationFrameworks.SystemTextJson`. |
| TTRESG108 | Warning  | Object factory with a ref struct value type is ignored by the configured serialization frameworks       | MessagePack and Newtonsoft.Json never use a ref-struct factory, and System.Text.Json uses one only for `ReadOnlySpan<char>`. The listed frameworks ignore the factory at runtime and fall back to the key-based conversion. Remove those flags from `UseForSerialization`, or use a non-ref-struct value type for the factory. |

### Internal Errors

These diagnostics indicate problems within the source generator itself and are not typically caused by user code.

| ID        | Severity | Title                                       | Guidance                                                                                                                   |
|-----------|----------|---------------------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| TTRESG097 | Error    | Error during analysis of referenced modules | Check that all referenced Thinktecture integration packages are compatible with the installed version of the core library. |
| TTRESG098 | Warning  | Error during code analysis                  | Report the issue if it persists. The error message contains details about the affected type.                               |
| TTRESG099 | Error    | Error during code generation                | Report the issue if it persists. The error message contains details about the affected type.                               |

### Internal API Usage

| ID         | Severity | Title                                              | Guidance                                                                                                                                                     |
|------------|----------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TTRESG1000 | Warning  | Internal Thinktecture.Runtime.Extensions API usage | Do not use types or members from the `Thinktecture.Internal` namespace. These are internal infrastructure APIs that may change or be removed without notice. |

### Switch/Map Usage

See also TTRESG046 in [General / Shared](#general--shared) for the requirement that `Switch`/`Map` arguments must be named.

| ID         | Severity | Title                                              | Guidance                                                                                                                                                     |
|------------|----------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| TTRESG1001 | Info     | Consider using a static lambda                     | Lambda passed to `Switch`/`Map` should be static. Use a static lambda to avoid unnecessary allocations, or use the state overload to pass captured variables explicitly. |

## Suppressing Diagnostics

If you need to suppress a specific diagnostic, you can use one of the following approaches:

**Using `#pragma` directives:**

```csharp
#pragma warning disable TTRESG048 // String-based Value Object needs equality comparer
[ValueObject<string>]
public partial class MyValueObject
{
   // ...
}
#pragma warning restore TTRESG048
```

**Using `[SuppressMessage]` attribute:**

```csharp
using System.Diagnostics.CodeAnalysis;

[SuppressMessage("ThinktectureRuntimeExtensionsAnalyzer", "TTRESG048")]
[ValueObject<string>]
public partial class MyValueObject
{
   // ...
}
```

> **Note:** TTRESG1000 uses a different category: `"ThinktectureRuntimeExtensionsInternalUsageAnalyzer"`.

**In `.editorconfig`:**

```ini
[*.cs]
dotnet_diagnostic.TTRESG048.severity = none
```

> **Note:** Suppressing Error-level diagnostics is generally not recommended, as these indicate conditions that will cause incorrect code generation or runtime failures.
