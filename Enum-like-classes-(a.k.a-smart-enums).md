* [Getting started](#getting-started)
  * [What you implement](#what-you-implement)
  * [What is implemented for you](#what-is-implemented-for-you)
  * [`IEnum<T>` vs `IValidatableEnum<T>`](#ienumt-vs-ivalidatableenumt)
  * [Adding behavior](#adding-behavior)
* [Customizing](#customizing)
  * [Validation of the constructor arguments](#validation-of-the-constructor-arguments)
  * [Changing the key property name](#changing-the-key-property-name)
  * [Custom key comparer](#custom-key-comparer)
  * [Extension of the enumeration](#extension-of-the-enumeration)

These library provides some types and Roslyn Source Generators for implementation of feature-rich enumerations. The library comes with some Roslyn Analyzers and Code Fixes to guide you through the implementation.  
Furthermore, additional Nuget packages add support for `System.Text.Json`, `Newtonsoft.Json`, `MessagePack`, `Entity Framework Core` and `ASP.NET Core Model Binding`.

## Getting started

Required nuget package: [![Thinktecture.Runtime.Extensions](https://img.shields.io/nuget/vpre/Thinktecture.Runtime.Extensions.svg?maxAge=60&label=Thinktecture.Runtime.Extensions)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions/)

Simple enumeration without custom properties and methods. The enumeration has a key-property of type `string`. A key property is kind of underlying-type which brings a lot of benefits (shown below). The key property can be of any type.

## What you implement

```C#
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new("Housewares");
}
```

## What is implemented for you

Behind the scenes a Roslyn Source Generator, which comes with `Thinktecture.Runtime.Extensions`, generates additional code. Some of the basic features that are now available are ...

```C#
// a private constructor which takes the key and additional members (if we had any)
public static readonly ProductType Groceries = new("Groceries");

// getting all known product types
IReadOnlyList<ProductType> allTypes = ProductType.Items;

// getting a product type with specific name, i.e. key
ProductType productType = ProductType.Get("Groceries");

// dictionary-style :)
bool found = ProductType.TryGet("Groceries", out ProductType productType);

// implicit conversion to the type of the key
string key = ProductType.Groceries; // "Groceries"

// explicit conversion from the type of the key to enumeration
ProductType productType = (ProductType)"Groceries";

// Equality comparison with 'Equals' 
// which compares the keys using default or custom 'IEqualityComparer<T>'
bool equal = ProductType.Groceries.Equals(ProductType.Groceries);

// Equality comparison with '==' and '!='
bool equal = ProductType.Groceries == ProductType.Groceries;
bool notEqual = ProductType.Groceries != ProductType.Groceries;

// Hash code
int hashCode = ProductType.Groceries.GetHashCode();

// 'ToString' implementation
string key = ProductType.Groceries.ToString(); // "Groceries"

// Accessing the key property directly
string key = ProductType.Groceries.Key; // "Groceries"
```

Additionally, the source generator implements a `TypeConverter` which are used by some libraries/frameworks like JSON serialization or ASP.NET Core Model Binding.

```C#
var typeConverter = TypeDescriptor.GetConverter(typeof(ProductType));

string key = (string)typeConverter.ConvertTo(ProductType.Groceries, typeof(string)); // "Groceries"
ProductType productType = (ProductType)typeConverter.ConvertFrom("Groceries"); // ProductType.Groceries
```

## `IEnum<T>` vs `IValidatableEnum<T>`

When working with plain C# enums then we may cast virtually any number to the type of enum. By doing so, we can end up working with invalid items which may lead to bugs.

```C#
// plain C# enum
public enum MyEnum
{
   Groceries = 1,
   Housewares = 2
}

// "myEnum" is an invalid/unknown item
MyEnum myEnum = (MyEnum)42;
bool isDefined = Enum.IsDefined(myEnum); // false
```

Usualy, having invalid enumeration items is not a requirement, that's why an implementation of `IEnum<T>` provides no means to create an invalid item. Still, there are use cases where you might want to create an invalid item for later analysis. One of such use cases could be parsing a CSV file, which may contain invalid data. Using an implementation of `IEnum<T>`, like our `ProductTyp`, would lead to a `KeyNotFoundException` when trying to convert a `string` to a `ProductType`.

```C#
// throws KeyNotFoundException
ProductType productType = ProductType.Get("SomeValue");

// identical outcome as the line above
ProductType productType = (ProductType)"SomeValue";
```

The solution in such use cases is to use `IValidatableEnum<T>` instead of `IEnum<T>`. A *validatable* enumeration offers not only the same features as `IEnum<T>` but provides
* additional property `bool IsValid` for checking the validity
* additional (guard) method `void EnsureValid()` which throws an `InvalidOperationException` if item is not valid
* implements `System.ComponentModel.DataAnnotations.IValidatableObject` which is being used by some libraries/frameworks like ASP.NET Core model-state validation

Simple implementation of an `IValidatableEnum<T>`:

```C#
public partial class OtherProductType : IValidatableEnum<string>
{
   public static readonly OtherProductType Groceries = new("Groceries");
   public static readonly OtherProductType Housewares = new("Housewares");
}
```

Creation of an invalid item is now possible.

```C#
OtherProductType productType = OtherProductType.Get("SomeValue");

string key = productType.Key; // "SomeValue"
bool isValid = productType.IsValid; // false
productType.EnsureValid(); // throws InvalidOperationException
```

The creation of invalid items is done by the method `CreateInvalidItem` which is implemented by the source generator. For more control it is possible to provide own implementation. There are 2 important conditions:
* the `key` must not be changed, so it is equal to a valid item. For example, don't change `"SomeValue"` to `"Groceries"`.
* the second constructor argument `isValid` must always be `false`, i.e. don't try to make an invalid item to a valid item.

```C#
public partial class OtherProductType : IValidatableEnum<string>
{
   public static readonly OtherProductType Groceries = new("Groceries");
   public static readonly OtherProductType Housewares = new("Housewares");

   private static OtherProductType CreateInvalidItem(string key)
   {
      return new(key: key, isValid: false);
   }
}
```

## Adding behavior

The enum-like classes really shine when the enumeration item has to provide additional data (fields/properties) or specific behavior (methods). With plain C# enum there is no other way as to use `if-else` or `switch-case` clauses. Having a class like the `ProductType`, we can add further fields, properties and methods as to any class.

The example from above has an additional read-only property `RequiresFoodVendorLicense`. The value of this new property must be provided via the constructor.

```C#
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries", requiresFoodVendorLicense: true);
   public static readonly ProductType Housewares = new("Housewares", requiresFoodVendorLicense: false);

   public bool RequiresFoodVendorLicense { get; }
}
```

Adding a method, which provides the same behavior for all items, requires no special treatment. The method may have any method arguments and any return type.

```C#
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new("Housewares");

   // provides the same behavior for all items
   public void Do()
   {
      // do something
   }
}
```

If different items must provide different implementations then we have (at least) 2 options:
* using delegates (`Func<T>`, `Action`, etc)
* using derived private classes, i.e. inheritance

Option 1: using delegates

```C#
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries", DoForGroceries);
   public static readonly ProductType Housewares = new("Housewares", Empty.Action);

   private readonly Action _do;

   public void Do()
   {
      _do();
   }

   private static void DoForGroceries()
   {
      // do something
   }
}
```

Option 2: inheritance

```C#
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new HousewaresProductType();

   public virtual void Do()
   {
      // do default stuff
   }

   private class HousewaresProductType : ProductType
   {
      public HousewaresProductType()
         : base("Housewares")
      {
      }

      /// <inheritdoc />
      public override void Do()
      {
         // do something else - or not
      }
   }
}
```

# Customizing

Due to the fact, that the code is generated *on-the-fly* we can customize virtually anything. Following customization options are currently available.

## Validation of the constructor arguments

Although the constructor is implemented by the source generator, still, the arguments can be validated in the `partial` method `ValidateConstructorArguments`. Please note, that the key must never be `null`.

```C#
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new("Housewares");

   static partial void ValidateConstructorArguments(ref string key)
   {
      if (String.IsNullOrWhiteSpace(key))
         throw new Exception("Key cannot be empty.");

      key = key.Trim();
   }
}
```

A *validatable* enum gets an additional parameter `bool isValid` which is an indication what kind of item is being created. That way the validation may pass (but doesn't have to) invalid input if an invalid item is being created.

```C#
public partial class ProductType : IValidatableEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new("Housewares");

   static partial void ValidateConstructorArguments(ref string key, bool isValid)
   {
      if (!isValid)
         return;

      if (String.IsNullOrWhiteSpace(key))
         throw new Exception("Key cannot be empty.");

      key = key.Trim();
   }
}
```

## Changing the key property name

The key property name is `Key` be default. Use the `EnumGenerationAttribute` to change the property name to something else.

```C#
[EnumGeneration(KeyPropertyName = "Name")]
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new("Housewares");
}
```

The key property is now called `Name` instead of `Key`.

```C#
string name = ProductType.Groceries.Name; // "Groceries"
```

## Custom key comparer

By default the source generator is using the comparer `EqualityComparer<T>.Default` for all types except `string`. If the key is a `string` then the comparer `StringComparer.OrdinalIgnoreCase` is being used.

> The reason a `string`-based enumeration is not using `EqualityComparer<T>.Default` is because I haven't encountered a use case where the comparison of enumeration names must be performed case-sensitive.

The provided `KeyComparer` must be a `static` field or property accessible by the enumeration.

```C#
[EnumGeneration(KeyComparer = nameof(_keyComparer))]
public partial class ProductType : IEnum<string>
{
   private static readonly IEqualityComparer<string> _keyComparer = StringComparer.InvariantCultureIgnoreCase;

   public static readonly ProductType Groceries = new("Groceries");
   public static readonly ProductType Housewares = new("Housewares");
}
```

## Extension of the enumeration

This feature allows to create a new enumeration which takes over the items (incl. behavior) from an existing enumeration. Besides the *inherited* items, the new enumeration can have additional items.

> This feature comes with some limitations, like disallowance of `virtual/abstract` members. Use this feature if you really need it.

Now assume, the enumeration `ProductType` will be our *base implementation* of a product type. To make it extensible, we have to use the `EnumGenerationAttribute` to set `IsExtensible` to `true`.
A `public` member like `RequiresFoodVendorLicense` doesn't require any further treatment to be accessible in other classes. But, a `private` member like `_do` requires a mapping to another `public` member which reflects the behavior of `_do` and is of the same/similar type. The mapping is specified via `EnumGenerationMemberAttribute`.

```C#
[EnumGeneration(IsExtensible = true)]
public partial class ProductType : IEnum<string>
{
   public static readonly ProductType Groceries = new("Groceries", requiresFoodVendorLicense: true, DoForGroceries);
   public static readonly ProductType Housewares = new("Housewares", requiresFoodVendorLicense: false, Empty.Action);

   public bool RequiresFoodVendorLicense { get; }

   [EnumGenerationMember(MapsToMember = nameof(Do))]
   private readonly Action _do;

   public void Do()
   {
      _do();
   }

   private static void DoForGroceries()
   {
      // do something
   }
}
```

Further assume, we have a customer-specific project which is using the `ProductType` but needs an additional product type `Special`. To achieve the desired result we create a new class `SpecialProductType`, derive from the `ProductType` and flag it with the `EnumGenerationAttribute`. Afterward the new item `Special` is defined.

> Please note that the type of `Special` is `SpecialProductType` and not `ProductType`.

```C#
[EnumGeneration]
public sealed partial class SpecialProductType : ProductType
{
   public static readonly SpecialProductType Special = new("Special", requiresFoodVendorLicense: false, DoForSpecial);

   private static void DoForSpecial()
   {
      // do something
   }
}
```

Behind the scenes the Roslyn source generator will implement the remaining 2 items from the base enumeration `ProductType`. The state/behavior of these 2 items is taken over to the new *clones*.
The generated code of these 2 *clones* looks like:

```C#
public new static readonly SpecialProductType Groceries = new(ProductType.Groceries.Key, 
                                                              ProductType.Groceries.RequiresFoodVendorLicense,
                                                              ProductType.Groceries.Do);
public new static readonly SpecialProductType Housewares = new(ProductType.Housewares.Key,
                                                               ProductType.Housewares.RequiresFoodVendorLicense,
                                                               ProductType.Housewares.Do);
```

Although the items `SpecialProductType.Groceries` and `SpecialProductType.Housewares` are clones, still, they behave the same way as the *originals*. Furthermore, due to inheritance, any existing code accepting an instance of `ProductType` will accept an instance of `SpecialProductType`.
Additionally, the equality comparison of the base item with its clone are adjusted so it yields `true`.

```C#
var equal = (SpecialProductType.Groceries == ProductType.Groceries); // true

var equal2 = SpecialProductType.Groceries.Equals(ProductType.Groceries); // true
var equal3 = ProductType.Groceries.Equals(SpecialProductType.Groceries); // true
```


# Old docs below - update in progress :)


## Support for [Entity Framework Core](https://docs.microsoft.com/en-us/ef/core/) and [ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core) ([Newtonsoft.Json](https://www.newtonsoft.com/json))
* [Integration with Entity Framework Core](#Integration-with-Entity-Framework-Core)
* [JSON Converter for System.Text.Json](#json-converter-for-systemtextjson)
* [JSON Converter for Newtonsoft.Json](#json-converter-for-newtonsoftjson)
* [Integration with ASP.NET Core](#integration-with-aspnet-core)

## Features
* The key of the enumeration can be of any type (not just a number or string)
* The enumeration can provide custom key equality comparer
* The enumeration can have arbitrary properties and methods
* No public nor default constructor required
* Control over creation of *invalid* items
* An item has an indication whether it is valid or not.
	* Especially useful when fetching (invalid) data from a database or external data provider (like web services)
 	* Alternative way would be to throw an exception when trying to *deserialize* an invalid item but it turned out to be inpractical in real-worlds projects.
* Easy querying for all (valid) enumeration items
* Fast lookup for an enumeration item having the key
* The enumeration can be converted to the type of the key and vice versa by libraries that are using the [TypeConverter](https://msdn.microsoft.com/en-us/library/system.componentmodel.typeconverter) internally like [Newtonsoft.Json](https://www.newtonsoft.com/json) or model binder of [ASP.NET Core MVC / Web API](https://docs.microsoft.com/en-us/aspnet/core/mvc/models/model-binding) (see [samples](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/tree/master/samples))
* Seamless integration with Entity Framework Core by using [Value Conversions](https://docs.microsoft.com/en-us/ef/core/modeling/value-conversions) (see [samples](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/tree/master/samples))

## Example
The enumeration `ProductCategory` has a key of type `string` and has no custom members.

```
public class ProductCategory : Enum<ProductCategory>
{
	public static readonly ProductCategory Fruits = new ProductCategory("Fruits");
	public static readonly ProductCategory Dairy = new ProductCategory("Dairy");

	private ProductCategory(string key)
		: base(key)
	{
	}

	protected override ProductCategory CreateInvalid(string key)
	{
		return new ProductCategory(key);
	}
}
```

The enumeration `ProductGroup` has a key of type `int`, 2 custom properties and 1 method.

```
public class ProductGroup : Enum<ProductGroup, int>
{
	public static readonly ProductGroup Apple = new ProductGroup(1, "Apple", ProductCategory.Fruits);
	public static readonly ProductGroup Orange = new ProductGroup(2, "Orange", ProductCategory.Fruits);

	public string DisplayName { get; }
	public ProductCategory Category { get; }

	private ProductGroup(int key, string displayName, ProductCategory category)
		: base(key)
	{
		DisplayName = displayName;
		Category = category;
	}

	// custom method
	public SomeResult Do(SomeDependency dependency)
	{
		EnsureValid(); // "Do()" is not allowed for invalid items

		// do something
	
		return new SomeResult();
	}

	protected override ProductGroup CreateInvalid(int key)
	{
		// the values can be anything you like except for the key,
		// the key must not be null
		return new ProductGroup(key, "Unknown product group", ProductCategory.Get("Unknown"));
	}
}
```

## API

* Getting all valid enumeration items

```
// [Fruits, Dairy]
var categories = ProductCategory.GetAll();
```

* Getting specific enumeration item

```
/**** Key is valid ****/

// Fruits
var category = ProductCategory.Get("Fruits");

/**** Key is unknown ****/

var unknownCategory = ProductCategory.Get("Grains");
// unknownCategory.Key -> "Grains"
// unknownCategory.isValid -> false
```

* Getting specific enumeration item if a valid one exists

```
if (ProductCategory.TryGet("Fruits", out var fruits))
	logger.Information("Category {category} with TryGet found", fruits);
```

* Implicit conversion to the type of the key

```
string keyOfTheCategory = category;
```

* Ensure validity (convenience method)

```
// Throws "InvalidOperationException" if not valid
category.EnsureValid();
```

## Implementation Guidelines and Recommendations
* All items must be `public static readonly` fields.
* The constructur should not be `public`.
* The class should be `sealed`.
* The method `CreateInvalid` must not return `null`.
* The method `CreateInvalid` should be considered as a `static` method because the keyword `this` will be `null`. 
* The `KeyEqualityComparer` may be changed once and in static constructor only. The default comparer of `Enum<TEnum, TKey>` is `EqualityComparer<TKey>.Default` and `StringComparer.OrdinalIgnoreCase` of `Enum<TEnum>`.
* The generic parameter `TEnum` must be the type of currently implementing enumeration, i.e. `class MyEnum : Enum<MyEnum>`.
* The enumeration items should be immutable, i.e. all properties/fields must be initialized in constructor
* All data required by the constructor must be known during compile time, i.e. no database lookups, http request etc. should be necessary to initialize an enumeration item.
  * If some logic requires an external dependency known at runtime only then make a method and provide it as a parameter.
  * The implementation should be as simple as possible, complex logic should be moved to its own class

## Integration with Entity Framework Core
[![Thinktecture.Runtime.Extensions.EntityFrameworkCore](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.EntityFrameworkCore.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.EntityFrameworkCore)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.EntityFrameworkCore/)

Provides a [Value Converter](https://docs.microsoft.com/en-us/ef/core/modeling/value-conversions) for `Enum<T>`.

> EF Core 2.x: This library addresses one of the limitations the value converter have. Read [Entity Framework Core: Improved Value Conversion Support](https://weblogs.thinktecture.com/pawel/2019/08/entity-framework-core-improved-value-conversion-support.html) to get more information. EF Core 3.0 doesn't need anything else besides the value converter.

The property `Category` of type `ProductCategory` is going to be persisted as a `string` in the database on `INSERT` and `UPDATE` and will be converted back to `ProductCategory` on `SELECT` automatically.

Samples: [Thinktecture.Runtime.Extensions.EntityFrameworkCore.Samples](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/tree/master/samples/Thinktecture.Runtime.Extensions.EntityFrameworkCore.Samples)

```
public class ProductsDbContext : DbContext
{
        ...
	public DbSet<Product> Products { get; set; }

	protected override void OnModelCreating(ModelBuilder modelBuilder)
	{
		...

		modelBuilder.Entity<Product>()
			    .Property(p => p.Category)
                            // ProductCategory derives from Enum<T>, i.e. it is string-based
                            // so there is no need to specify the type of the key
			    .HasConversion(new EnumValueConverter<ProductCategory>());

                // if 'Product' would have a property of type 'ProductGroup' (an int-based enum)
                modelBuilder.Entity<Product>()
			    .Property(p => p.Group)
                            // provide the type of the key as 2nd generic argument
			    .HasConversion(new EnumValueConverter<ProductGroup, int>());
	}
}
```

EF Core 2.x only: To improve support for "constant" parameters use `AddEnumSupport` on your `DbContextOptionsBuilder`. 
After that the filtering for enums is done on the database instead of in memory.

```
DbContextOptionsBuilder<ProductsDbContext> builder = ...;

builder
      // configure the options builder the usual way like calling
      //.UseSqlServer()
        .AddEnumSupport()

--------------------------------------------------------------

var products = await ctx.Products
                        .Where(p => p.Category == ProductCategory.Fruits)
                        .ToListAsync();
```

## JSON Converter for System.Text.Json
[![Thinktecture.Runtime.Extensions.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json/)

Provides a JSON Converter for [System.Text.Json](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Json).

Samples: [Thinktecture.Runtime.Extensions.AspNetCore.Samples](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/tree/master/samples/Thinktecture.Runtime.Extensions.AspNetCore.Samples)

## JSON Converter for Newtonsoft.Json
[![Thinktecture.Runtime.Extensions.Newtonsoft.Json](https://img.shields.io/nuget/v/Thinktecture.Runtime.Extensions.Newtonsoft.Json.svg?maxAge=60&label=Thinktecture.Runtime.Extensions.Newtonsoft.Json)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions.Newtonsoft.Json/)

Provides a JSON Converter to workaround the [concurrency issue in the .NET (Core) Framework](https://github.com/dotnet/corefx/issues/38875) and adds better support for non-string-based enums.

Samples: [Thinktecture.Runtime.Extensions.Newtonsoft.Json.AspNetCore.Samples](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/tree/master/samples/Thinktecture.Runtime.Extensions.Newtonsoft.Json.AspNetCore.Samples)

> Remarks: If the JSON Converter is **not** used then the keys will be (de)serializes as a `string`.

## Integration with ASP.NET Core

The JSON Converter can be registered globally during the setup of the `WebHost`.

```
IWebHostBuilder builder = ...;

builder.ConfigureServices(services =>
                          {
                             services.AddControllers()
                                     // ASP.NET Core 3.0 with default JSON serializer (System.Text.Json)
                                     .AddJsonOptions(options => options.JsonSerializerOptions.Converters.Add(new EnumJsonConverterFactory()))
                                    
                                     // ASP.NET Core 3.0 with Newtonsoft.Json serializer
                                     .AddNewtonsoftJson(options => options.SerializerSettings.Converters.Add(new EnumJsonConverter()));
                          })
```

Alternatively, you can flag your implementation with the `JsonConverterAttribute` and use the generic version of `EnumJsonConverter<TEnum>` or `EnumJsonConverter<TEnum,TKey>`.

```
// string-based
[JsonConverter(typeof(EnumJsonConverter<MyEnum>))]
public class MyEnum : Enum<MyEnum>
{
}

// non-string-based
[JsonConverter(typeof(EnumJsonConverter<MyEnum, int>))]
public class MyEnum : Enum<MyEnum, int>
{
}
```