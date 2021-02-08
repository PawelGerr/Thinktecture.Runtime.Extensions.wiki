# Empty Actions

Convenience methods providing delegates of type `Action<..>` containing empty bodies (dummy methods).

```
public static void Main()
{
	MyMethod_1(Empty.Action); // provides MyMethod_1 with an empty "Action"
	MyMethod_2(Empty.Action); // provides MyMethod_2 with an empty "Action<string>"
}

private static void MyMethod_1(Action action)
{
	...
}

private static void MyMethod_2(Action<string> action)
{
	...
}

# Empty Disposables

Convenience methods for providing `IDisposable` and `IAsyncDisposable`

```
public IDisposable Method_1()
{
    return Empty.Disposable();
}

public static IAsyncDisposable Method_2()
{
   return Empty.AsyncDisposable();
}
```

* [Empty read-only Collections](Empty-ReadOnly-Collections)