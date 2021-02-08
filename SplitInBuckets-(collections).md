Extension method for `IEnumerable<T>`, `IReadOnlyCollection<T>` and `IReadOnlyList<T>` for splitting a collection in multiple buckets with a maximal size of `x`.

```C#
var collection = new[] { 1, 2, 3, 4, 5, 6 };
var buckets = collection.SplitInBuckets(bucketSize: 5);

// enumerates twice:
// 1) bucket is [ 1, 2, 3, 4, 5 ]
// 2) bucket is [ 6 ]
foreach (IReadOnlyList<int> bucket in buckets)
{
    // do something
}
```