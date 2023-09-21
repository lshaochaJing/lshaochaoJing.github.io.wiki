在C#语言中，有些数据类型或方法本身就自带有`out`输出参数，使用时可以直接调用。下面分别列举一个代码示例：

1. `Int32.TryParse`方法：该方法用于将数字的字符串表示形式转化为等效的32位有符号整数，它有一个`out`输出参数，用于返回转换后的结果。示例代码如下：

```csharp
string s = "123";
if (Int32.TryParse(s, out int result))
{
    Console.WriteLine($"转换成功，结果为{result}");
}
else
{
    Console.WriteLine("转换失败！");
}
```

2. `DateTime.TryParseExact`方法：该方法用于将一个指定格式的日期时间字符串表示形式与一个或多个特定的日期时间格式进行比较，并将其转换为等效的日期时间，它有一个`out`输出参数，用于返回转换后的结果。示例代码如下：

```csharp
string input = "2022/12/12";
if (DateTime.TryParseExact(input, "yyyy/MM/dd", CultureInfo.InvariantCulture, DateTimeStyles.None, out DateTime result))
{
    Console.WriteLine($"转换成功，结果为{result}");
}
else
{
    Console.WriteLine("转换失败！");
}
```

这些自带`out`输出参数的方法可以方便地使用`out`输出参数来返回转换后的结果或其他信息，避免了在使用时手动实现输出参数的赋值等逻辑。