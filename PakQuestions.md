1、C#中的枚举方法应该如何使用
在 C# 中，枚举（Enum）是一种特殊的数据类型，用来定义一组常量，它们有着相同的类型和值。枚举类型常用于程序中需要明确表述某些值的场景，例如一个人的性别，一周的天数等。下面是如何在 C# 中使用枚举的方法：

1. 定义枚举类型

   在 C# 中，可以通过使用 `enum` 关键字来定义一个枚举类型，语法如下：

***

   ```csharp
   enum Gender
   {
       Male,
       Female,
       Unknown
   }
   ```

***

   在上面的例子中，定义了一个名为 `Gender` 的枚举类型，包含了三个枚举常量 `Male`、`Female`、`Unknown`。枚举常量的默认值从 0 开始，每个枚举常量的值依次增加 1。

2. 声明和使用枚举变量

   在程序中，可以使用枚举类型的变量来存储枚举常量的值。例如：

***


   ```csharp
   Gender gender = Gender.Male;
   ```


***

   在上面的例子中，声明了一个名为 `gender` 的枚举变量，并将其赋值为 `Gender.Male`。

3. 使用枚举类型的扩展方法

   在 C# 中，可以使用枚举类型的扩展方法来获取枚举常量的名称或值。例如：

***

   ```csharp
   Console.WriteLine(nameof(Gender.Male));    // 输出 "Male"
   Console.WriteLine((int)Gender.Male);       // 输出 "0"
   ```

***

   在上面的例子中，使用 `nameof()` 方法和 `(int)` 运算符分别获取了枚举常量 `Gender.Male` 的名称和值。

通过使用枚举类型，可以使代码更加规范和易读，避免出现不必要的魔数（Magic Number）。同时，枚举类型的扩展方法可以方便地获取枚举常量的相关信息。

2、

***
class SetWindSize
{
    public SetWindSize() { 
        
    }
    [ComVisible(true)]
    public enum FromWinState
    {
        //默认大小的窗口
        Normol = 0,
        //最小化窗口
        Minimized = 1,
        //最大化窗口
        Maximized = 2
    }
}

***

我定义了一个返回值为枚举的方法，该如何调用

调用返回值为枚举类型的方法可以参考下面的代码示例：

***


```csharp
using System.Runtime.InteropServices;

***


// 假设上面的 SetWindSize 类定义放在了一个命名空间 Namespace 中

***

namespace Namespace
{
    class Program
    {
        static void Main(string[] args)
        {
            // 创建 SetWindSize 类的实例
            SetWindSize setWindSize = new SetWindSize();

            // 调用该实例的方法，并获取枚举返回值
            SetWindSize.FromWinState state = setWindSize.GetWindowState();

            // 输出枚举返回值的枚举名称和值
            Console.WriteLine(state.ToString());    // 输出 "Normol"
            Console.WriteLine((int)state);           // 输出 "0"
        }
    }
}
```

***

在上面的代码中，我们首先创建了 SetWindSize 类的实例 `setWindSize`，然后通过该实例调用方法 `GetWindowState()`，并将其返回的枚举类型值赋给枚举类型变量 `state`。最后，我们可以通过 `ToString()` 方法和 `(int)` 运算符分别获取枚举变量 `state` 的名称和值，输出到控制台。

需要注意的是，为了能够在这里使用枚举类型，我们需要在 SetWindSize 类的枚举定义前面加上 `[ComVisible(true)]` 属性，以使这个枚举类型对外可见。