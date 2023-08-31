### 声明带有重载的方法

● 方法签名（method signature）由方法的名称、类型形参的个数和它的每一个形参（按从左到右的顺序）的类型和种类（值、引用或输出）组成。方法签名不包含返回类型
● 实例构造函数签名由它的每一个形参（按从左到右的顺序）的类型和种类（值、引用或输出）组成
● 重载决策（到底调用哪一个重载）：用于在给定了参数列表和一组候选函数成员的情况下，选择一个最佳的函数成员来实施调用

1. “类型形参”是用在泛型里面的。

***
public int Add(int a, int b)
{
    return a + b;
}

public int Add<T>(int a, int b)
{
    T t;//...
    return a + b;
}
***

1. 参数种类不同


***
public int Add(int a, int b)
{
    return a + b;
}

public int Add(ref int a, int b)
{
    return a + b;
}

public int Add(int a,out int b)
{
    b = 100;
    return a + b;
}
***

**C#中的方法重载是什么样的，帮我举个例子**
在 C# 中，方法重载指的是定义在同一个类中，具有相同名称但参数列表不同的多个方法。通过方法重载，可以根据不同的参数来执行不同的逻辑操作，提高代码的可读性和灵活性。

下面是一个方法重载的例子：

***

```csharp
class MathUtils
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }

    public double Add(double a, double b)
    {
        return a + b;
    }
}

class Program
{
    static void Main(string[] args)
    {
        MathUtils mathUtils = new MathUtils();

        int result1 = mathUtils.Add(2, 3);             // 调用 Add(int, int) 方法
        int result2 = mathUtils.Add(2, 3, 4);          // 调用 Add(int, int, int) 方法
        double result3 = mathUtils.Add(2.5, 3.7);      // 调用 Add(double, double) 方法

        Console.WriteLine(result1);             // 输出 5
        Console.WriteLine(result2);             // 输出 9
        Console.WriteLine(result3);             // 输出 6.2
    }
}
```

***

在上面的例子中，我们定义了一个 MathUtils 类，在该类中拥有多个名为 "Add" 的方法，它们具有不同的参数列表。其中，`Add(int a, int b)` 方法接收两个整数作为参数，`Add(int a, int b, int c)` 方法接收三个整数作为参数，`Add(double a, double b)` 方法接受两个双精度浮点数作为参数。

在 Main 方法中，我们创建了 MathUtils 类的实例 `mathUtils`，并分别调用了这三个方法。根据传入的参数类型和数量，编译器将自动选择匹配的方法进行调用。

方法重载可以根据实际需要灵活地选择不同的参数组合，提供更多操作的选项。通过方法重载，可以使代码更简洁、清晰和易于理解。