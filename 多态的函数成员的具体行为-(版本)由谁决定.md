在C#中，多态是通过继承和虚方法机制来实现的。

多态的函数成员的具体行为（版本）由实际上调用该函数成员的对象的类型来决定。

下面是一个简单的代码示例来说明多态的概念：

```csharp
class Animal {
    public virtual void MakeSound() {
        Console.WriteLine("Animal makes a sound");
    }
}

class Dog : Animal {
    public override void MakeSound() {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal {
    public override void MakeSound() {
        Console.WriteLine("Cat meows");
    }
}

class Program {
    static void Main(string[] args) {
        Animal animal1 = new Animal();
        animal1.MakeSound(); // Output: Animal makes a sound

        Animal animal2 = new Dog();
        animal2.MakeSound(); // Output: Dog barks

        Animal animal3 = new Cat();
        animal3.MakeSound(); // Output: Cat meows
    }
}
```

在上述示例中，Animal类是基类，而Dog和Cat类是派生类。

在Main函数中，我们创建了Animal、Dog和Cat类的实例，并使用基类的引用来引用不同的实例。

- 当调用animal1的MakeSound方法时，由于animal1的类型是Animal，所以调用的是Animal类中的MakeSound方法，输出结果为"Animal makes a sound"。

- 当调用animal2的MakeSound方法时，由于animal2的类型是Dog，而Dog类重写了基类Animal的MakeSound方法，所以实际上调用的是Dog类中的MakeSound方法，输出结果为"Dog barks"。

- 当调用animal3的MakeSound方法时，由于animal3的类型是Cat，而Cat类也重写了基类Animal的MakeSound方法，所以实际上调用的是Cat类中的MakeSound方法，输出结果为"Cat meows"。

通过这个示例，我们可以看到，多态允许我们在使用基类引用的情况下，根据实际对象的类型来调用相应类中的具体实现，从而实现不同的行为。多态提供了灵活性和可扩展性，使我们的代码更加抽象和可重用。