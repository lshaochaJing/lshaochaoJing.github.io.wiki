文章参考：

https://blog.csdn.net/huang714/article/details/109636933

tips：此文档行仅供个人学习，侵权请联系立删！
# 一、定义
C#抽象类和接口都是面向对象编程的基础概念，并且都不能被实例化，只能被继承或实现。
抽象类（也是抽象类定义的基本语法）：

```csharp
<abstract>
public class MyClass
{
    public abstract void Method1();
    public void Method2()
    {
        // do something
    }
}
```

在抽象类中，可以定义抽象方法（不包含方法体的方法），普通方法（包含方法体的方法）和成员变量。抽象方法强制要求子类实现，而普通方法不要求。
接口（同上）：

```csharp
public interface IMyInterface
{
    void Method1();
    int Property1 { get; set; }
}
```

注意事项：在接口中，只能定义抽象方法、属性、事件和索引器，不能有任何实现。所有实现接口的类都必须实现接口中定义的所有成员。
##  二、使用场景（知道有这么一回事，也要会用——这才是学习的本质）
抽象类和接口都可以作为其他类的基类或实现，但它们有不同的使用场景。

抽象类用于描述一类对象的属性和行为，在抽象类中定义了一些抽象方法，由子类实现具体细节。抽象类可以包含一些普通方法，子类可以直接调用这些方法，也可以重写这些方法以定制自己的行为。

接口用于描述一类对象所需实现的操作和属性。接口可以被多个类实现，一个类也可以实现多个接口。接口将实现和具体的类分开，方便代码的扩展和修改。
##  三、实现方式：
抽象类和接口的实现方式也略有不同。
继承抽象类：

```csharp
public abstract class Person
{
    public string Name { get; set; }
    public abstract void SayHello();
}

public class Student : Person
{
    public override void SayHello()
    {
        Console.WriteLine("Hello, I'm a student.");
    }
}
```

子类继承抽象类，必须实现抽象方法，可以重写和调用父类的普通方法和属性。

实现接口：

```csharp
public interface IPlayable
{
    void Play();
}

public interface ISavable
{
    void Save();
}

public class Game : IPlayable, ISavable
{
    public void Play()
    {
        // do something
    }
    public void Save()
    {
        // do something
    }
}
```

一个类可以实现多个接口，必须实现接口中定义的所有成员，没有其他限制。
# 四、总结：
抽象类和接口是C#面向对象编程的基础，它们的区别主要体现在定义、使用场景和实现方式上。在实际开发中，应根据具体情况选择采用抽象类还是接口。