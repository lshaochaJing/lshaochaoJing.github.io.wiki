`using System.Collections.Generic`是C#中的一个命名空间导入语句，用于导入`System.Collections.Generic`命名空间中的类型和成员。该命名空间包含了一系列用于集合操作的泛型类型，如`List<T>`、`Dictionary<TKey, TValue>`等。

举个例子来说明其用法和作用：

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

在上面的代码中，我们首先使用`using System.Collections.Generic`导入了`System.Collections.Generic`命名空间。然后，我们创建了一个名为`fruits`的`List<string>`对象，并向其中添加了三个水果。通过调用`Count`属性，我们可以获取列表中元素的数量，并通过`Console.WriteLine`方法将其输出到控制台。

接着，我们使用`foreach`循环遍历`fruits`列表，将列表中的每个元素通过`Console.WriteLine`方法输出到控制台。这样，我们就能看到列表中所有水果的名字。

在这个例子中，`using System.Collections.Generic`的作用是导入`System.Collections.Generic`命名空间中的`List<T>`类型，使我们能够使用泛型列表来存储和操作数据。通过使用`List<string>`类型，我们可以在列表中添加、删除、访问和遍历字符串类型的元素。

使用`using System.Collections.Generic`可以方便地引入C#中用于集合操作的泛型类型，提供了更加灵活和强大的集合操作功能。