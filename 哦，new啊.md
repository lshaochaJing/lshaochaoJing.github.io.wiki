在 C# 中，`new` 操作符具有以下主要功能：

1. 创建对象并调用构造函数：通过使用 `new` 操作符，可以创建新的对象实例，并调用对象的构造函数进行初始化。这是 `new` 操作符最常见和基本的功能。

   例如：
   ```csharp
   // 定义一个名为 Person 的类
   class Person
   {
       public string Name { get; set; }

       public Person(string name) // 构造函数
       {
           Name = name;
       }
   }

   // 创建名为 alice 的 Person 对象
   var alice = new Person("Alice");
   Console.WriteLine($"Hello, {alice.Name}!");
   ```

而 `new` 操作符的附加功能如下：

1. 重写父类的方法：在派生类中使用 `new` 关键字隐藏基类的同名方法。这可以在派生类中重新定义方法实现，而不会影响基类中的方法。

   例如：
   ```csharp
   class Animal
   {
       public virtual void MakeSound()
       {
           Console.WriteLine("Animal makes sound");
       }
   }

   class Dog : Animal
   {
       public new void MakeSound()
       {
           Console.WriteLine("Dog barks");
       }
   }

   Animal animal = new Dog(); // 使用基类的引用指向派生类的实例
   animal.MakeSound(); // 输出为 "Animal makes sound"，使用基类中的方法

   Dog dog = new Dog();
   dog.MakeSound(); // 输出为 "Dog barks"，使用派生类中的方法
   ```

2. 隐藏成员：在派生类中使用 `new` 关键字隐藏基类中的同名成员。这样可以在派生类中重新定义成员，而不会使用或影响基类中的成员。

   例如：
   ```csharp
   class Shape
   {
       public void Draw()
       {
           Console.WriteLine("Drawing shape");
       }
   }

   class Circle : Shape
   {
       public new void Draw()
       {
           Console.WriteLine("Drawing circle");
       }
   }

   Shape shape = new Circle(); // 使用基类的引用指向派生类的实例
   shape.Draw(); // 输出为 "Drawing shape"，使用基类中的方法

   Circle circle = new Circle();
   circle.Draw(); // 输出为 "Drawing circle"，使用派生类中的方法
   ```

需要注意的是，`new` 操作符的主要功能是创建对象并调用构造函数，而附加功能是通过 `new` 关键字隐藏父类的成员或方法。

