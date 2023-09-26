`Dictionary<TKey, TValue>` 类实现了以下接口：

1. `IDictionary<TKey, TValue>` 接口：表示一组键值对的泛型集合，包括对元素的添加、删除和访问等操作。
2. `ICollection<KeyValuePair<TKey, TValue>>` 接口：表示包含键值对的泛型集合，包括对元素的添加、删除和计数等操作。

通过实现这些接口，`Dictionary<TKey, TValue>` 实现了一种基于键值对的泛型集合，可以方便地进行键值对的添加、获取、删除和循环访问等操作。

以下是一个使用`Dictionary<TKey, TValue>`的示例：

```csharp
using System;
using System.Collections.Generic;

public class Program
{
    static void Main()
    {
        Dictionary<int, string> fruits = new Dictionary<int, string>();
        fruits.Add(1, "Apple");
        fruits.Add(2, "Banana");
        fruits.Add(3, "Orange");

        Console.WriteLine("Total number of fruits: " + fruits.Count);

        Console.WriteLine("Fruits in the dictionary:");
        foreach (KeyValuePair<int, string> fruit in fruits)
        {
            Console.WriteLine("Key: {0}, Value: {1}", fruit.Key, fruit.Value);
        }
    }
}
```

在上面的代码中，我们创建了一个名为`fruits`的`Dictionary<int, string>`对象，并向其中添加了三个键值对。通过`Dictionary<TKey, TValue>`实现的`ICollection<KeyValuePair<TKey, TValue>>`接口，我们可以使用`Add`方法向`fruits`中添加键值对。

通过`Dictionary<TKey, TValue>`实现的`IDictionary<TKey, TValue>`接口，我们可以使用`Count`属性获取字典中键值对的数量，使用键访问和更改字典中的元素。

通过使用`foreach`循环和`KeyValuePair<TKey, TValue>`类型，我们可以遍历字典中的键值对，并访问每个键值对的键和值。

通过以上实现的接口，`Dictionary<TKey, TValue>`提供了对键值对进行添加、删除、访问和遍历等操作的能力，使得我们可以方便地操作字典中的元素。