Convenience methods providing empty collections like `IEnumerable`, `IReadOnlyList<T>`, `IReadOnlyDictionary<TKey, TValue>`, `ILookup<TKey, TValue>` and `IReadOnlySet<T>` (.NET 5).

## Usage

```
public static void Main()
{
	Method_1(Empty.Collection());
	Method_2(Empty.Collection<string>());
	Method_3(Empty.Collection<int>());
	Method_4(Empty.Collection<int>());

	Method_5(Empty.Dictionary<string, int>());
	Method_6(Empty.Lookup<string, int>());
	Method_7(Empty.Set<string>());
}

public static void Method_1(IEnumerable collection)
{
}

public static void Method_2(IEnumerable<string> collection)
{
}

public static void Method_3(IReadOnlyCollection<int> collection)
{
}

public static void Method_4(IReadOnlyList<int> collection)
{
}

public static void Method_5(IReadOnlyDictionary<string, int> dictionary)
{
}

public static void Method_6(ILookup<string, int> lookup)
{
}

// .NET 5
public static void Method_7(IReadOnlySet<string> set)
{
}
```