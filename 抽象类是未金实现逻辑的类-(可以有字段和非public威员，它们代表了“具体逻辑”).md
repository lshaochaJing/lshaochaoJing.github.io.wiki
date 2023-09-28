抽象类是一种无法实例化的类，它可以包含抽象方法（未实现的方法）以及非抽象方法（已实现的方法）。抽象类可以用来提供通用的逻辑和行为，但不直接实现所有逻辑。让我用一个例子来解释这句话。

假设我们有一个抽象类Animal，它代表了动物的概念。Animal类可以定义一些字段和非公共成员，这些字段和非公共成员代表了动物的一些具体逻辑。例如：

```csharp
public abstract class Animal
{
    protected string name; // 动物的名字

    public Animal(string name)
    {
        this.name = name;
    }

    public void Eat() // 非抽象方法
    {
        Console.WriteLine($"{name} is eating."); // 具体的逻辑，所有动物都需要吃东西
    }

    // 抽象方法，子类需实现该方法
    public abstract void MakeSound();
}
```

在这个例子中，Animal类是一个抽象类，无法直接实例化。它有一个受保护的字段name代表动物的名字，还有一个非抽象的方法Eat来表示动物吃东西的行为。这些字段和非抽象方法代表了动物的具体逻辑，但是Animal类本身并没有实现所有的逻辑，它将部分逻辑留给子类来实现。

我们可以创建一个具体的子类Dog来继承Animal抽象类并实现MakeSound方法：

```csharp
public class Dog : Animal
{
    public Dog(string name) : base(name)
    {
    }

    public override void MakeSound() // 实现抽象方法
    {
        Console.WriteLine($"{name} is barking."); // 狗的具体叫声逻辑
    }
}
```

在这个例子中，Dog类继承自Animal类，并实现了抽象方法MakeSound，用于定义狗的具体叫声。通过这种方式，我们可以根据不同的动物创建不同的子类，每个子类可以实现自己特定的逻辑，但它们都共享了Animal抽象类中的通用逻辑。

现在，我们可以创建一个Dog对象并调用其方法来验证它的行为：

```csharp
Dog dog = new Dog("Buddy");
dog.Eat(); // 输出：Buddy is eating.
dog.MakeSound(); // 输出：Buddy is barking.
```

通过抽象类Animal，我们定义了一些共享的字段和非公共成员（具体逻辑），而将一些特定的逻辑留给子类来实现。这样可以使我们的代码更具灵活性和可扩展性，同时保持了代码的一致性和可维护性。