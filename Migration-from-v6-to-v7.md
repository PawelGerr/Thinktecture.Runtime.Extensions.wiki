# Smart Enums

* Use `SmartEnumAttribute<T>` instead of `EnumGenerationAttribute`
* Use `SmartEnumAttribute<T>` instead of `IEnum<T>`

```csharp
// OLD
[EnumGeneration(KeyPropertyName = "Name")]
public sealed partial class ProductCategory : IEnum<string>
{
   public static readonly ProductCategory Fruits = new("Fruits");
   public static readonly ProductCategory Dairy = new("Dairy");
}

// NEW
[SmartEnum<string>(KeyPropertyName = "Name")]
public sealed partial class ProductCategory
{
   public static readonly ProductCategory Fruits = new("Fruits");
   public static readonly ProductCategory Dairy = new("Dairy");
}
```

* Use `SmartEnumAttribute<T>(IsValidatable = true)` instead of `IValidatableEnum<T>`

```csharp
// OLD
public sealed partial class ProductCategory : IValidatableEnum<string>
{
   public static readonly ProductCategory Fruits = new("Fruits");
   public static readonly ProductCategory Dairy = new("Dairy");
}

// NEW
[SmartEnum<string>(IsValidatable = true)]
public sealed partial class ProductCategory
{
   public static readonly ProductCategory Fruits = new("Fruits");
   public static readonly ProductCategory Dairy = new("Dairy");
}
```

# Value Objects

* Use `ValidationError` instead of `ValidationResult`
* Alternatively, implement your own class to be used for validations (see [custom type for validation errors](https://github.com/PawelGerr/Thinktecture.Runtime.Extensions/wiki/Value-Objects#custom-type-for-validation-errors) for more information)

```csharp
// OLD
[ValueObject] 
public sealed partial class Boundary 
{ 
   public decimal Lower { get; } 
   public decimal Upper { get; } 
 
   static partial void ValidateFactoryArguments(ref ValidationResult? validationResult, ref decimal lower, ref decimal upper) 
   { 
      if (lower <= upper) 
         return; 
 
      validationResult = new ValidationResult($"Lower boundary '{lower}' must be less than upper boundary '{upper}'", 
                                              new[] { nameof(Lower), nameof(Upper) }); 
   } 
} 

// NEW
 
[ValueObject] 
public sealed partial class Boundary 
{ 
   public decimal Lower { get; } 
   public decimal Upper { get; } 
 
   static partial void ValidateFactoryArguments(ref ValidationError? validationError, ref decimal lower, ref decimal upper) 
   { 
      if (lower <= upper) 
         return; 
 
      validationError = new ValidationError($"Lower boundary '{lower}' must be less than upper boundary '{upper}'"); 
   } 
} 
```
