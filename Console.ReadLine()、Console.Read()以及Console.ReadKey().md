在C#中，`Console.ReadLine()`、`Console.Read()`和`Console.ReadKey()`方法都可以用于从控制台读取数据，但是它们的输入方式和输出结果的数据类型不同，具体区别如下：

1. `Console.ReadLine()`
 
该方法用于从控制台读取一行用户输入的字符串数据，并以字符串形式返回。示例代码如下：

```csharp
string str = Console.ReadLine();
Console.WriteLine("用户输入的字符串为：" + str);
```

需要注意的是，读取到的字符串数据可能包含空格，因为该方法会一直读取用户输入，直到遇到换行符为止。此外，读取到的字符串可能为空，因此需要进行非空判断。

2. `Console.Read()`
 
该方法用于从控制台读取单个字符数据，并返回该字符的ASCII码值。示例代码如下：

```csharp
char ch = (char)Console.Read();
Console.WriteLine("用户输入的字符为：" + ch);
```

需要注意的是，由于该方法只会读取一个字符，因此不会读取字符串中的空格，在读取字符之后也需要使用转换来获取真正的字符。

3. `Console.ReadKey()`

该方法用于从控制台读取单个键盘按键，并返回按键的信息。示例代码如下：

```csharp
ConsoleKeyInfo keyInfo = Console.ReadKey();
Console.WriteLine("用户按下了：" + keyInfo.Key);
```

需要注意的是，读取到的按键信息包含按键的字符、修改键（Shift、Ctrl、Alt）以及是否同时按下这些修改键。因此需要使用 `ConsoleKeyInfo` 类型接收该方法的返回值，并进行对应的处理和判断。

`Console.ReadLine()`、`Console.Read()`和`Console.ReadKey()`方法可以各自满足不同的需求，需要根据实际情况选择对应的方法。在使用这些方法时，需要注意读取到的数据类型和格式，并进行相应的类型转换和格式化处理。