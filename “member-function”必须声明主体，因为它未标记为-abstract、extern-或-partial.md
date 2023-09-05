参考：https://learn.microsoft.com/zh-cn/dotnet/csharp/misc/cs0501?view=netframework-3.0

“member function”必须声明主体，因为它未标记为 abstract、extern 或 partial

**非抽象方法必须具有实现。**

# 说明

在 C# 中，属于类的方法/函数必须具有“主体”或实现。 编译器需要知道调用这些方法时应发生的情况，以便它知道要执行哪些操作。 编译器无法接受没有主体的方法，因为它希望避免混淆代码的意图。

### 此规则存在例外情况：

* 将该方法标记为abstract[抽象方法](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/abstract)时
* 将该方法标记为extern[外部方法](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/extern)时
* 将该方法标记为partial[部分方法](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/partial-method)时

当我们声明一个成员函数时，它必须包含函数的实现。以下是一个示例：

```csharp
public class Calculator
{
    public int Add(int a, int b);
    public int Subtract(int a, int b);
}
```

在上述示例中，`Calculator` 类定义了两个成员函数 `Add()` 和 `Subtract()`，但是没有提供函数的实现。这会导致编译错误，错误提示为：“'Calculator.Add(int, int)' must declare a body because it is not marked abstract, extern, or partial”。

为了解决这个问题，我们需要为这两个成员函数提供具体的实现。您可以通过在类中添加函数主体来解决问题，如下所示：

```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Subtract(int a, int b)
    {
        return a - b;
    }
}
```

另外，如果我们想要延迟提供函数的实现，可以将类定义为抽象类（abstract class），并将这两个成员函数标记为抽象方法（abstract method）。这样，派生类将负责实现这些抽象方法。具体代码如下：

```csharp
public abstract class Calculator
{
    public abstract int Add(int a, int b);
    public abstract int Subtract(int a, int b);
}

public class ConcreteCalculator : Calculator
{
    public override int Add(int a, int b)
    {
        return a + b;
    }

    public override int Subtract(int a, int b)
    {
        return a - b;
    }
}
```

以上就是解决这个问题的两种方法。您可以选择为成员函数提供具体实现或将类定义为抽象类，并在派生类中实现这些抽象方法。具体使用哪种方法取决于您的设计需求和逻辑。