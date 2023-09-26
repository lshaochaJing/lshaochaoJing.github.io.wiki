`List<T>`实现了以下接口：

1. `IList<T>` 接口：表示泛型列表的行为，包括对元素的访问、插入、删除和更改等操作。
2. `ICollection<T>` 接口：表示泛型集合的行为，包括对元素的添加、删除和计数等操作。
3. `IEnumerable<T>` 接口：表示泛型集合的枚举器行为，用于支持在集合中循环访问元素。
4. `IEnumerable` 接口：表示非泛型集合的枚举器行为，提供对集合中元素的枚举功能。

通过实现这些接口，`List<T>`提供了对泛型列表进行各种操作的能力。这些接口定义了集合的基本行为和方法，使得我们可以方便地使用和操作`List<T>`对象。

举个例子来说明这些接口的作用：

```csharp
using System;
using System.Collections.Generic;

public class Program
{
    static void Main()
    {
        List<string> fruits = new List<string>();
        fruits.Add("Apple");
        fruits.Add("Banana");
        fruits.Add("Orange");

        Console.WriteLine("Total number of fruits: " + fruits.Count);

        Console.WriteLine("Fruits in the list:");
        foreach (string fruit in fruits)
        {
            Console.WriteLine(fruit);
        }
    }
}
```

在上面的代码中，我们创建了一个名为`fruits`的`List<string>`对象，并向其中添加了三个水果。通过`List<T>`实现的`ICollection<T>`接口，我们可以使用`Add`方法向`fruits`列表中添加元素。

通过`List<T>`实现的`IList<T>`接口，我们可以使用`Count`属性获取列表中元素的数量，使用索引访问和更改列表中的元素。

通过`List<T>`实现的`IEnumerable<T>`接口，我们可以使用`foreach`循环遍历列表中的元素。

通过实现`IEnumerable`接口，`List<T>`还可以通过`GetEnumerator`方法返回一个非泛型枚举器，以支持非泛型集合的枚举。

通过以上实现的接口，`List<T>`提供了丰富的操作方法和功能，使得我们可以轻松地对列表进行添加、删除、访问和遍历等操作。