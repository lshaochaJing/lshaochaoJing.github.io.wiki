## userful Tips:

### 学习类的继承时就提到过一个概念，“把不变的内容写在基类里，在子类里写经常改变的内容”。

question01:这就导致一个类中只要有经常改变的内容，我们就要为它声明一个派生类，如果改变的部分比较多，还得声明多个或多层派生类，导致派生结构非常复杂。

resolvent：有 partial 类后，我们按照逻辑将类切分成几块，每块作为一个逻辑单元单独更新迭代，这些分块合并起来还是一个类。

eg：partial类是一种C#编程中的特性，它允许将一个类的定义分散到多个文件中，从而减少了对派生类的使用。

假设我们有一个名为`Person`的类，需要在不同的文件中定义其属性和方法。我们可以使用partial类来实现这个需求。

首先，创建一个名为`Person.cs`的文件，定义`Person`类的一部分属性：

Person.cs：
```csharp
public partial class Person
{
    public string Name { get; set; }
}
```

然后，创建另一个名为`PersonMethods.cs`的文件，定义`Person`类的另一部分方法：

PersonMethods.cs：
```csharp
public partial class Person
{
    public void SayHello()
    {
        Console.WriteLine($"Hello, my name is {Name}.");
    }
}
```

在这个例子中，我们使用`partial`关键字将`Person`类的定义分成两个部分，分别位于两个不同的文件中。通过这种方式，我们可以将类的定义逻辑进行拆分，使得代码更加有组织性和可维护性。

接下来，我们可以在另一个文件中使用`Person`类，而无需创建派生类：

Program.cs：
```csharp
class Program
{
    static void Main(string[] args)
    {
        Person person = new Person();
        person.Name = "Alice";
        person.SayHello();
    }
}
```

在这个示例中，我们创建了一个`Person`对象，设置其`Name`属性为"Alice"，然后调用`SayHello`方法输出问候语。通过使用`partial`类，我们可以在不同的文件中分别定义类的属性和方法，而无需创建派生类来扩展类的功能。

partial类的使用注意事项包括：

1. 同一个partial类的所有部分必须在同一个命名空间中。
2. 所有的部分必须使用相同的访问修饰符（例如public、private等）。
3. 所有的部分必须使用相同的修饰符（例如static、abstract等）。

通过合理使用partial类，我们可以将类的定义进行组织和拆分，提高代码的可读性和可维护性。同时，它也避免了创建派生类来扩展类的功能，使得代码更加简洁和清晰。
***











