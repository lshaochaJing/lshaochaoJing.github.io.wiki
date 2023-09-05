参考：https://learn.microsoft.com/zh-cn/dotnet/csharp/misc/cs0500?view=netframework-3.0

“class member”无法声明主体，因为它标记为 abstract

[abstract](https://learn.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/abstract) 方法不能包含其实现。

当我们定义一个抽象方法时，它只包含方法的签名，没有具体的实现。下面是一个示例：

```csharp
public abstract class Animal
{
    public abstract void MakeSound();
    public abstract void Move();
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("汪汪");
    }

    // 抽象方法 Move 在 Dog 类中没有具体实现，会导致编译错误
}
```

在上述的例子中，`Animal` 抽象类定义了两个抽象方法 `MakeSound()` 和 `Move()`。在 `Dog` 类中，我们重写了 `MakeSound()` 方法并提供了具体实现，但是没有提供对于 `Move()` 方法的具体实现。由于抽象方法 `Move()` 没有在 `Dog` 类中得到实现，导致编译错误。

为了解决这个问题，我们可以在 `Dog` 类中提供 `Move()` 方法的具体实现，或者将 `Dog` 类也定义为抽象类，继续延迟对于 `Move()` 方法的实现。具体解决方法取决于我们的设计需求和逻辑。