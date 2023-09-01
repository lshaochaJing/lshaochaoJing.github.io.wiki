**new 操作符的基本功能**


```plaintext
static void Main(string[] args)
{
    // 在内存中创建类型实例，调用实例构造器
    // 把实例地址通过赋值操作符交给访问它的变量
    var myForm = new Form();

    // new 操作符可以调用实例的初始化器
    var myForm2 = new Form()
    {
        Text = "Hello",
        FormBorderStyle=FormBorderStyle.SizableToolWindow
    };

    // new 一次性变量：利用实例的初始化器直接 new 对象后，马上执行方法，然后就不管它了，随着 GC 去处理它
    new Form() { Text = "Hello" }.ShowDialog();
}
```

**通过 C# 的语法糖，我们在声明常用类型的变量时不需要 new 操作符。**

```plaintext
// 通过 C# 的语法糖，我们在声明常用类型的变量时不需要 new 操作符
string name = "Tim";
string name2 = new string(new char[]{ 'T', 'i', 'm' });

int[] myArray1 = { 1, 2, 3, 4 };
int[] myArray2 = new int[4];
```

**为匿名类型创建对象。**
```plaintext
// new 为匿名类型创建对象，并且用隐式类型变量（var）来引用这个实例
var person = new { Name = "Mr.Okay", Age = true,Dob=true };
Console.WriteLine(person.Name);
Console.WriteLine(person.Age);
Console.WriteLine(person.GetType().Name);
```

![new](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071192665-d0866d99-bcdf-48a2-9603-fe295a60392b.png?x-oss-process=image%2Fresize%2Cw_381%2Climit_0)

**new 操作符会导致依赖紧耦合，可以通过依赖注入模式来将紧耦合变成相对松的耦合。**
```plaintext
// new 操作符功能强大，但会造成依赖。new 出 myForm 后，Program class 就依赖到 myForm 上了，
// 一旦 myForm 运行出错，Program 类也会出问题。
// 通过设计模式中的依赖注入模式来将紧耦合变成相对松的耦合
var myForm = new Form() { Text = "Hello" };
```

**new 作为关键字：**
```plaintext
class Program
{
    static void Main(string[] args)
    {
        var stu = new Student();
        stu.Report();
        var csStu = new CsStudent();
        csStu.Report();
    }
}

class Student
{
    public void Report()
    {
        Console.WriteLine("I'm a student.");
    }
}

class CsStudent:Student
{
    // new 修饰符
    new public void Report()
    {
        Console.WriteLine("I'm CS student.");
    }
}
```

在C#中，`new` 操作符有以下几个应用场景和注意事项：

1. 创建对象实例：
   `new` 操作符可用于创建对象的新实例。基本语法为：
   ```csharp
   ClassName objectName = new ClassName();
   ```
   示例代码：
   ```csharp
   // 创建 Person 对象的新实例
   Person person = new Person();
   ```

2. 调用构造函数：
   使用 `new` 关键字来调用类的构造函数，可以在创建对象时执行特定的初始化操作。注意事项：
   - 如果类定义了多个构造函数，需要根据所需的参数选择适当的构造函数。
   - 构造函数的调用顺序是基于继承关系的，派生类会先调用基类的构造函数。
   - 在构造函数内部，可以使用 `this` 关键字调用同一个类中的其他构造函数，或者使用 `base` 关键字调用基类的构造函数。

   示例代码：
   ```csharp
   // 调用带参数的构造函数创建 Coffee 对象的新实例
   Coffee coffee = new Coffee("Latte");
   ```

3. 覆盖和隐藏成员：
   使用 `new` 关键字可以在派生类中重写（覆盖）基类的成员或隐藏（隐藏屏蔽）基类的成员。注意事项：
   - 如果在派生类中使用 `new` 关键字来隐藏基类的成员，编译器会发出警告，推荐使用 `override` 关键字来明确表示重写基类成员。

   示例代码：
   ```csharp
   class Animal
   {
       public virtual void Speak()
       {
           Console.WriteLine("Animal speaks.");
       }
   }

   class Dog : Animal
   {
       public override void Speak()
       {
           Console.WriteLine("Dog barks.");
       }
   }

   Animal animal = new Animal();
   animal.Speak();  // 输出: "Animal speaks."

   Dog dog = new Dog();
   dog.Speak();  // 输出: "Dog barks."

   Animal animalDog = new Dog();
   animalDog.Speak();  // 输出: "Dog barks."
   ```

4. 注意事项：
   - `new` 关键字只能用于隐藏成员，不能用于重写虚方法。要重写基类的虚方法，使用 `override` 关键字。
   - 使用 `new` 关键字隐藏基类成员时，如果通过基类引用调用成员，将会调用基类的成员；如果通过派生类引用调用成员，将会调用派生类的成员。

总结来说，`new` 操作符在C#中有多个应用场景：创建对象实例、调用构造函数以及覆盖和隐藏成员。在使用 `new` 操作符时需要注意选用适当的构造函数、明确重写或隐藏的成员等。



