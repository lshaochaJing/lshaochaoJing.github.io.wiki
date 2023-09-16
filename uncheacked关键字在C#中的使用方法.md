在 C# 中，`unchecked` 关键字用于指示编译器在表达式中关闭溢出检查。当使用 `unchecked` 关键字时，如果表达式产生溢出，不会引发异常，而是将溢出结果截断成合法的值。

`unchecked` 关键字的使用方法如下：

```csharp
unchecked
{
    // 关闭溢出检查的代码块
}
```

示例：
```csharp
int a = int.MaxValue;
int b = 1;
int result;

unchecked
{
    result = a + b; // 溢出不会引发异常，结果被截断为 int.MinValue
}

Console.WriteLine(result); // 输出为 -2147483648，截断了溢出结果
```

在上面的示例中，我们将 `int` 类型的 `a` 和 `b` 初始化为 `int.MaxValue` 和 `1`，然后使用 `unchecked` 关键字将两个数相加并将结果赋给 `result`。由于溢出，这将截断为 `int.MinValue`，而不会引发异常。

需要注意的是，默认情况下，C# 中的整数运算是不进行溢出检查的，而是将超出范围的结果截断为合法的值。因此，使用 `unchecked` 关键字的情况相对较少。在需要确保溢出检查的情况下，可以使用 `checked` 关键字来开启溢出检查。
