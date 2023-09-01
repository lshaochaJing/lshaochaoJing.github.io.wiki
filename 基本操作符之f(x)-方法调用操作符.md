C# 里方法调用都要用到()。
Action 是委托，委托在创建时只需要知道方法的名称，不调用方法，所以只会用到方法名（不加()）。当然最终myAction();也用到了方法调用操作符()。

***
```csharp
using System;  // 导入System命名空间

namespace OperatorsExample  // 命名空间OperatorsExample
{
    class Program  // Program类
    {
        static void Main(string[] args)  // 入口方法，程序从这里开始执行
        {
            var c = new Calculator();  // 创建一个Calculator类型的对象c

            // 使用Calculator对象的Add方法进行加法计算，将结果赋值给变量x
            double x = c.Add(3.0, 4.6);
            Console.WriteLine(x);  // 输出x的值

            // 创建一个Action类型的对象myAction，并将Calculator对象的PrintHello方法赋值给myAction
            Action myAction = new Action(c.PrintHello);
            myAction();  // 调用myAction对象，触发Calculator对象的PrintHello方法的执行
        }
    }

    class Calculator  // Calculator类
    {
        // 加法计算方法，接收两个参数a和b，返回a加b的结果
        public double Add(double a,double b)
        {
            return a + b;
        }

        // 打印Hello的方法
        public void PrintHello()
        {
            Console.WriteLine("Hello");
        }
    }
}
```

***

代码的输出结果为：

***

```
7.6
Hello
```

***

### 输出结果解释：

- `7.6`：表示调用Calculator对象的Add方法传入3.0和4.6进行加法运算的结果。
- `Hello`：表示调用Calculator对象的PrintHello方法输出的结果。

### 在C#中，调用方法的基本语法如下：

***

```csharp
方法名(参数列表);
```

***

### 具体来说，调用方法的基本步骤如下：

1. 写出方法的名称，紧接着使用圆括号`()`包围方法的参数列表。
2. 将需要传递给方法的参数值放入圆括号中，多个参数之间使用逗号`,`分隔。
3. 分号`;`表示语句的结束。

### C#中可以调用的方法有以下几种类型：

1. 实例方法：通过创建类的对象，使用对象调用方法。
2. 静态方法：直接通过类名调用方法，不需要创建类的对象。
3. 扩展方法：在C#中可以通过扩展方法为现有的类添加新的方法。

### 下面是对于每种方法类型的调用方式的示例：

1. 调用实例方法：

***

```csharp
ClassName obj = new ClassName();
obj.MethodName(参数列表);
```

***

2. 调用静态方法：

***

```csharp
ClassName.MethodName(参数列表);
```

***

3. 调用扩展方法：

***

```csharp
使用扩展方法的对象.扩展方法名(参数列表);
```

***

需要注意的是，扩展方法必须定义在静态类中，并且第一个参数是要扩展的类型，使用`this`关键字进行修饰。

例如，给定一个扩展方法，可以将字符串中的所有字符转换为大写字母：

***

```csharp
public static class StringExtensions
{
    public static string ToUpperCase(this string str)
    {
        return str.ToUpper();
    }
}
```

***

使用这个扩展方法：

***

```csharp
string myString = "hello";
string result = myString.ToUpperCase();
Console.WriteLine(result);
```

***

以上代码将输出 "HELLO"。

在C#中，我们可以根据需要选择适合的方法调用方式，来执行我们想要的操作。

**扩展阅读：**
### 实例方法与静态方法的区别
实例方法（Instance Method）和静态方法（Static Method）在C#中有以下几个区别：

 **1. 调用方式**：
>    - 实例方法需要通过创建类的对象，使用对象调用方法。
>    - 静态方法可以直接通过类名调用，不需要创建类的对象。

 **2. 访问对象成员：**
>    - 实例方法可以直接访问和操作对象的实例成员（如实例变量、实例方法）。
>    - 静态方法只能访问和操作静态成员（如静态变量、静态方法），不能直接访问实例成员。

 **3. 上下文：**
>    - 实例方法在调用时与特定的对象实例关联，可以操作对象的状态。
>    - 静态方法与特定的对象实例无关，独立于任何对象的状态。

下面是一些例子来说明实例方法和静态方法的区别：

***

```csharp
class MyClass
{
    public int instanceVariable = 10;
    public static int staticVariable = 20;

    public void InstanceMethod()
    {
        Console.WriteLine("Instance Method");
        Console.WriteLine("Instance Variable: " + instanceVariable);
        Console.WriteLine("Static Variable: " + staticVariable);
    }

    public static void StaticMethod()
    {
        Console.WriteLine("Static Method");
        //Console.WriteLine("Instance Variable: " + instanceVariable); // 错误，无法访问实例变量
        Console.WriteLine("Static Variable: " + staticVariable);
    }
}

class Program
{
    static void Main(string[] args)
    {
        MyClass obj = new MyClass();

        obj.InstanceMethod();  // 调用实例方法
        MyClass.StaticMethod();  // 调用静态方法
    }
}
```

***

在上面的例子中，`MyClass`类中有一个实例变量`instanceVariable`和一个静态变量`staticVariable`。类中定义了一个实例方法`InstanceMethod()`和一个静态方法`StaticMethod()`来演示区别。

在`Main()`方法中，我们创建了一个`MyClass`的对象`obj`。我们可以通过`obj`对象调用实例方法`InstanceMethod()`来访问和操作对象的实例变量和静态变量。而静态方法`StaticMethod()`可以直接通过类名调用，无需对象，但只能访问和操作静态变量。

通过运行以上代码，将会输出以下结果：

***

```
Instance Method
Instance Variable: 10
Static Variable: 20
Static Method
Static Variable: 20
```

***

这个例子清晰展示了实例方法和静态方法的区别，并且突出了它们在访问对象成员和上下文上的差异。