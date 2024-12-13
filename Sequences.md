## Reasons for Adding Custom Collections

In Talkie, as in many other projects, there is often a need to create a collection once and then only [iterate](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-9.0) over it in the future. Additionally, sometimes it's necessary to [parallelize](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=net-9.0) the iteration of elements in a [collection](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-9.0).

In .NET, there are standard [data types](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-9.0) for these purposes, such as [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0), and [Array](https://learn.microsoft.com/en-us/dotnet/api/system.array?view=net-9.0). Each of them has its advantages and disadvantages. For example, their iteration speed via iterators leaves much to be desired. [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0) is especially slow when iterating and not very fast when adding. As for [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), it consumes excess memory (due to reserving space for future elements) and can cause lags when the internal array is recreated.

For [parallel iteration](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=net-9.0) of elements via the [Parallel](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=net-9.0) class, the standard [Partitioner](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.partitioner-1?view=net-9.0) has a universal implementation for [most collections](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-9.0). However, for certain cases, it is possible to achieve higher performance by evenly distributing the data between threads.

To address these issues, custom collections called [Sequences](https://github.com/falko-team/talkie-framework/tree/main/Sources/Falko.Talkie.Core/Sequences) (sequences) were added to Talkie.

## Sequence Implementation

Any sequence implements the [IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) or [ISequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/ISequence.cs) interface.

[IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) allows only reading elements from the collection.

[ISequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/ISequence.cs) additionally allows adding them.

[IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) inherits from [IReadOnlyCollection](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1?view=net-9.0) and [IParallelEnumerable](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Concurrent/IParallelEnumerable.cs). The [IParallelEnumerable](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Concurrent/IParallelEnumerable.cs) interface allows iterating over the collection in multiple threads simultaneously.

Two main sequences are implemented in Talkie: [Sequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/Sequence.cs) and [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs).

## Sequence

[Sequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/Sequence.cs) is a sequence that allows adding elements to the end and iterating over them from the beginning. It implements the [ISequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/ISequence.cs) interface.

Features:

- Thread-safe only when iterating over elements. When adding elements, locks must be used to avoid race conditions.
  
- Slightly slower than [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), but much faster than [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0).

- Does not allocate unnecessary memory and does not cause lags when adding elements.

## FrozenSequence

[FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs) is a sequence that stores an array of elements. It creates a new array by copying data from the provided collection. It implements the [IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) interface.

Features:

- Fully thread-safe.

- Extremely fast when iterating — faster than any array, [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), or [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0).

- Iteration speed is comparable to [ReadOnlySpan](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=net-9.0), but it does not depend on ref-struct.

## Sequence Usage Recommendations

1. **Using LINQ with Sequences**

When we have a sequence of type [IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs), it is recommended to cast it to the original type before iterating. For example:

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);

if (numbers is FrozenSequence<int> castedNumbers)
{
    foreach (var number in castedNumbers) _ = number;
}
else
{
    foreach (var number in numbers) _ = number;
}
```

2. **If the exact type is unknown, use the Sequencing method**

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);

numbers.Sequencing().ForEach(number => _ = number);
```

3. **Iterating over FrozenSequence in an Async Method**

When iterating over a [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs) in an async method, the following approaches can be used:

The [ForEach](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.From.cs) method (the fastest way):

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);
    
    numbers.ForEach(number => _ = number);
}
```

4. **Casting to Enumerable**

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    foreach (var number in numbers.AsEnumerable()) _ = number;
}
```

5. **Enumerating the sequence in parallel**

For parallel iteration, use the standard [Parallel.ForEach](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.foreach?view=net-9.0) or the custom Parallelize method:

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    numbers.Parallelize().ForEach((number, _) => _ = number);
    await numbers.Parallelize().ForEachAsync((number, _) => _ = number);
}
```

6. **Properly Creating a FrozenSequence**

When creating a new [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs) from a static sequence, use the constructor:

```C#
var numbers = new FrozenSequence<int>(1, 2, 3);
```

To avoid keeping a reference to the original array, use the [From](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.From.cs) method:

```C#
var array = new int[] { 1, 2, 3 };

var numbers = FrozenSequence<int>.From(array);

array[0] = 0; // does not change numbers, only array
```

7. To convert an object into a [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/SequenceExtensions.ToFrozenSequence.cs), use the [ToFrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/SequenceExtensions.ToFrozenSequence.cs) method:

```C#
var array = new int[] { 1, 2, 3 };

var numbers = array.ToFrozenSequence();
```