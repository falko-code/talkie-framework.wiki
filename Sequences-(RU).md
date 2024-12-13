## Причины добавления своих коллекций

В Talkie, как и во многих других проектах, часто возникает необходимость создать коллекцию один раз, чтобы в дальнейшем её только [итерировать](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-9.0). Кроме того, иногда требуется [параллельно](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=net-9.0) перебирать элементы в [коллекции](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-9.0).

В .NET существуют стандартные [типы данных](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-9.0) для этих целей, такие как [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0) и [Array](https://learn.microsoft.com/en-us/dotnet/api/system.array?view=net-9.0). У каждого из них есть свои преимущества и недостатки. Например, их скорость [перебора](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerator?view=net-9.0) через итераторы оставляет желать лучшего. [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0) особенно медленный при переборе и не слишком быстрый при добавлении. Что касается [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), то он потребляет лишнюю оперативную память (из-за резервирования места для будущих элементов) и может вызывать лаги, когда внутренний массив пересоздаётся.

Для [параллельного перебора](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=net-9.0) элементов через [Parallel](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel?view=net-9.0) класс стандартный [Partitioner](https://learn.microsoft.com/en-us/dotnet/api/system.collections.concurrent.partitioner-1?view=net-9.0) имеет универсальную реализацию для [большинства коллекций](https://learn.microsoft.com/en-us/dotnet/api/system.collections?view=net-9.0). Однако для ряда случаев можно достичь более высокой производительности, равномерно распределяя данные между потоками.

Чтобы решить эти проблемы, в Talkie были добавлены свои собственные коллекции, называемые [Sequences](https://github.com/falko-team/talkie-framework/tree/main/Sources/Falko.Talkie.Core/Sequences) (последовательности).

## Реализация последовательностей

Любая последовательность реализует интерфейс [IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) или [ISequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/ISequence.cs).

[IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) позволяет только читать элементы из коллекции.

[ISequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/ISequence.cs) вдобавок позволяет их добавлять.

[IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs) наследуется от [IReadOnlyCollection](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlycollection-1?view=net-9.0) и [IParallelEnumerable](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Concurrent/IParallelEnumerable.cs). Интерфейс [IParallelEnumerable](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Concurrent/IParallelEnumerable.cs) позволяет перебирать коллекцию одновременно в нескольких потоках.

В Talkie реализованы две основные последовательности: [Sequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/Sequence.cs) и [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs).

## Sequence

[Sequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/Sequence.cs) — это последовательность, которая позволяет добавлять элементы в конец и перебирать их с начала. Реализует интерфейс [ISequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/ISequence.cs).

Особенности:

- Потоко-безопасна только при переборе элементов. При добавлении элементов необходимо использовать блокировки, чтобы избежать гонок потоков.

- Чуть медленнее, чем [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0), но значительно быстрее, чем [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0).

- Не выделяет лишнюю память и не вызывает лагов при добавлении элементов.

## FrozenSequence

[FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs) — это последовательность, которая хранит массив из элементов. Она создаёт новый массив, копируя данные из переданной коллекции. Реализует интерфейс [IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs).

Особенности:

- Полностью потоко-безопасна.

- Очень быстрая при переборе — быстрее, чем любой массив, [List](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=net-9.0) или [LinkedList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.linkedlist-1?view=net-9.0).

- Скорость перебора сопоставима с [ReadOnlySpan](https://learn.microsoft.com/en-us/dotnet/api/system.readonlyspan-1?view=net-9.0), но она не зависит от ref-struct.

## Рекомендации по использованию последовательностей

1. **Использование LINQ в последовательностях**

Когда у нас есть последовательность с типом [IReadOnlySequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/IReadOnlySequence.cs), рекомендуется кастить её к оригинальному типу перед перебором. Например:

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

2. **Если точный тип неизвестен, используйте метод Sequencing**

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);

numbers.Sequencing().ForEach(number => _ = number);
```

3. **Перебор FrozenSequence в асинхронном методе**

При переборе [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs) в асинхронном методе можно использовать следующие подходы:

Метод [ForEach](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.From.cs) (самый быстрый способ):

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);
    
    numbers.ForEach(number => _ = number);
}
```

4. **Каст к Enumerable**

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    foreach (var number in numbers.AsEnumerable()) _ = number;
}
```

5. **Перечисление последовательности параллельно**

Для параллельного перебора используйте стандартный [Parallel.ForEach](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.parallel.foreach?view=net-9.0) или собственный метод Parallelize:

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    numbers.Parallelize().ForEach((number, _) => _ = number);
    await numbers.Parallelize().ForEachAsync((number, _) => _ = number);
}
```

6. **Правильное создание FrozenSequence**

При создании новой [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.cs) из статической последовательности используйте конструктор:

```C#
var numbers = new FrozenSequence<int>(1, 2, 3);
```

Чтобы избежать сохранения ссылки на исходный массив, используйте метод [From](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/FrozenSequence.From.cs):

```C#
var array = new int[] { 1, 2, 3 };

var numbers = FrozenSequence<int>.From(array);

array[0] = 0; // не изменяет numbers, а только array
```

7. Для преобразования объекта в [FrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/SequenceExtensions.ToFrozenSequence.cs) используйте метод [ToFrozenSequence](https://github.com/falko-team/talkie-framework/blob/main/Sources/Falko.Talkie.Core/Sequences/SequenceExtensions.ToFrozenSequence.cs):

```C#
var array = new int[] { 1, 2, 3 };

var numbers = array.ToFrozenSequence();
```