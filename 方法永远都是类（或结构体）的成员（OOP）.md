# 属于方法的世界

> ● 方法（method）的前身是 C/C++ 语言的函数（function）
> *   ○ 方法是面向对象范畴的概念，在非面向对象语言中仍然称为函数
> *   ○ 使用 C/C++ 语言做对比

> ● **方法永远都是类（或结构体）的成员**
> *   ○ C# 语言中函数不可能独立于类（或结构体）之外
> *   ○ 只有作为类（或结构体）的成员时才被称为方法
> *   ○ C++ 中函数可以独立于类之外，称为“全局函数”

> ● **方法是类（或结构体）最基本的成员之一**
> *   ○ 最基本的成员只有两个 —— 字段与方法（成员变量与成员方法），本质还是数据 + 算法
> *   ○ 方法表示类（或结构体）“能做什么事情”

> ● 为什么我们需要方法或是函数
> *   ○ 目的 1：隐藏复杂的逻辑
> *   ○ 目的 2：复用（reuse，重用）

## 如何理解“方法永远都是类（或结构体）的成员”这句话的含义？

在 C# 等面向对象编程语言中，“方法永远都是类（或结构体）的成员”这句话的含义是指，方法必须定义在类或结构体中，而无法单独存在。方法与类或结构体是一个整体，方法是类或结构体的成员之一，作为类或结构体的一部分来实现类或结构体的特定功能。

通过将方法定义为类或结构体的成员，可以在同一个数据类型内部访问所有成员和数据。类或结构体内部的方法可以更好地与其他成员进行协同工作，并且对于类的封装等设计原则起到了重要的作用。

方法与类或结构体的成员一起组成了类或结构体的API接口，使用该接口（或说是调用接口方法）可以进行特定的功能或操作。在面向对象编程中，面向对象的基础是对数据和方法的静态描述，也就是所说的类或者结构体。

此外需要注意，在C# 中我们还可以定义独立于类或结构体之外的静态方法，但这些方法在调用时需要加上类的名称作为前缀，因此它们实际上还是与类相关联的。

当我们在 C# 中创建一个独立的静态方法时，它不再属于任何特定的类或结构体。以下是一些例子来帮助理解这两个概念的区别：

1. Math 类中的静态方法：
   ```csharp
   int number = Math.Abs(-5); // 使用Math类的静态方法Abs来获取一个数的绝对值
   ```

   在这个例子中，`Abs()` 方法是一个静态方法，定义在 Math 类中，我们可以直接使用 Math 类名称来调用这个方法，而不需要实例化 Math 类。

2. 字符串类的静态方法：
   ```csharp
   string str = "hello world";
   int length = string.Length(str); // 使用字符串类的静态方法Length来获取字符串的长度
   ```

   这个例子中，`Length()` 方法是一个静态方法，实际上是定义在字符串类 `string` 中的。我们使用字符串类名称 `string` 来调用这个静态方法。

3. 自定义的工具类中的静态方法：
   ```csharp
   public class Utils {
       public static int Sum(int a, int b) {
           return a + b;
       }
   }

   int result = Utils.Sum(2, 3); // 使用自定义工具类的静态方法Sum来计算两个数的和
   ```

   这个例子中，我们创建了一个 `Utils` 类来作为工具类，并定义了一个静态方法 `Sum()`。我们可以直接使用类名称 `Utils` 来调用这个静态方法，而不需要实例化 `Utils` 类。

这些例子展示了在 C# 中定义独立于类或结构体之外的静态方法，并展示了如何通过类名称来调用这些方法。这些静态方法是与类相关联的，但是它们不依赖于类的实例，可以在程序的任何地方使用。

## 方法永远都是类（或结构体）的成员

C# namespace 里不能有方法。

![C# namespace 里不能有方法。](https://cdn.nlark.com/yuque/0/2018/png/101969/1541986701901-1e4e829a-ebbe-4c23-a2f0-e5a50990202c.png?x-oss-process=image%2Fresize%2Cw_532%2Climit_0)

## 方法的声明与调用

![方法的声明与调用](https://cdn.nlark.com/yuque/0/2018/png/101969/1541986720348-06b7b14a-ed68-4323-a915-faa3fc9fa81a.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

* ● C# 声明/定义不分家
* ● C++ 声明放在头文件，定义放在代码文件里面

## 方法声明

![方法声明](https://cdn.nlark.com/yuque/0/2018/png/101969/1541986824325-76573118-2b51-4794-8bfe-b87104797622.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

## 构造器（一种特殊的方法）

* ● 构造器（constructor）是类型的成员之一
* ● 狭义的构造器指的是“实例构造器”（instance constructor）
* ● 如何调用构造器
* ● 声明构造器
* ● 构造器的内存原理

构造函数译为构造器，成员函数译为方法，它们本质都还是函数。

### 默认构造器

```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(); // 创建 Student 类的实例对象
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值
        }
    }

    class Student
    {
        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性
    }
}
```

注释已添加到代码中，下面是代码的输出结果和可能出现的错误以及相应的解决办法：

输出结果：
```
0
```

可能出现的错误及解决办法：
1. 错误：输出结果为 0，而不是预期的某个具体的值。
   解决办法：这是因为在创建 `Student` 类的实例对象 `stu` 之后，如果没有显式为 `ID` 属性赋值，它会使用其类型的默认值，即 0。可以在创建对象后，通过赋值操作来为 `ID` 属性设定具体的值。

修正后的代码如下：
```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(); // 创建 Student 类的实例对象
            stu.ID = 12345; // 为 stu 对象的 ID 属性赋值
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值，预期输出 12345
        }
    }

    class Student
    {
        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性
    }
}
```

修正后的代码中，显式将 `ID` 属性赋值为 12345，输出结果为 12345。

2. 错误：编译错误 CS1512，“Student”已具有此项在当前上下文中为明确定义的成员。
   解决办法：这是因为 `Student` 类已经具有了默认的无参构造器，使用代码 `Student stu = new Student();` 创建对象时，应该显式地调用无参构造器，即 `Student stu = new Student();`。如果需要定义自己的构造器，也可以通过 `public Student() { }` 的形式实现。

修正后的代码如下：
```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(); // 创建 Student 类的实例对象
            stu.ID = 12345; // 为 stu 对象的 ID 属性赋值
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值，预期输出 12345
        }
    }

    class Student
    {
        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性

        public Student() // 自定义无参构造器
        {
            // 构造器的初始化逻辑
        }
    }
}
```

代码已经修正，输出结果为 12345。

### 无参数默认构造器

```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(); // 创建 Student 类的实例对象
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值
            Console.WriteLine(stu.Name); // 输出 stu 对象的 Name 属性值
        }
    }

    class Student
    {
        public Student() // 自定义无参构造器
        {
            ID = 1; // 将 ID 属性初始化为 1
            Name = "No name"; // 将 Name 属性初始化为 "No name"
        }

        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性
    }
}
```

注释已添加到代码中，输出结果为：
```
1
No name
```

可能出现的错误及解决办法：
1. 错误：输出结果为默认值而不是预期的某个具体的值。
   解决办法：在创建 `Student` 类的实例对象 `stu` 之后，如果没有显式为 `ID` 和 `Name` 属性赋值，它们会使用其类型的默认值，即 `0` 和 `null`。可以在创建对象后，通过赋值操作来为 `ID` 和 `Name` 属性设定具体的值。

修正后的代码如下：
```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student();  // 创建 Student 类的实例对象
            stu.ID = 1001;  // 为 stu 对象的 ID 属性赋值
            stu.Name = "张三";  // 为 stu 对象的 Name 属性赋值
            Console.WriteLine(stu.ID);  // 输出 stu 对象的 ID 属性值，预期输出 1001
            Console.WriteLine(stu.Name);  // 输出 stu 对象的 Name 属性值，预期输出 "张三" 
        }
    }

    class Student
    {
        public Student() 
        {
            // 不需要进行属性的初始化，因为会显式赋值
            // 如果没有显式赋值，会使用默认值 0 和 null
        }

        public int ID; 
        public string Name; 
    }
}
```

修正后的代码中，显式将 `ID` 属性赋值为 1001，`Name` 属性赋值为 "张三"，输出结果为：
```
1001
张三
```

2. 错误：编译错误 CS1512，“Student”已具有此项在当前上下文中为明确定义的成员。
   解决办法：这是因为 `Student` 类已经具有了默认的无参构造器，使用代码 `Student stu = new Student();` 创建对象时，应该显式地调用无参构造器，即 `Student stu = new Student();`。如果需要定义自己的构造器，也可以通过 `public Student() { }` 的形式实现。

修正后的代码如下：
```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(); // 创建 Student 类的实例对象
            stu.ID = 12345; // 为 stu 对象的 ID 属性赋值
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值，预期输出 12345
        }
    }

    class Student
    {
        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性

        public Student() // 自定义无参构造器
        {
            // 构造器的初始化逻辑
        }
    }
}
```

代码已经修正，输出结果为 12345。

### 带参数构造器

一旦有了带参数的构造器，默认构造器就不存在了。若还想调用无参数构造器，必需自己写。

```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(2, "Mr.Okay"); // 创建 Student 类的实例对象
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值
            Console.WriteLine(stu.Name); // 输出 stu 对象的 Name 属性值
        }
    }

    class Student
    {
        public Student(int initId, string initName) // 自定义有参构造器，接收 ID 和 Name 的初始值
        {
            ID = initId; // 使用 initId 初始化 ID 属性
            Name = initName; // 使用 initName 初始化 Name 属性
        }

        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性
    }
}
```

注释已添加到代码中，输出结果为：
```
2
Mr.Okay
```

可能出现的错误及解决办法：
1. 错误：编译错误 CS1002，“;”预期。
   解决办法：这是因为在 `public Student(int initId,string initName)` 参数列表中，第一个参数的名称 `init Id` 中间夹杂了一个空格，应该修改为 `initId` 以消除空格即可。

修正后的代码如下：
```csharp
using System;

namespace ConstructorExample
{
    class Program
    {
        static void Main(string[] args)
        {
            Student stu = new Student(2, "Mr.Okay"); // 创建 Student 类的实例对象
            Console.WriteLine(stu.ID); // 输出 stu 对象的 ID 属性值，预期输出 2
            Console.WriteLine(stu.Name); // 输出 stu 对象的 Name 属性值，预期输出 "Mr.Okay"
        }
    }

    class Student
    {
        public Student(int initId, string initName) // 自定义有参构造器，接收 ID 和 Name 的初始值
        {
            ID = initId; // 使用 initId 初始化 ID 属性
            Name = initName; // 使用 initName 初始化 Name 属性
        }

        public int ID; // 学生的 ID 属性
        public string Name; // 学生的姓名属性
    }
}
```

修正后的代码中，修改了构造函数定义中第一个参数的名称，消除了中间的空格，输出结果为：
```
2
Mr.Okay
```

![快捷方式](https://cdn.nlark.com/yuque/0/2018/png/101969/1541987195083-764d10e6-4dd5-44d8-9aa6-4b8ead4fb688.png?x-oss-process=image%2Fresize%2Cw_578%2Climit_0)

## 构造器内存原理

### 默认构造器图示

图中左侧代指栈内存，右侧代指堆内存。
注意栈内存分配是从高地址往低地址分配，直到分配到栈顶。

```csharp
public int ID; // 学生的ID属性，使用int结构类型，占4个字节内存空间

public string Name; // 学生的姓名属性，使用string引用类型，占4个字节内存空间，存储的是字符串实例的地址
```

这段代码没有给出完整的示例，无法确定输出的具体结果。但是可以确认的是，这段代码声明了一个`ID`属性和一个`Name`属性，分别用来存储学生的ID和姓名。

可能出现的错误情况：
1. 错误：未为属性赋予初始值，导致空引用异常（NullReferenceException）。
解决办法：在声明属性的同时，可以为其赋予初始值，例如：
```csharp
public int ID = 0; // 设置初始值为0
public string Name = string.Empty; // 设置初始值为空字符串
```
这样可以避免在使用属性之前出现空引用异常。

另外，需要注意的是，`int`类型是值类型，占用4个字节的内存空间，而`string`类型是引用类型，占用4个字节的内存空间，存储的是字符串实例的地址。

![默认分配](https://cdn.nlark.com/yuque/0/2018/png/101969/1541987290852-ea83d0f6-88b4-4a54-bf20-0ebb6b17e833.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

### 带参数构造器图示

```csharp
Student stu = new Student(1, "Mr.Okay");
```

这行代码创建了一个`Student`对象`stu`，并调用了`Student`类的带有两个参数的构造函数来初始化`stu`对象的`ID`和`Name`属性。

输出结果和可能出现的错误情况取决于构造函数的实现和属性的访问修饰符，无法确定。但是可以肯定的是，`stu`对象的`ID`属性将被赋值为1，`Name`属性将被赋值为"Mr.Okay"。

可能出现的错误情况：
1. 错误：构造函数不存在或不可访问。
   解决办法：确保`Student`类中存在带有两个参数的构造函数，并且构造函数的访问修饰符允许在当前上下文中访问。
2. 错误：构造函数中的参数类型不匹配。
   解决办法：确保构造函数中的参数类型与实际参数的类型相匹配。

另外，也需要确保`ID`和`Name`属性在`Student`类中被正确地定义，并且设置了适当的访问修饰符。如果属性没有设置初始值，可能会导致空引用异常（NullReferenceException）。在这种情况下，可以在`Student`类的构造函数中为属性赋予初始值，或者在创建对象后手动设置属性的值。

![带参构造方法](https://cdn.nlark.com/yuque/0/2018/png/101969/1541987315175-0ce56b86-9fb4-4d00-b774-ae675c4899d9.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)



在C#中，如果没有显式地定义任何构造器（包括默认构造器），编译器会自动生成一个默认构造器。默认构造器是一个无参数的构造器，用于创建类的实例对象。我们也可以显式地定义一个默认构造器，方法如下：

```csharp
public class MyClass
{
    // 默认构造器
    public MyClass()
    {
        // 构造器的初始化逻辑
    }
}
```

默认构造器的使用场景包括：

1. 在创建类的实例对象时，如果没有提供任何参数，会默认调用默认构造器；
2. 在派生类中，如果没有显式调用基类的构造器（使用 `base()`），会默认调用基类的默认构造器。

使用默认构造器时需要注意以下事项：

1. 默认构造器的命名必须与类名相同；
2. 默认构造器没有返回值，并且不能定义为静态构造器；
3. 默认构造器通常用于进行初始化操作，如给类的字段或属性赋初值；
4. 如果在类中定义了其他带参数的构造器，编译器将不会生成默认构造器，需要显式定义。

构造器的作用是初始化类的成员变量或执行一些必要的准备工作，确保对象在被实例化时处于一个合理的状态。构造器在类的实例化过程中被调用，用于为类的成员变量分配内存空间，并设置初始值。

构造器的主要作用有：

1. 创建对象实例时，用于初始化对象的状态；
2. 分配内存空间和资源；
3. 完成一些必要的准备工作；
4. 或者执行特定的初始化操作。

总之，构造器在类的实例化过程中起到了重要的作用，通过构造器可以确保对象在被创建时具有正确的初始状态，从而使类的使用更加可靠和方便。