# C#装/拆箱

## 引言

### 1.什么是拆箱和装箱

在C#中，值类型是直接将数据存储在栈空间中；而引用类型是将数据存储在堆空间中，同时在栈空间中存储一个对该数据的引用。那么如果将一个值类型转换为一个它实现的某个接口或object会发生什么？结果必然是对一个存储位置的引用，且这个存储位置表面上存储的是这个引用类型的实例，实际上则是存储的值类型的值。这个转换称为装箱。相反的过程称为拆箱。

```csharp
int number = 10;  
// 装箱  
object obj = number;  
// 拆箱  
number = (int) obj;
```
### 装箱（从值类型转换到引用类型）需要经历如下几个步骤：

* 首先在堆上分配内存。这些内存主要用于存储值类型的数据。
* 接着发生一次内存拷贝动作，将当前存储位置的值类型数据拷贝到堆上分配好的位置。
* 最后返回对堆上的新存储位置的引用。

### 拆箱（从引用类型转换为值类型）的步骤则相反：

* 首先检查已装箱的值的类型兼容目标类型。
* 接着发生一次内存拷贝动作，将堆中存储的值拷贝到栈上的值类型实例中。
* 最后返回这个新的值。

### 2.频繁拆装箱导致性能问题
由于拆箱和装箱都会涉及到一次内存拷贝动作，因此频繁地进行拆装箱会大幅影响性能。不同于拆箱需要进行强制类型转换，装箱由于包含隐式的类型转换而更容易被忽视。
下面来看一个例子：




**装箱**是将值类型转换为引用类型，而**拆箱**则相反，将引用类型转换为值类型。

### 装箱的基本语法是：

```
object obj = <值类型>
```

### 而拆箱的基本语法是：

```
<值类型> val = (<值类型>)<引用类型>
```

### 装箱与拆箱的应用场景，通常在以下情况下使用：

1. 可以将值类型转换为引用类型，方便进行参数传递和存储；
2. 在反射机制中，往往需要将值类型转换为引用类型；
3. 在集合类中，可以将值类型放置到集合类中；
4. 在一些特殊情况下，需要将值类型转换为object类型。

### 使用装箱与拆箱时，需要注意以下几点：

1. 装箱和拆箱操作会带来一定的性能损失，因此在频繁调用的场景下需要慎重使用；
2. 当进行装箱和拆箱操作时，需要注意类型之间的兼容性。如果类型不兼容，会出现异常。

### 可能出现的错误有以下几种情况：

1. 当拆箱时，引用类型不是原有的值类型时，会抛出异常，可以使用"is"操作符进行类型判断；
2. 当装箱时，值类型是null时，会抛出异常；
3. 同一块内存只能装箱一次，多次装箱会导致出现不可预期的结果；
4. 进行装箱操作时，需要注意装箱后的对象不能修改；

例如，在拆箱时可以使用is操作符判断类型：

```
object obj = "test";
if (obj is string)
{
    string s = (string)obj;
    Console.WriteLine(s);
}
else
{
    Console.WriteLine("类型不匹配");
}
```

出现错误时，可以使用try-catch语句来捕获异常并处理：

```
int a = 10;
object obj = a;

try
{
    string s = (string)obj;
}
catch(Exception e)
{
    Console.WriteLine("发生异常：" + e.Message);
}
```
```
int a = 100;
```
这段代码定义了一个整型变量a，并且将其初始化为100。

```
object x;
```

这段代码定义了一个对象类型变量x，但是没有将其初始化。

```
x = a;
```
这段代码将变量a的值转换为对象类型，并赋值给变量x。

经过上述处理后，变量x的值就是整型数值100的对象表示。

最终的代码如下：

```c#
using System;
public class Program
{
    public static void Main()
    {
        int a = 100;        // 定义整型变量a并初始化为100
        object x;           // 定义对象类型变量x
        x = a;              // 将a转换为对象赋值给x
        Console.WriteLine(x);   // 输出变量x的值
    }
}
```

输出结果为：

```
100
```

![装箱](https://cdn.nlark.com/yuque/0/2018/png/101969/1541986096863-7cae610e-16ca-46e8-b476-c3cb8619c1e8.png?x-oss-process=image%2Fresize%2Cw_599%2Climit_0)

**装箱**

```
int a = 100;
```
这段代码定义了一个整型变量a，并且将其初始化为100。

```
object x;
```

这段代码定义了一个对象类型变量x，但是没有将其初始化。

```
x = a;
```
这段代码将变量a的值赋给变量x。由于对象类型可以接收值类型的值，所以这里发生了隐式的装箱操作，将整型数值100装箱为一个对象，并将其赋给变量x。

最终的代码如下：

```c#
using System;

public class Program
{
    public static void Main()
    {
        int a = 100;        // 定义整型变量a并初始化为100
        object x;           // 定义对象类型变量x
        x = a;              // 进行隐式装箱，将变量a的值赋给变量x
        Console.WriteLine(x);   // 输出变量x的值
    }
}
```

输出结果为：

```
100
```
![装箱成功](https://cdn.nlark.com/yuque/0/2018/png/101969/1541986150537-4e0c65e4-a03f-4cc0-9e15-1309de326e26.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)


**拆箱**

```
int a = 100;
```
这段代码定义了一个整型变量a，并且将其初始化为100。

```
object x;
```

这段代码定义了一个对象类型变量x，但是没有将其初始化。

```
x = a;
```
这段代码将变量a的值赋给变量x。由于对象类型可以接收值类型的值，所以这里发生了隐式的装箱操作，将整型数值100装箱为一个对象，并将其赋给变量x。

```
int b = (int)x;
```
这段代码将变量x拆箱为整型数值并赋值给变量b。由于x中存储的就是整型数值100，因此这里的拆箱操作成功。

最终的代码如下：

```c#
using System;

public class Program
{
    public static void Main()
    {
        int a = 100;        // 定义整型变量a并初始化为100
        object x;           // 定义对象类型变量x
        x = a;              // 进行隐式装箱，将变量a的值赋给变量x
        int b = (int)x;     // 进行拆箱操作，并将结果赋给变量b
        Console.WriteLine(b);   // 输出变量b的值
    }
}
```

输出结果为：

```
100
```

![拆箱](https://cdn.nlark.com/yuque/0/2018/png/101969/1541986189842-7663ab16-ce0e-4ae5-ab6e-8be97a8f6fc4.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)


## 类型转换

> ● 隐式（implicit）类型转换
* >   ○ 不丢失精度的转换
* >   ○ 子类向父类的转换
* >   ○ 装箱

> ● 显式（explicit）类型转换
* >   ○ 有可能丢失精度（甚至发生错误）的转换，即 cast
* >   ○ 拆箱
* >   ○ 使用 Convert 类
* >   ○ ToString 方法与各数据类型的 Parse/TryParse 方法

> ● 自定义类型转换操作符
* >   ○ 示例

[装箱与拆箱](https://www.yuque.com/yuejiangliu/dotnet/timothy-csharp-006-007#f8226ac4)之前讲过，这里不在细讲，只列出来。


### 拓展阅读：

> 注：
> 1. 将结构体转换为接口时要装箱
> 2. 结构体不能有基类或基结构体，只可以实现接口

**《结构体可以实现接口》**

```
class Program
{
    static void Main(string[] args)
    {
        var stu1 = new Student { Id = 101, Name = "Timothy" };
        stu1.Speak();
    }
}
```
这段代码定义了一个"Program"类，并在Main方法中创建了一个Student对象stu1，然后调用了对象的Speak方法。

```
interface ISpeak
{
    void Speak();
}
```
这段代码定义了一个名为ISpeak的接口，接口中定义了一个方法Speak。

```
struct Student : ISpeak
{
    public int Id { get; set; }

    public string Name { get; set; }

    public void Speak()
    {
        Console.WriteLine($"I'm #{Id} student {Name}");
    }
}
```
这段代码定义了一个名为Student的结构体，实现了ISpeak接口，结构体中包含Id和Name两个属性，以及Speak方法。

最终的代码如下：

```c#
using System;

interface ISpeak
{
    void Speak();
}

struct Student : ISpeak
{
    public int Id { get; set; }

    public string Name { get; set; }

    public void Speak()
    {
        Console.WriteLine($"I'm #{Id} student {Name}");
    }
}

class Program
{
    static void Main(string[] args)
    {
        var stu1 = new Student { Id = 101, Name = "Timothy" };
        stu1.Speak();
    }
}
```

输出结果为：

```
I'm #101 student Timothy
``` 

执行结果说明：程序运行后，输出了结构体Student中的Id和Name属性，并使用字符串插值形式输出了一句话，包含了学生的序号和姓名。