# List集合

[C#集合篇之--列表List＜T＞](https://blog.csdn.net/weixin_44741471/article/details/118309020)

[C# List（列表）](https://www.cainiaojc.com/csharp/csharp-list.html)

List 是 C# 中的一种常用集合类型，它提供了动态可变长度的数组。List 可以存储多个元素，并且能够按照索引访问和修改其中的元素。

List 集合的基本语法如下：
```csharp
List<T> list = new List<T>();
```
其中，`List<T>` 表示一个 List 集合，`T` 是指定的元素类型。可以使用 `new List<T>()` 创建一个空的 List 集合，然后通过调用集合的方法来添加、删除和访问元素。

List 集合有许多应用场景，例如：
- 在需要动态增长的数组场景下，List 提供了便利的添加和删除元素的功能。
- 在需要按照索引访问和修改元素的场景下，List 提供了方便的方法。
- 在需要对元素进行排序、查找和过滤的情况下，List 可以提供便捷的操作。

在使用 List 集合时，需要注意以下事项：
- List 集合的索引是从 0 开始的，访问和修改元素时需要确保索引在合法的范围内，否则会导致 `ArgumentOutOfRangeException` 错误。
- List 是动态可变长度的数组，可以通过 `Add` 方法添加元素，但是添加元素时需要注意不要超出 List 的容量限制，否则会导致 `OutOfMemoryException` 错误。
- 当需要移除元素时，可以使用 `Remove` 或 `RemoveAt` 方法，但要注意需要确保要移除的元素存在于 List 中，否则会导致 `InvalidOperationException` 错误。
- 在多线程环境中使用 List 时，需要注意进行适当的线程同步或使用线程安全的集合类型。

下面是一些可能出现的错误和解决方法的示例：

1. OutOfMemoryException 错误：
```csharp
List<int> list = new List<int>();
for (int i = 0; i < int.MaxValue; i++)
{
    list.Add(i);
}
// 解决方法是使用合适的数据结构或限制 List 的容量。
```

2. ArgumentOutOfRangeException 错误：
```csharp
List<string> list = new List<string>();
list.Add("Apple");
string fruit = list[10];
// 解决方法是使用合法的索引访问 List 或检查索引是否在合法的范围内。
```

3. InvalidOperationException 错误：
```csharp
List<int> list = new List<int>() { 1, 2, 3 };
bool removed = list.Remove(4);
// 解决方法是确保要移除的元素存在于 List 中。
```

希望以上示例能够帮助你理解 List 集合的基本语法、应用场景和注意事项。在实际应用中，还可以根据具体要求使用 List 提供的各种方法来操作集合中的元素。

***
与 List 集合相关的方法和类有很多，下面是一些常用的方法和类，以及相关的示例：

1. List<T> 类：List<T> 类表示一个动态可变长度的数组，并提供了一系列的方法来添加、删除、访问和修改元素。例如：
```csharp
List<string> fruits = new List<string>();
fruits.Add("Apple");      // 添加元素
fruits.Add("Banana");
fruits.Add("Orange");

string firstFruit = fruits[0];   // 获取索引处的元素
Console.WriteLine(firstFruit);   // 输出: Apple

fruits.RemoveAt(1);      // 移除索引处的元素
Console.WriteLine(fruits.Count);   // 输出: 2 （集合中的元素个数）
```

2. Add 方法：List 提供的 Add 方法可以向集合中添加元素。例如：
```csharp
List<int> numbers = new List<int>() { 1, 2, 3 };
numbers.Add(4);
Console.WriteLine(numbers.Count);   // 输出: 4
```

3. Remove 方法：List 提供的 Remove 方法可以移除指定的元素。例如：
```csharp
List<string> animals = new List<string>() { "Dog", "Cat", "Elephant" };
bool removed = animals.Remove("Cat");
Console.WriteLine(removed);   // 输出: true
Console.WriteLine(animals.Count);   // 输出: 2
```

4. Count 属性：List 的 Count 属性表示集合中的元素个数。例如：
```csharp
List<int> numbers = new List<int>() { 1, 2, 3 };
int count = numbers.Count;
Console.WriteLine(count);   // 输出: 3
```

5. Sort 方法：List 提供的 Sort 方法可以对集合中的元素进行排序。例如：
```csharp
List<int> numbers = new List<int>() { 3, 1, 2 };
numbers.Sort();
foreach (int number in numbers)
{
    Console.WriteLine(number);
}
// 输出:
// 1
// 2
// 3
```

6. Find 方法：List 提供的 Find 方法可以根据指定条件查找符合条件的元素。例如：
```csharp
List<int> numbers = new List<int>() { 10, 20, 30, 40, 50 };
int foundNumber = numbers.Find(n => n > 30);
Console.WriteLine(foundNumber);   // 输出: 40
```

7. Clear 方法：List 的 Clear 方法可以清空集合中的所有元素。例如：
```csharp
List<string> fruits = new List<string>() { "Apple", "Banana", "Orange" };
fruits.Clear();
Console.WriteLine(fruits.Count);   // 输出: 0
```

这些方法和类只是 List 集合提供的一小部分功能，你可以根据实际需求在编程中使用更多的方法和类来操作 List 集合中的元素。

***
当使用 List 集合时，可以使用下面的方法来排序、搜索和修改列表：

```csharp
List<int> numbers = new List<int>() { 3, 1, 4, 2 };

// 排序
numbers.Sort();  // 使用默认的升序排序
// 输出: 1, 2, 3, 4
foreach (int number in numbers)
{
    Console.Write(number + " ");
}

Console.WriteLine();

// 搜索
int index = numbers.IndexOf(3);
Console.WriteLine("Index of 3: " + index);  // 输出: 2

// 修改
numbers[index] = 10;
// 输出: 1, 2, 10, 4
foreach (int number in numbers)
{
    Console.Write(number + " ");
}
```

在上面的示例中，我们首先创建了一个 List<int> 集合并初始化了一些整数。然后我们使用 Sort() 方法对列表进行升序排序。接下来，我们使用 IndexOf() 方法在列表中搜索值为 3 的元素的索引，并将其保存在一个变量中。

然后，我们使用索引来修改列表中的元素，将索引为 2 的元素从 3 修改为 10。最后，通过迭代列表并输出所有元素的值，以验证排序和修改的结果。

通过这些方法，我们可以方便地对 List 集合进行排序、搜索和修改操作。要注意的是，Sort() 方法默认使用元素的自然顺序进行排序，但也可以通过传递一个自定义的比较器来指定排序规则。另外，在使用 IndexOf() 方法进行搜索时，如果找不到指定的元素，将返回 -1。

希望这个示例能够帮助你理解 List 集合在排序、搜索和修改列表时的基本用法。你可以根据实际需求灵活运用这些方法来处理 List 集合中的元素。








