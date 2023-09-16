在 C# 中，`checked` 关键字用于指示编译器在表达式中对溢出进行检查。当使用 `checked` 关键字时，如果表达式产生溢出，将会引发 `OverflowException` 异常。

`checked` 关键字的使用方法如下：

```csharp
checked
{
    // 要进行溢出检查的代码块
}
```

示例：
```csharp
int a = int.MaxValue;
int b = 1;
int result;

checked
{
    result = a + b; // 这里会引发 OverflowException 异常
}

Console.WriteLine(result);
```

在上面的示例中，我们将 `int` 类型的 `a` 和 `b` 初始化为 `int.MaxValue` 和 `1`，然后使用 `checked` 关键字将两个数相加并将结果赋给 `result`。由于溢出，这将引发 `OverflowException` 异常。如果不使用 `checked` 关键字，则会发生溢出，结果将是一个负数。

可以通过 `unchecked` 关键字来关闭溢出检查，例如：

```csharp
int a = int.MaxValue;
int b = 1;
int result;

unchecked
{
    result = a + b; // 溢出不会引发异常
}

Console.WriteLine(result); // 输出为 -2147483648，发生了溢出
```

需要注意的是，默认情况下，C# 中的整数运算是不进行溢出检查的，而是将超出范围的结果截断为合法的值。因此，在需要确保不发生溢出的情况下，可以使用 `checked` 关键字来开启溢出检查。
