在C#编程中，重写和隐藏都是针对类的成员（方法、属性、字段等）的，具体的发生条件如下：

1. 重写（override）：当派生类中定义的方法或属性与基类中的方法或属性具有相同的名称、参数列表和返回类型时，可以使用override关键字来重写基类中的方法或属性。在使用重写时，派生类的成员会隐藏基类的成员，而具有相同方法名和参数列表的实例方法将被重写。

2. 隐藏（new）：如果派生类中定义的方法或属性与基类中的方法或属性具有相同的名称，但是其参数列表或返回类型不同，或者使用了new关键字，则派生类的方法或属性会隐藏基类的方法或属性。使用新关键字的实例方法将会隐藏具有相同方法名和参数列表的基础实例方法。

需要注意的是，隐藏不是真正的多态，因为它不允许在基类引用中访问隐藏的成员。要完全覆盖一个基类的成员，您应该使用override关键字来重写该成员。如果您不想重写基类的成员，或者覆盖它的特定实现而不是完全覆盖它，就应该使用new关键字来隐藏它。

当在C#编程中，重写（override）和隐藏（new）发生的条件如下：

重写（override）发生的条件：
1. 子类（派生类）必须继承自父类（基类）。
2. 子类的方法或属性与父类的方法或属性具有相同的名称、参数列表和返回类型。
3. 子类使用override关键字来声明覆盖父类的方法或属性。

隐藏（new）发生的条件：
1. 子类（派生类）必须继承自父类（基类）。
2. 子类的方法或属性与父类的方法或属性具有相同的名称。
3. 子类的方法或属性的参数列表或返回类型与父类的方法或属性不同。
4. 子类使用new关键字来声明隐藏父类的方法或属性。

下面是一个简单的代码示例来说明重写和隐藏的使用：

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
    public new void MakeSound() {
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
        animal3.MakeSound(); // Output: Animal makes a sound

        Cat cat = new Cat();
        cat.MakeSound(); // Output: Cat meows
    }
}
```

在上述示例中，Animal类是基类，Dog和Cat类是派生类。

- Dog类中的MakeSound方法使用了override关键字，重写了基类Animal的MakeSound方法。在Main函数中，用基类引用animal2指向Dog类的实例，当调用MakeSound方法时，实际上调用的是Dog类中重写的方法，输出结果为"Dog barks"。

- Cat类中的MakeSound方法使用了new关键字，隐藏了基类Animal的MakeSound方法。在Main函数中，用基类引用animal3指向Cat类的实例，当调用MakeSound方法时，由于使用了new关键字，所以调用的是Cat类中隐藏的方法，输出结果仍然是"Animal makes a sound"。但是，当我们使用Cat类的实例cat调用MakeSound方法时，由于实例是Cat类型，所以调用的是Cat类中的方法，输出结果为"Cat meows"。

通过这个示例，我们可以看到重写和隐藏的不同。重写是在派生类中完全替换基类的方法，而隐藏是在派生类中增加一个与基类方法同名的方法，但参数列表或返回类型不同。