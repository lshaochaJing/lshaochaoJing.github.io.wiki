要从键盘输入一串数字，并将其存储为 List<int> 集合，你可以使用 `Console.ReadLine()` 方法来读取一行输入，并将其转换为字符数组，然后使用 LINQ 的 `Select` 方法将字符数组中的每个字符转换为 int 类型，最后转换为 List<int> 集合。

以下是修改后的代码示例：

```csharp
List<int> ints = Console.ReadLine().Select(c => int.Parse(c.ToString())).ToList();
```

在以上代码中，我们首先使用 `Console.ReadLine()` 方法读取一行输入，并将其作为字符串进行处理。

然后，我们使用 LINQ 的 `Select` 方法对字符串中的每个字符进行转换。在 `Select` 方法中，我们使用 `int.Parse(c.ToString())` 将每个字符转换为 int 类型。

最后，使用 `ToList()` 将转换后的结果集合转换为 List<int> 类型，并将结果赋值给 `ints` 变量。

这样，你就可以通过键盘输入一串数字，并将其存储为 List<int> 集合。

要连续通过键盘输入值，并将它们存储在一个 List<int> 集合中，直到用户按下回车键结束输入，可以使用一个循环来实现。

以下是示例代码：

```csharp
List<int> ints = new List<int>(); // 创建空的 List<int> 集合

Console.WriteLine("请输入数字，按下回车键结束输入：");

while (true) {
    string input = Console.ReadLine(); // 读取用户的输入

    if (input == "") {
        break; // 如果用户按下回车键，则结束循环
    }

    if (int.TryParse(input, out int num)) {
        ints.Add(num); // 将字符串转换为整数并添加到集合中
    }
}

Console.WriteLine("输入的数字列表为：");

foreach (int num in ints) {
    Console.Write(num + " ");
}

Console.WriteLine();
```

在以上代码中，我们首先创建一个空的 List<int> 集合，并通过一个 `while` 循环连续读取用户的输入。

在循环中，我们使用 `Console.ReadLine()` 方法来读取用户的输入。如果用户按下回车键，即输入为空字符串，则通过 `break` 语句结束循环。

如果用户输入的是一个数值类型的字符串，使用 `int.TryParse` 方法将其转换为整数，并将其添加到 List<int> 集合中。

最后，我们使用循环遍历 List<int> 集合，并输出其中的数字。

这样，你就可以连续通过键盘输入值，并将它们存储在一个 List<int> 集合中，直到按下回车键结束输入。然后，打印出输入的数字列表。

### 曲折的来路：

下面是对代码的逐行注释：

```csharp
List<int> ints = new List<int>(); // 创建空的 List<int> 集合

Console.WriteLine("请输入数字，双击按下回车键结束输入：");

while (true) {
    string input = Console.ReadLine(); // 读取用户的输入

    if (input == "") {
        break; // 如果用户按下回车键，则结束循环
    }

    if (int.TryParse(input, out int num)) {
        ints.Add(num); // 将字符串转换为整数并添加到集合中
    }
}

Console.WriteLine("输入的数字列表为：");

foreach (int num in ints) {
    Console.Write(num + " ");
}

Console.WriteLine();
```

该程序的目标是从键盘读入一串数字，并将它们存储为一个 List<int> 集合。然后，将存储的数字列表输出到控制台。

1) 创建空的 List<int> 集合，用于存储输入的数字。
2) 输出提示语句，要求用户输入数字，并指定“双击按下回车键结束输入”。
3) 进入无限循环，不断读取用户的输入。
4) 读取用户的输入，存储在 input 变量中。
5) 如果 input 为空字符串（用户按下了回车键），则通过 break 关键字跳出循环。
6) 如果 input 字符串可以成功转换为整数类型，则使用 int.TryParse 方法将其转换为整数，并将其添加到 List<int> 集合中。
7) 循环 List<int> 集合，将存储的数字列表输出到控制台。

将注释掉的代码打开，发现输出结果为一个 int 类型的 ASCII 码值。这是因为 `Console.Read()` 方法读取一个字符的 ASCII 码值。然后使用 `ToString()` 方法将其转换为字符串类型，并将每个字符存储到 List<char> 集合中。最后，使用 LINQ 库的 `Select` 方法将字符转换为相应的整数类型，并存储在 List<int> 集合中。

和 `Console.ReadLine()` 方法不同，`Console.Read()` 方法只读取一个字符，因此需要多次调用 `Console.Read()` 方法以获取一串数字。如果不按“双击回车键”结束输入，程序将不会结束循环，并不断地读取用户的输入。