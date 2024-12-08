# Причины добавления своих коллекций

В Talkie (как и во многих других проектах) часто возникает необходимость создать коллекцию один раз, чтобы в дальнейшем её только перебирать. Кроме того, иногда требуется параллельно перебирать элементы в коллекции.

В .NET существуют стандартные типы данных для этих целей, такие как List, LinkedList и Array. У каждого из них есть свои преимущества и недостатки. Например, их скорость перебора через итераторы оставляет желать лучшего. Что касается добавления, то LinkedList медленный при переборе и не слишком быстрый при добавлении. Что касается List, то он потребляет многовато лишней оперативной памяти (из-за резервирования места для будущих элементов) и может вызывать шатеринг раз в некоторое время, когда внутренний массив пересоздаётся.

Что касается параллельного перебора элементов через Parallel класс, то стандартный Partitioner имеет универсальную реализацию для большинства коллекций, но для большей части коллекций, это можно сделать куда быстрее и равномернее распределяя направление разные потоки.

Исходя из того что написано выше, и чтобы решить эти проблемы, в Talkie были добавленные свои собственные коллекции, которые называются Sequences (последовательности). 

# Реализация последовательностей

Любая последовательность реализует интерфейс IReadOnlySequence, или ISequence. IReadOnlySequence позволяет только обращаться для чтения элементов из коллекции, а ISequence в добавок и добавлять их в нее.

IReadOnlySequence наследуется от IReadOnlyCollection и IParallelEnumerable инерфейсов. IParallelEnumerable интерфейс позволяет перебирать колекцию через один и тот же итератор в нескольких потоках одновременно.

В Talkie есть 2 основные последовательности - Sequence и FrozenSequence.

## Sequence

Sequence - это последовательность которая реализуется из сылочных под и позволяет добавлять элементы в конец, и перебирать их с начала. Наследуется от ISequence. является потокобезопасной только при переборе элементов. При добавлении элементов нужно использовать механизм блокировок, иначе есть риск потерять часть добавляемых элементов из-за гонки потоков.

Sequence чуть медленнее чем List, но в кучу раз быстрее чем LinkedList. Sequence при этом не выделяет лишней оперативной памяти и не имеет шатерингов. Элементы в нее добавляются всегда за одно и то же время.

## FrozenSequence

FrozenSequence - это последовательность которая хранит массив из элементов. При создании новой FrozenSequence, коллекция которая передается в нее дублируется в новый массив, который как раз она и хранит. Наследуется от IReadOnlySequence. является потокобезопасной полностью.

FrozenSequence в переборе быстрее любого массива, List, и тем более LinkedList. Она супер быстрая. Скорость перебора элементов в ней равна скорости перебора элементов в ReadOnlySpan, но при этом она никак не зависит от ref структур.

# Правильное использование последовательностей

Talkie содержит продвинутое API для использования последовательностей, чтобы достигать более быстрого, или простого результата в коде. Ниже будут написаны рекомендации, как это делать:

## Linq в последовательностей с не оригинальным типом

Может быть такая ситуация когда у нас есть последовательность, например с типом IReadOnlySequence:

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);
```

Если ее перебрать на прямую, мы получим куда более низкую производительность итератора в коде как ниже:

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);

foreach (var number in numbers) _ = number;
```

Рекомендуется пытаться кастить последовательность к оригинальному ее типу, каждый раз перед перебором (а еще лучше хранить ее в оригинальном типе):

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);

if (numbers is FrozenSequence castedNumbers)
{
    foreach (var number in castedNumbers) _ = number;
}
else
{
    foreach (var number in numbers) _ = number;
}
```

Это относится к всем LINQ методам!

Если мы не знаем точный типо последовательности, то нужно использовать Sequencing метод для LINQ операций:

```C#
IReadOnlySequence<int> numbers = new FrozenSequence<int>(1, 2, 3);

numbers.Sequencing().ForEach(number => _ number);
```

## Перебор FrozenSequence в асинхронном методе

Если мы захотим перебрать FrozenSequence в асинхронном методе, мы не сможем скомпилировать этот код:

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    foreach (var number in numbers) _ = number;
}
```

Есть несколько способов решить это проблему:

### Использовать ForEach метод (самый быстрый способ)

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    numbers.ForEach(number => _ number);
}
```

### Сделать каст к Enumerable

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    foreach (var number in numbers.AsEnumerable()) _ = number;
}
```

## Перечисление последовательности параллельно

Для того чтобы в Talkie перечислять последовательности параллельно, можно использовать как и стандартный Parallel.ForEach:

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    Parallel.ForEach(numbers, (number, _) => _ number);
    await Parallel.ForEachAsync(numbers, (number, _) => _ number);
}
```

Но лучше всего собственную реализация через Parallelize метод - она куда быстрее:

```C#
async Task Async()
{
    var numbers = new FrozenSequence<int>(1, 2, 3);

    numbers.Parallelize().ForEach((number, _) => _ number);
    await numbers.Parallelize().ForEachAsync((number, _) => _ number);
}
```

## Правильное создание FrozenSequence

Если вы хотите создать новую FrozenSequence, из компилируемой последовательности, используйте стандартный конструктор:

```C#
var numbers = new FrozenSequence<int>(1, 2, 3);
```

Вот так писать нельзя - FrozenSequence сохранит объект на прямую, не дублируя его!

```C#
var array = new int[] { 1, 2, 3 };
var numbers = new FrozenSequence<int>(array);

// ...

array[0] = 3;
```

Для таких ситуаций, как и при создании FrozenSequence не из массива, используйте метод From:

```C#
var array = new int[] { 1, 2, 3 };

var numbers = FrozenSequence<int>.From(array);

// ...

array[0] = 3;
```

Если вы хотите преобразовать один объект в FrozenSequence, используйте метод ToFrozenSequence (такой же есть для Sequence - ToSequence):

```C#
var array = new int[] { 1, 2, 3 };

var numbers = array.ToFrozenSequence();
```
