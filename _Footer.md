**C#中实例方法和静态方法到底有什么区别，帮我举个例子**

C# 中的实例方法和静态方法是两种不同的方法类型。

实例方法属于某个类的对象，只有在创建该类的实例后才能被调用。实例方法可以访问实例变量和其他实例方法，但不能直接访问静态成员。

静态方法不属于某个类的对象，可以直接通过类名调用。在静态方法中，不能访问实例变量和其他实例方法，只能直接访问静态成员。

下面是举例说明：

***

```csharp
class Program
{
    // 定义一个实例变量
    int x = 0;

    // 定义一个实例方法
    void InstanceMethod()
    {
        Console.WriteLine("Instance method called. x = " + x);
    }

    // 定义一个静态方法
    static void StaticMethod()
    {
        Console.WriteLine("Static method called.");
    }

    static void Main(string[] args)
    {
        // 创建 Program 类的实例
        Program p = new Program();

        // 调用实例方法和静态方法
        p.InstanceMethod();    // 输出 "Instance method called. x = 0"
        StaticMethod();        // 输出 "Static method called."
    }
}
```

***

在上面的例子中，我们定义了一个名为 `Program` 的类，其中包含了一个实例变量 `x` 和一个实例方法 `InstanceMethod`，还有一个静态方法 `StaticMethod`。在主方法中，我们创建了 `Program` 类的实例 `p`，并通过该实例调用了实例方法 `InstanceMethod`，通过类名直接调用了静态方法 `StaticMethod`。

需要注意的是，实例方法的调用必须通过创建该类的实例来实现；而静态方法的调用则可以直接通过类名进行，无需创建实例。另外，在实例方法中可以访问实例变量和其他实例方法，而静态方法只能访问静态成员的变量和方法。

# 参考

[Docs Expressions](https://docs.microsoft.com/zh-cn/dotnet/csharp/tour-of-csharp/expressions)