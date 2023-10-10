要从键盘输入一串数字，并将其存储为 List<int> 集合，你可以使用 `Console.ReadLine()` 方法来读取一行输入，并将其转换为字符数组，然后使用 LINQ 的 `Select` 方法将字符数组中的每个字符转换为 int 类型，最后转换为 List<int> 集合。

以下是修改后的代码示例：

```csharp
List<int> ints = Console.ReadLine().Select(c => int.Parse(c.ToString())).ToList();
```

在以上代码中，我们首先使用 `Console.ReadLine()` 方法读取一行输入，并将其作为字符串进行处理。

然后，我们使用 LINQ 的 `Select` 方法对字符串中的每个字符进行转换。在 `Select` 方法中，我们使用 `int.Parse(c.ToString())` 将每个字符转换为 int 类型。

最后，使用 `ToList()` 将转换后的结果集合转换为 List<int> 类型，并将结果赋值给 `ints` 变量。

这样，你就可以通过键盘输入一串数字，并将其存储为 List<int> 集合。