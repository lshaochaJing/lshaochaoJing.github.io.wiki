理解“C#语言的变量和对象都是有类型的，所以会有“代差””，我们可以通过以下代码示例进行说明：

```csharp
class Animal {
    public string Name { get; set; }

    public Animal(string name) {
        Name = name;
    }

    public void MakeSound() {
        Console.WriteLine("Animal makes a sound");
    }
}

class Dog : Animal {
    public Dog(string name) : base(name) { }

    public void Bark() {
        Console.WriteLine("Dog barks");
    }
}

class Cat : Animal {
    public Cat(string name) : base(name) { }

    public void Meow() {
        Console.WriteLine("Cat meows");
    }
}

class Program {
    static void Main(string[] args) {
        Animal animal1 = new Animal("Animal1");
        Animal animal2 = new Dog("Dog1");
        Animal animal3 = new Cat("Cat1");

        Console.WriteLine(animal1.Name); // Output: Animal1
        Console.WriteLine(animal2.Name); // Output: Dog1
        Console.WriteLine(animal3.Name); // Output: Cat1

        // dog.Bark();
        // animal2.Bark(); // 编译错误，Animal类型没有Bark方法

        Dog dog = (Dog)animal2; // 强制类型转换
        dog.Bark(); // Output: Dog barks

        // Cat cat = (Cat)animal2;
        // cat.Meow(); // 运行时错误，animal2实际上是Dog类型而不是Cat类型

        if (animal3 is Cat) {
            Cat cat = (Cat)animal3;
            cat.Meow(); // Output: Cat meows
        }

        Dog anotherDog = animal3 as Dog;
        if (anotherDog != null) {
            anotherDog.Bark(); // 不会输出任何内容，因为animal3实际上是Cat类型而不是Dog类型
        }
    }
}
```

在上述示例中，Animal类是基类，而Dog和Cat类是派生类。

- 创建了animal1、animal2和animal3对象，它们都是Animal类型。虽然它们的真实类型可能是派生类（Dog或Cat），但由于基类引用，只能访问基类成员（例如Name属性）。

- 如果我们尝试使用animal2.Bark()，即用基类引用调用派生类特有的Bark方法，编译器会报错，因为Animal类型没有定义Bark方法。

- 当我们将animal2强制转换为Dog类型后，即使是通过基类引用，我们可以访问和调用Dog类中的方法（例如Bark方法）。

- 当我们尝试将animal3强制转换为Cat类型时，由于它的真实类型是Cat，所以转换成功并可以调用Cat类中的方法（例如Meow方法）。

- 在使用强制类型转换之前，通过使用"is"操作符，我们可以先进行类型检查。如果animal3是Cat类型，我们才转换为Cat类型并调用Meow方法。

- 另一种方式是使用"as"操作符进行类型转换。如果转换成功，我们就可以访问转换后的对象；如果转换失败，转换结果为null。在上述示例中，通过将animal3转换为Dog类型，但由于animal3实际上是Cat类型，所以转换失败，anotherDog为null，因此我们不能调用Bark方法。

由于变量和对象在C#中具有类型，它们决定了我们可以访问和调用哪些成员和方法。