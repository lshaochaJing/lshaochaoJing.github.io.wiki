类型转换

> ● 隐式（implicit）类型转换
>  *   ○ 不丢失精度的转换
>  *   ○ 子类向父类的转换
>  *   ○ 装箱

>  ● 显式（explicit）类型转换
>  *   ○ 有可能丢失精度（甚至发生错误）的转换，即 cast
>  *   ○ 拆箱
>  *   ○ 使用 Convert 类
>  *   ○ ToString 方法与各数据类型的 Parse/TryParse 方法

>  ● 自定义类型转换操作符
>  *   ○ 示例

[装箱与拆箱](https://www.yuque.com/yuejiangliu/dotnet/timothy-csharp-006-007#f8226ac4)之前讲过，这里不在细讲，只列出来。

## 隐式（implicit）类型转换

### 不丢失精度的转换

《C# 定义文档》6.1.2 隐式数值转换 
隐式数值转换为：
* ● 从 sbyte 到 short、int、long、float、double 或 decimal。
* ● 从 byte 到 short、ushort、int、uint、long、ulong、float、double 或 decimal。
* ● 从 short 到 int、long、float、double 或 decimal。
* ● 从 ushort 到 int、uint、long、ulong、float、double 或 decimal。
* ● 从 int 到 long、float、double 或 decimal。
* ● 从 uint 到 long、ulong、float、double 或 decimal。
* ● 从 long 到 float、double 或 decimal。
* ● 从 ulong 到 float、double 或 decimal。
* ● 从 char 到 ushort、int、uint、long、ulong、float、double 或 decimal。
* ● 从 float 到 double。

从 int、uint、long 或 ulong 到 float 的转换以及从 long 或 ulong 到 double 的转换可能导致精度损失，但决不会影响数值大小。其他的隐式数值转换决不会丢失任何信息。 
不存在向 char 类型的隐式转换，因此其他整型的值不会自动转换为 char 类型。

子类向父类的转换

所有真正面向对象的语言都支持子类向父类转换。后面会讲到面向对象编程的一个核心概念 —— “多态”（polymorphism），多态就基于面向对象语言支持子类向父类的隐式转换。

当 t 转换为 h 后，在 h 里面就只能访问到 Human 类能访问的成员，不能再访问 Teach 方法。

***

以下是给代码添加注释后的示例：

```csharp
class Program
{
    static void Main(string[] args)
    {
        Teacher t = new Teacher();  // 创建Teacher类的实例
        Human h = t;  // 使用强制类型转换将Teacher类型的t变量赋值给Human类型的h变量
        Animal a = h;  // 使用强制类型转换将Human类型的h变量赋值给Animal类型的a变量
        a.Eat();  // 调用a变量的Eat()方法
    }
}

class Animal
{
    public void Eat()
    {
        Console.WriteLine("Eating...");
    }
}

class Human : Animal
{
    public void Think()
    {
        Console.WriteLine("Who i am?");
    }
}

class Teacher : Human
{
    public void Teach()
    {
        Console.WriteLine("I teach programming");
    }
}
```

输出结果为：
```
Eating...
```

可能的错误情况：
1. 代码中没有明确指出可能出现的错误，但是需要注意的是，在使用类型转换时，需要确保转换的安全性和有效性，避免出现不必要的类型转换或类型转换异常情况。
2. 在 `Main` 方法中，使用强制类型转换将 `Teacher` 类型的变量 `t` 赋值给 `Human` 类型的变量 `h`，将 `Human` 类型的变量 `h` 赋值给 `Animal` 类型的变量 `a` 。在进行这种类型转换时，需要注意类型之间的继承关系和类型兼容性，避免因为类型不匹配出现编译错误或运行时异常。
3. 在调用 `a.Eat()` 方法时，会输出结果 `"Eating..."`，因为 `Animal`、`Human` 和 `Teacher` 类的 `Eat()` 方法都没有重写，所以调用父类 `Animal` 类的 `Eat()` 方法。如果在子类中实现了和父类同名的方法，可以使用 `override` 关键字进行方法重写，实现多态性。

***

## 显式（explicit）类型转换

### 有可能丢失精度（甚至发生错误）的转换，即 cast

**示例：ushort 转 uint**

***
扩展处理——以下是对代码的逐步处理：

```csharp
// 打印出ushort类型的最大值为65535
Console.WriteLine(ushort.MaxValue);
// 定义一个uint类型的变量x，并赋值为65536
uint x = 65536;
// 将x强制转换为ushort类型，并赋值给y
// 这里将一个大于ushort类型最大值的uint类型变量x转换为ushort类型变量y
// 因为ushort类型的取值范围为0~65535，所以这里y的值会溢出
ushort y = (ushort)x; 
// 打印出变量y的值
Console.WriteLine(y);
// y的值会等于0，因为ushort类型的范围为0~65535，当转换的值超出该范围时，就会产生溢出现象，结果变为0。
```

注意：代码会在执行 `ushort y = (ushort)x;` 转换时出现溢出。对于非整数类型的强制转换，转换的结果可能会产生精度损失或四舍五入等情况，需要特别注意。

以下是给代码添加注释后的示例：

```csharp
// 打印出 ushort 类型的最大值为 65535
Console.WriteLine(ushort.MaxValue);

// 声明一个 uint 类型的变量 x，并将其赋值为 65536
uint x = 65536;

// 使用强制类型转换将 uint 类型的变量 x 转换成 ushort 类型，并将结果赋值给变量 y
// 注意， ushort 类型的取值范围是 0 到 65535，因此 x 的值对应的 ushort 类型的值为 0
ushort y = (ushort)x;

// 输出变量 y 的值，应该为 0
Console.WriteLine(y);
```

输出结果为：
```
65535
0
```

可能的错误情况：
1. 在执行 `ushort y = (ushort) x;` 的类型转换操作时，如果转换的值超出了目标类型 `ushort` 的取值范围（即 0 到 65535），则会发生截断或溢出错误。
2. 在使用类型转换时，需要注意源类型和目标类型的兼容性，避免出现类型不匹配或不安全的情况。
3. 由于 `ushort` 类型具有较小的取值范围，因此需要特别注意在进行数值计算或类型转换时不要超出取值范围，避免出现逻辑错误或运行时错误。

***

《C# 定义文档》6.2.1 显式数值转换 
显式数值转换是指从一个 numeric-type 到另一个 numeric-type 的转换，此转换不能用已知的隐式数值转换（第 6.1.2 节）实现，它包括：
* ● 从 sbyte 到 byte、ushort、uint、ulong 或 char。
* ● 从 byte 到 sbyte 和 char。
* ● 从 short 到 sbyte、byte、ushort、uint、ulong 或 char。
* ● 从 ushort 到 sbyte、byte、short 或 char。
* ● 从 int 到 sbyte、byte、short、ushort、uint、ulong 或 char。
* ● 从 uint 到 sbyte、byte、short、ushort、int 或 char。
* ● 从 long 到 sbyte、byte、short、ushort、int、uint、ulong 或 char。
* ● 从 ulong 到 sbyte、byte、short、ushort、int、uint、long 或 char。
* ● 从 char 到 sbyte、byte 或 short。
* ● 从 float 到 sbyte、byte、short、ushort、int、uint、long、ulong、char 或 decimal。
* ● 从 double 到 sbyte、byte、short、ushort、int、uint、long、ulong、char、float 或 decimal。
* ● 从 decimal 到 sbyte、byte、short、ushort、int、uint、long、ulong、char、float 或 double。

显示类型转换还要特别注意有符号类型数据与无符号类型数据间的转换。有符号类型的最高位为符号位，如果其为负数（最高位为 1 ），将其转为无符号类型时必需注意。

## 使用 Convert 类

以下是对代码的注释：

```csharp
double result = x + y;         // 将 x 和 y 的值相加并赋值给 result 变量
tb3.Text = Convert.ToString(result); // 将 result 的值转换为字符串后赋值给名为 tb3 的文本框控件
```

代码的功能是将两个变量 `x` 和 `y` 的和赋值给一个名为 `result` 的 `double` 类型变量，然后将 `result` 变量的字符串表示转换为 `string` 类型并赋值给一个名为 `tb3` 的文本框控件的 `Text` 属性。

由于代码中没有给出变量 `x` 和 `y` 的具体数值，无法确定实际的计算结果。在进行类型转换时，需要确保数据的类型和范围匹配，避免出现溢出、精度丢失或转换异常等错误。另外，还需要注意在对 `tb3` 控件进行赋值操作时，确保该控件存在且可用，避免出现空引用异常。

## ToString 方法与各数据类型的 Parse/TryParse 方法

**ToString 示例：**

以下是对代码的注释：

```csharp
double result = x + y;         // 使用 x 和 y 的值计算 result 的值
tb3.Text = Convert.ToString(result); // 将 result 的值转换为字符串类型并赋值给 TextBox 控件 tb3
```

代码的功能是将两个变量 `x` 和 `y` 的和赋值给一个 `double` 类型的变量 `result`，然后将 `result` 变量的值转换为字符串后赋值给一个名为 `tb3` 的 `TextBox` 控件。

由于代码中没有给出变量 `x` 和 `y` 的类型和初始值，因此不能确定实际的计算结果和类型转换操作是否正确。在使用 `Convert.ToString()` 方法进行类型转换时，需要注意数据的类型和取值范围，避免出现异常或精度丢失的情况。

C# 的所有数据类型都源自于 Object 类，而 Object 类就有 ToString 方法，即 C# 中所有类型都有 ToString 方法。 

![ToString](https://cdn.nlark.com/yuque/0/2018/png/101969/1542072443274-8013b43f-37d6-44d4-a7c1-1f41b49974ab.png?x-oss-process=image%2Fresize%2Cw_308%2Climit_0)

**Parse 只能解析格式正确的字符串数据类型。**

以下是对代码的注释：

```csharp
double x = double.Parse(tb1.Text);  // 从名为 tb1 的文本框控件中读取输入的字符串，并将其解析为 double 类型的数值，并将其赋值给 double 类型的 x 变量。
```

代码的功能是从名为 `tb1` 的文本框控件中读入一个字符串，并将其解析为 `double` 类型的浮点数并将其赋给变量 `x`。

可能出现的错误情况如下：

1. 如果文本框中的输入字符串不是有效的 `double` 类型变量，则会引发 `FormatException` 异常。例如，输入了一个包含非数字字符的字符串。
2. 如果文本框中的输入字符串为空或 `null`，则会引发 `ArgumentNullException` 异常。要避免这种情况，请确保对 `tb1` 的文本框控件进行有效的输入检查或添加默认值。
3. 在进行类型转换时，需要确保源字符串的格式和范围与目标类型兼容，否则可能会发生精度损失、四舍五入或溢出等情况。
4. 如果文本框控件 `tb1` 不存在或者无法使用，则会出现 `NullReferenceException` 异常。要避免这种情况，应确保在使用控件之前先进行有效性检查。

以下是针对可能出现的错误情况的解决方法：

1. 如果在进行类型转换时发生 `FormatException` 异常，可以使用 `double.TryParse()` 方法代替 `double.Parse()` 方法，该方法可以在转换失败时返回 `false`，无需引发异常。或者在 `double.Parse()`方法的调用地方使用 `try-catch` 语句捕获并处理异常。

例如，使用 `double.TryParse()` 方法：

```csharp
double x;
if (double.TryParse(tb1.Text, out x))
{
    // 转换成功
}
else
{
    // 转换失败
}
```

或者，使用 `try-catch` 语句：

```csharp
try
{
    double x = double.Parse(tb1.Text);
    // ...
}
catch (FormatException ex)
{
    // 处理异常
}
```

2. 如果文本框中的输入字符串为空或 `null`，可以在使用 `double.Parse()` 方法之前对字符串进行有效性检查。例如，在输入时加入默认值，或者执行以下空引用检查：

```csharp
if (tb1 == null || string.IsNullOrEmpty(tb1.Text))
{
    // 处理错误
}
else
{
    double x = double.Parse(tb1.Text);
    // ...
}
```

3. 在进行类型转换时，需要确保源字符串的格式和范围与目标类型兼容。如果源字符串格式不可靠或存在数据不规范的情况，可以考虑使用数据验证或预处理来确保其有效性。例如，在转换之前可以使用`string.Trim()`方法删除输入字符串的前后空格，同时使用正则表达式检查输入字符串是否符合指定格式。

4. 在使用控件之前，可以先检查控件是否存在并且可用。例如，可以使用以下代码进行有效性检查：

```csharp
if (tb1 != null && !string.IsNullOrEmpty(tb1.Text))
{
    double x = double.Parse(tb1.Text);
    // ...
}
else
{
    // 处理错误
}
```

另外，还可以使用 `Debug.Assert()` 方法来在开发和测试阶段验证控件的状态和值。例如：

```csharp
Debug.Assert(tb1 != null, "tb1 is null");   // 检查 tb1 是否为 null
Debug.Assert(!string.IsNullOrEmpty(tb1.Text), "tb1.Text is null or empty");   // 检查 tb1.Text 是否为空
double x = double.Parse(tb1.Text);
// ...
``` 

**这样可以在运行时进行检查并报告错误，适用于调试或测试中。**

TryParse 通过输出变量（out）来传值。

以下是对代码的注释：

```csharp
double x;
// 尝试将文本框 tb1 中的字符串解析为 double 类型的数值，并将其赋值给 x 变量
if (double.TryParse(tb1.Text, out x))
{
    // 将文本框 tb2 中的字符串转换为 double 类型的数值，并将其赋值给 y 变量
    double y = Convert.ToDouble(tb2.Text);

    // 计算 x 和 y 的和，并将结果赋值给 result 变量
    double result = x + y;

    // 将 result 的值转换为字符串，并将其赋值给文本框 tb3 的 Text 属性
    tb3.Text = result.ToString();
}
```

代码的功能是尝试将两个文本框中的字符串解析为 `double` 类型的数值，并进行加法运算，然后将结果以字符串的形式存储到第三个文本框中。

可能出现的错误情况如下：

1. 如果文本框 tb1 中的字符串无法解析为 `double` 类型的数值（例如包含非数字字符或为空），`TryParse` 方法将返回 `false`，`x` 变量将保持为其默认值 0。可以通过在 `if` 语句中添加错误处理逻辑来处理解析失败的情况。

```csharp
if (double.TryParse(tb1.Text, out x))
{
    // 解析成功的逻辑
}
else
{
    // 解析失败的逻辑
}
```

2. 如果文本框 tb2 中的字符串无法转换为 `double` 类型的数值，将引发 `FormatException` 异常。可以使用 `double.TryParse` 方法来避免异常，或者在转换之前使用适当的验证和错误处理逻辑。

```csharp
double y;
if (double.TryParse(tb2.Text, out y))
{
    // 转换成功的逻辑
}
else
{
    // 转换失败的逻辑
}
```

3. 如果在计算 `x + y` 时，由于 `x` 或 `y` 的值过大或过小，导致结果超出 `double` 类型的取值范围，将发生溢出错误。在执行计算之前，可以添加适当的验证和范围检查，确保输入的数值在合理范围内。

```csharp
if (double.TryParse(tb1.Text, out x) && double.TryParse(tb2.Text, out y))
{
    if (IsValidRange(x) && IsValidRange(y))
    {
        double result = x + y;
        tb3.Text = result.ToString();
    }
    else
    {
        // 超过合理范围的错误处理逻辑
    }
}
else
{
    // 解析失败的错误处理逻辑
}
```

在解决可能出现的错误情况时，请根据具体需求和使用场景选择适当的解决方法。

## 自定义类型转换操作符

示例：让石头类支持显式转换为猴子。

以下是对代码的注释：

```csharp
class Program
{
    static void Main(string[] args)
    {
        // 创建一个 Stone 对象，并将其年龄设置为 5000
        var stone = new Stone();
        stone.Age = 5000;

        // 将 Stone 对象强制转换为 Monkey 对象，并将结果赋值给 wukongSun 变量
        var wukongSun = (Monkey)stone;

        // 输出 wukongSun 的年龄
        Console.WriteLine(wukongSun.Age);
    }
}

class Stone
{
    // 表示石头的年龄的属性
    public int Age;

    // 自定义的类型转换方法，将 Stone 对象转换为 Monkey 对象
    public static explicit operator Monkey(Stone stone)
    {
        // 创建一个 Monkey 对象，并将其年龄设置为石头年龄除以 500（每 500 年代表一岁）
        var m = new Monkey()
        {
            Age = stone.Age / 500
        };
        return m;
    }
}

class Monkey
{
    // 表示猴子的年龄的属性
    public int Age;
}
```

代码的功能是将一个石头对象（Stone）的年龄以每500年为1岁的比例转换为猴子对象（Monkey）的年龄，并输出转换后的猴子年龄。

可能出现的错误情况如下：

1. 如果在进行强制类型转换时，被转换的对象（Stone）不是 Monkey 类型或其派生类型的实例，将引发 `InvalidCastException` 异常。在进行类型转换前，可以使用 `is` 关键字或 `as` 关键字进行类型检查，或者使用 `Try-Catch` 语句来处理类型转换失败的情况。

解决方法可以是使用 `is` 关键字或 `as` 关键字进行类型检查，并根据检查结果进行处理，例如：

```csharp
if (stone is Monkey)
{
    var wukongSun = (Monkey)stone;
    Console.WriteLine(wukongSun.Age);
}
else
{
    // 类型转换失败的处理逻辑
}
```

或者使用 `Try-Catch` 语句来捕获类型转换异常并处理：

```csharp
try
{
    var wukongSun = (Monkey)stone;
    Console.WriteLine(wukongSun.Age);
}
catch (InvalidCastException ex)
{
    // 类型转换失败的处理逻辑
}
```

在实际应用中，请根据具体需求和使用场景选择适合的解决方法。