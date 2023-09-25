要将 Lambda 表达式赋值给一个委托类型的变量，只需要使用该委托类型的赋值运算符 "=" 来进行赋值即可。

以下是一个示例来说明如何将 Lambda 表达式赋值给一个委托类型的变量：

```csharp
delegate int MyDelegate(int x, int y); // 声明一个委托类型

static void Main(string[] args) {
    // 使用 Lambda 表达式创建委托并赋值给变量
    MyDelegate addDelegate = (x, y) => x + y;

    int result = addDelegate(3, 5);
    Console.WriteLine("Add result: {0}", result); // 输出 Add result: 8
}
```

在这个示例中，我们首先声明了一个名为 `MyDelegate` 的委托类型。然后，我们使用 Lambda 表达式创建一个匿名的方法，并将其赋值给一个变量 `addDelegate`，该变量的类型为 `MyDelegate`。Lambda 表达式 `(x, y) => x + y` 定义了一个接受两个整数参数并返回它们的和的方法。最后，我们使用 `addDelegate` 委托变量来调用 Lambda 表达式封装的方法，并将结果赋值给 `result` 变量。最终，我们通过 `Console.WriteLine` 打印出了结果。

通过这种方式，我们可以将 Lambda 表达式赋值给一个委托类型的变量，从而实现委托的重用和灵活性。

