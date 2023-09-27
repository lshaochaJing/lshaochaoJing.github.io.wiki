[派生结构](https://www.bilibili.com/video/BV13b411b7Ht?t=3626.7&p=30)

编程中，我们要把**不变的内容**放到基/父类中去，把**需要改变/经常变化的内容**放进派生/子类中去。在子类中书写经常改变的内容。

partial类是指一个类可以被分为多个部分进行定义，每个部分可以在不同的文件中进行定义，最终被合并成一整个类进行编译。Partial关键字用于定义partial类或者partial方法。

在C#编程中，partial类的基本语法如下：

```csharp
public partial class MyClass {
    // 第一部分定义
}

public partial class MyClass {
    // 第二部分定义
}
```

partial类的应用场景主要有以下两种：

1. 分离生成的代码。一个类可能是由代码生成器生成的，代码量很大，为了维护方便，可以将生成代码分开，在不同的文件中进行定义。
2. 多人协作开发。在一个较大的项目里，多个程序员可能同时在开发相同的类，partial类可以分开由不同的程序员进行开发，并可以在合并的时候避免代码冲突。

注意事项：

1. 一个partial类可以分为多个部分，每个部分都必须使用partial关键字进行定义。
2. 所有部分的访问修饰符必须相同，否则编译器将会抛出编译错误。
3. 所有部分的类名必须相同，否则编译器将会抛出编译错误。
4. 所有部分必须处于同一命名空间中。
5. 如果一个partial类继承自另一个partial类，则派生类只能在类的最后一个部分中定义。

可能出现的错误和解决方法：

1. 编译错误CS0753：partial类 MyPartialClass 的多个定义必须都具有相同的修饰符。  
解决方法：检查所有部分的访问修饰符是否相同，并将其修改为相同的访问修饰符。
2. 编译错误CS0260：无法对“单参构造函数”的重载进行隐式强制转换。必须显式转换类型。 
解决方法：在进行类型转换时，将其显式地转换为所需的类型。
示例代码如下：

```csharp
public partial class MyTest {
    public void TestFunc() {
        Console.WriteLine("Test!");
    }
}

public partial class MyTest {
    static void Main(string[] args) {
        MyTest t = new MyTest();  // 编译错误CS0260：无法对“单参构造函数”的重载进行隐式强制转换。
        t.TestFunc();
    }
}
``` 

解决上述问题的方法是，在类中提供一个无参数的构造函数。  
修改后的代码如下：

```csharp
public partial class MyTest {
    public void TestFunc() {
        Console.WriteLine("Test!");
    }

    public MyTest() {    // 添加无参构造函数
    }
}

public partial class MyTest {
    static void Main(string[] args) {
        MyTest t = new MyTest();  // OK
        t.TestFunc();
    }
}
```