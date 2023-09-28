"接口是完全未实现逻辑的'类'('纯虚类';只有函数成员;成员全部‘public’)"这句话是在说明接口的特性和定义。

接口是一种能力的抽象，它定义了一组操作或功能，但不提供具体的实现。接口只包含函数成员，而且这些成员都是公开的(public)，不包含任何具体的逻辑。接口相当于一个契约，要求实现接口的类去实现这些函数成员。

下面给出一个示例来说明这个概念：

```csharp
// 定义一个接口
interface IAnimal {
    void Eat();
    void Sleep();
}

// 实现接口的类
class Dog : IAnimal {
    public void Eat() {
        Console.WriteLine("The dog is eating.");
    }

    public void Sleep() {
        Console.WriteLine("The dog is sleeping.");
    }
}

// 实现接口的类
class Cat : IAnimal {
    public void Eat() {
        Console.WriteLine("The cat is eating.");
    }

    public void Sleep() {
        Console.WriteLine("The cat is sleeping.");
    }
}

class Program {
    static void Main(string[] args) {
        // 创建 Dog 类的实例
        Dog dog = new Dog();
        dog.Eat();
        dog.Sleep();

        // 创建 Cat 类的实例
        Cat cat = new Cat();
        cat.Eat();
        cat.Sleep();
    }
}
```

在这个示例中，接口 `IAnimal` 定义了两个函数成员 `Eat()` 和 `Sleep()`，但并没有提供具体的实现。然后，我们分别创建了 `Dog` 和 `Cat` 类来实现接口 `IAnimal`。这两个类中都实现了接口中的函数成员。

通过这个例子，我们可以看到接口中的函数成员只是定义了一个能力，要求实现该接口的类来提供具体的实现逻辑。实际上，我们也可以说接口是一个完全未实现逻辑的“类”，因为接口本身不提供任何具体的逻辑实现。只有实现接口的类才能给出这些函数成员的具体实现。