Lambda 表达式是一种简化代码的方式，它本质上就是一个匿名方法。在 C# 中，Lambda 表达式可以在很多地方使用，例如声明委托、LINQ 查询等等。方法和 Lambda 表达式之间都是可以互相转化的。

以下是一个示例来说明方法与 Lambda 表达式之间的关系：

```csharp
delegate int MyDelegate(int x, int y); // 声明一个委托类型

// 声明一个普通的方法
int Add(int x, int y) {
    return x + y;
}

static void Main(string[] args) {
    // 将方法转化为委托
    MyDelegate addMethodDelegate = Add;
    int result1 = addMethodDelegate(3, 5);
    Console.WriteLine("Add result: {0}", result1); // 输出 Add result: 8

    // 使用 Lambda 表达式创建委托
    MyDelegate addLambdaDelegate = (x, y) => x + y;
    int result2 = addLambdaDelegate(3, 5);
    Console.WriteLine("Add result: {0}", result2); // 输出 Add result: 8
}
```

在这个示例中，我们首先声明了一个名为 `MyDelegate` 的委托类型。然后，我们定义了一个普通的方法 `Add`，它接受两个整数参数并返回它们的和。接着，我们将 `Add` 方法转化为委托 `addMethodDelegate`，并将两个整数作为参数传递给该委托进行调用，从而得到相应的结果。

另一方面，我们还使用 Lambda 表达式创建了一个委托 `addLambdaDelegate`，用于执行相同的加法操作。通过 Lambda 表达式，我们可以直接定义一个匿名的方法，并将其绑定到一个委托对象上，从而得到相同的结果。

可以看到，在这个示例中，方法和 Lambda 表达式可以互相转化并具有相似的功能。Lambda 表达式不仅可以简化代码，而且可以使代码更加灵活和易于管理。
