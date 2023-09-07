## Polymorphism 多态

C# 支持用父类类型的变量引用子类类型的实例。

函数成员的具体行为（版本）由对象决定。

回顾：因为 C# 语言的变量和对象都是有类型的，就导致**存在变量类型与对象类型不一致**的情况，所以会有“代差”。

多态是指同一种行为对于不同的对象具有不同的表现形式，即同样的方法对不同的对象具有不同的实现。在 C# 中，多态是一种基于继承的特性，可以通过抽象类和接口来实现，分别是抽象类多态和接口多态。

抽象类多态的基本语法是，定义一个抽象类，其中包含至少一个抽象方法，然后派生多个具体子类，并在子类中实现相同的抽象方法。例如：

```csharp
abstract class Shape
{
    public abstract void Draw();
}

class Circle : Shape
{
    public override void Draw()
    {
        // 绘制圆形
    }
}

class Square : Shape
{
    public override void Draw()
    {
        // 绘制正方形
    }
}
```

接口多态的基本语法是，定义一个接口，其中包含相应的方法声明，并在多个类中实现该接口。例如：

```csharp
interface IShape
{
    void Draw();
}

class Circle : IShape
{
    public void Draw()
    {
        // 绘制圆形
    }
}

class Square : IShape
{
    public void Draw()
    {
        // 绘制正方形
    }
}
```

多态的应用场景非常广泛，其中包括：

- 对象的相互替换：通过多态性，我们可以替换对象的类型（例如父类对象替换为子类对象），从而实现代码的复用和灵活性。
- 接口实现：通过使用接口实现多态，我们可以在不同的类中使用相同的接口，使得这些类之间的调用统一化并符合一定的规范。

在使用多态性时需要注意一些事项：

- 在子类中实现父类的方法时，方法签名必须与父类方法的签名相同。
- 对于使用抽象类实现多态的情况，如果在子类中未实现抽象类中的某个抽象方法，则必须将子类也声明为抽象类。
- 对于使用接口实现多态的情况，必须确保所有实现类都实现了接口中的所有方法。
- 如果子类定义了与父类相同的方法，则可以使用 `new` 关键字隐藏基类方法。
- 在实际使用时，可能会出现因多态性实现不当而导致的逻辑错误，例如覆盖了基类方法但却没有实现正确等问题，需要根据错误情况逐一进行调试和修复。

以下是一个可能出现问题的多态性示例，当一个子类在实现抽象基类中的方法时未能在方法签名中包含 `override` 关键字时，将会出现编译错误：

```csharp
abstract class Animal
{
    public abstract void MakeSound();
}

class Dog : Animal
{
    // Oops! Forgot to use the override keyword
    public void MakeSound()
    {
        Console.WriteLine("Woof, woof");
    }
}

class Program
{
    static void Main(string[] args)
    {
        Animal animal = new Dog();
        animal.MakeSound();  // 编译错误: 'Dog' does not implement inherited abstract member 'Animal.MakeSound()'
    }
}
```

在上面的示例中，`Dog` 类继承自 `Animal` 类，并重写了其中的抽象方法 `MakeSound()`，但是在子类中未使用 `override` 关键字，编译错误：“'Dog' does not implement inherited abstract member 'Animal.MakeSound()'”。要解决这个错误，需要在 `Dog` 类中使用 `override` 关键字来重写 `MakeSound()` 方法。

***
## 拓展阅读

### C# vs Python

Python 是对象有类型，变量没有类型的语言，Python 变量的类型永远跟着对象走。 所以在 Python 中即使重写了，也没有多态的效果。

![Python](https://cdn.nlark.com/yuque/0/2018/png/101969/1539832125896-99b3ab4b-b549-4bb1-9014-f95ea7d4b5e7.png?x-oss-process=image%2Fresize%2Cw_686%2Climit_0)

> PS:
> 1. JS 和 Python 类似，也是对象有类型，变量没类型
> 2. TypeScript 是基于 JS 的强类型语言，所以 TS 变量是有类型的，存在多态