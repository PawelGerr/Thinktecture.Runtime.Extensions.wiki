# The docs are incomplete yet

This library provides some types and Roslyn Source Generators for implementation of immutable value types. The library comes with some Roslyn Analyzers and Code Fixes to guide the software developer through the implementation.
Furthermore, additional Nuget packages add support for `System.Text.Json`, `Newtonsoft.Json`, `MessagePack`, `Entity Framework Core` and `ASP.NET Core Model Binding`.

## Requirements

* TargetFramework: .NET Standard 2.1 or higher (like .NET Core 3.1, .NET 5)
* Language version: C# 9.0

## Getting started

Required Nuget package: [![Thinktecture.Runtime.Extensions](https://img.shields.io/nuget/vpre/Thinktecture.Runtime.Extensions.svg?maxAge=60&label=Thinktecture.Runtime.Extensions)](https://www.nuget.org/packages/Thinktecture.Runtime.Extensions/)

The immutable value types described here are devided in 2 groups for different use cases and having different features:
* Simple value types are types with 1 field/property, which share a lot of features with an [enum-like class (a.k.a smart enum)](Enum-like-classes-(a.k.a-smart-enums))
* Complex value types are types with 2 or more fields/properties

### Simple value types

A simple value type has 1 field/property only, i.e., it is kind of *wrapper* for another (primitive) type. The use case is to prevent creation of values/instances which are considered invalid according to your *business rules*.

The most basic example is a `class` or a `readonly struct` having the `ValueTypeAttribute` and 1 field/property. This example probably is not of much use because it is lacking any validation, but is a good starting point.

> The only property or field of a simple value type (like `Value` in example below) will be called the **key member** from now on.

```C#
[ValueType]
public partial class ProductName
{
   public string Value { get; }

   // The member can be a private readoly field as well
   //private readonly string _value;
}
```