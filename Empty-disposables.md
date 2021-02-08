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