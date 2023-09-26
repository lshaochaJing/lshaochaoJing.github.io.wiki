泛型、委托和Lambda表达式都是C#语言中的重要特性，它们之间有着紧密的关系。泛型和委托在C#中已经存在多年了，而Lambda表达式是C# 3.0中新增的语言特性，它们的共同点是都提供了一种通用的、可重复使用的编程模式，有利于提高代码的复用性和简洁性。

下面通过一个示例来说明泛型、委托和Lambda表达式之间的关系：

```csharp
using System;

public class Calculator<T>
{
    public delegate T Operation(T a, T b);

    public Operation Add = (a, b) => a + b;
    public Operation Subtract = (a, b) => a - b;
    public Operation Multiply = (a, b) => a * b;
    public Operation Divide = (a, b) =>
    {
        if (b.Equals(default(T)))
        {
            throw new ArgumentException("Cannot divide by zero.");
        }
        else
        {
            return (dynamic)a / b;
        }
    };
}

public class Program
{
    static void Main()
    {
        Calculator<int> intCalculator = new Calculator<int>();
        Console.WriteLine("Sum: " + intCalculator.Add(5, 7)); // 输出：Sum: 12
        Console.WriteLine("Difference: " + intCalculator.Subtract(5, 7)); // 输出：Difference: -2
        Console.WriteLine("Product: " + intCalculator.Multiply(5, 7)); // 输出：Product: 35
        Console.WriteLine("Quotient: " + intCalculator.Divide(10, 2)); // 输出：Quotient: 5
    }
}
```

在上面的代码中，我们首先定义了一个名为`Calculator`的泛型类，并在其中定义了一个名为`Operation`的委托类型。委托是一种表示方法的类型，它可以用于封装方法，允许以参数列表和返回值相同的方式引用方法。

在`Calculator`类中，我们定义了4个策略类型的方法，用于加、减、乘、除四种运算。这四个方法都使用了Lambda表达式，Lambda表达式提供了一种快捷、简洁的方法定义方式，避免了传统定义委托类型的繁琐过程。

在程序主函数中，我们实例化了一个`Calculator`泛型类的`int`类型对象，然后使用泛型类中定义的四个方法对两个整数进行了不同的运算，而无需重复编写和定义方法，提高了代码的复用性和可读性。

泛型、委托和Lambda表达式是C#语言中非常重要的特性，它们之间紧密联系，通常可以结合使用，提高代码的复用性、可维护性和可读性。