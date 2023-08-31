● 操作符（Operator）也译为“运算符”
● 操作符是用来操作数据的，被操作符操作的数据称为操作数（Operand）

### 操作符的本质

● 操作符的本质是函数（即算法）的“简记法”
  ○ 假如没有发明“+”，只有 Add 函数，算式 3+4+5 将可以写成 Add(Add(3,4),5)
  ○ 假如没有发明“*”，只有 Mul 函数，那么算式 3+4*5 只能写成 Add(3,Mul(4,5))  **注意优先级**
● 操作符不能脱离与它关联的数据类型
  ○ 可以说操作符就是与固定数据类型相关联的一套基本算法的简记法
  ○ 示例：为自定义数据类型创建操作符

**下例中操作符 + 就是 GetMarry 方法的简记。**

***
```
namespace CreateOperator
{
    class Program
    {
        static void Main(string[] args)
        {
            // 创建两个 Person 实例
            Person person1 = new Person();
            Person person2 = new Person();

            // 为两个 Person 实例分别设置属性 Name 的值
            person1.Name = "Deer";
            person2.Name = "Deer's wife";

            // 调用 GetMarry(Person p1, Person p2) 方法（本例中用了重载运算符 +）
            //var nation = Person.GetMarry(person1, person2);
            var nation = person1 + person2;

            // 输出结果
            foreach (var p in nation)
            {
                Console.WriteLine(p.Name);
            }
        }
    }

    class Person
    {
        public string Name;

        // 定义了重载运算符 “+” 的静态方法，以表示两个 Person 实例之间的结婚关系
        //public static List<Person> GetMarry(Person p1, Person p2)
        public static List<Person> operator + (Person p1, Person p2)
        {
            List<Person> people = new List<Person>();
            people.Add(p1);
            people.Add(p2);
            for (int i = 0; i < 11; i++)
            {
                // 为每个子类设置属性 Name 的值
                var child = new Person();
                child.Name = p1.Name + " & " + p2.Name + "s child";
                people.Add(child);
            }

            // 返回一个包含夫妻及子女信息的 List<Person> 对象
            return people;
        }
    }
}
```

上面的代码演示了如何通过重载运算符实现两个 Person 实例之间的结婚关系，并为他们之间所生的 11 个子女设置合适的名称。注释已经添加在代码中，请仔细查看。
***
**优先级与运算顺序**

● 操作符的优先级
  ○ 可以使用圆括号提高被括起来表达式的优先级
  ○ 圆括号可以嵌套
  ○ 不像数学里有方括号与花括号，在 C# 语言里面“[]”与“{}”有专门的用途
● 同优先级操作符的运算顺序
  ○ 除了带有赋值功能的操作符，同优先级操作符都由左向右进行运算
  ○ 带有赋值功能的操作符的运算顺序是由右向左
  ○ 与数学运算不同，计算机语言的同优先级运算没有“结合率”
    ■ 3+4+5 只能理解为 Add(Add(3,4),5) 不能理解为 Add(3,Add(4,5))

## 基本操作符

### **.** 成员访问操作符

***
System.IO.File.Create("D:\\HelloWorld.txt");
      1  2    3

var myForm = new Form();
myForm.Text = "Hello, World";
      4
myForm.ShowDialog();
      4
***
* 1. 访问外层名称空间中的子名称空间
* 2. 访问名称空间中的类型
* 3. 访问类型的静态成员
* 4. 访问对象中的实例成员

### f(x) 方法调用操作符

C# 里方法调用都要用到()。
Action 是委托，委托在创建时只需要知道方法的名称，不调用方法，所以只会用到方法名（不加()）。当然最终myAction();也用到了方法调用操作符()。

***
```csharp
namespace OperatorsExample
{
    class Program
    {
        static void Main(string[] args)
        {
            var c = new Calculator();
            double x = c.Add(3.0, 4.6);   // 调用Calculator类的Add方法，将3.0和4.6相加并返回结果，赋值给变量x
            Console.WriteLine(x);   // 将变量x的值输出到控制台

            Action myAction = new Action(c.PrintHello);   // 创建一个Action委托实例，将Calculator类的PrintHello方法作为参数传入
            myAction();   // 执行Action委托实例，调用Calculator类的PrintHello方法以输出"Hello"
        }
    }

    class Calculator
    {
        public double Add(double a, double b)
        {
            return a + b;
        }

        public void PrintHello()
        {
            Console.WriteLine("Hello");   // 输出"Hello"到控制台
        }
    }
}
```

以上是对你提供的代码的注释，主要对代码中的关键部分进行了解释，帮助读者更好地理解代码的功能和执行过程。希望对你有帮助！📝✨
***

### a[x] 元素访问操作符

**访问数组元素：**

***
int[] myIntArray = new int[] { 1, 2, 3, 4, 5 };
Console.WriteLine(myIntArray[0]);
Console.WriteLine(myIntArray[myIntArray.Length - 1]);
***
**索引字典中的元素：**

***
```csharp
class Program
{
    static void Main(string[] args)
    {
        Dictionary<string, Student> stuDic = new Dictionary<string, Student>();  // 创建名为stuDic的空字典，其中每个元素表示一个学生

        for (int i = 0; i < 100; i++)   // 循环100次，创建100个学生的信息并添加到stuDic字典中
        {
            var stu = new Student()   // 创建一个名为stu的新学生对象
            {
                Name = "s_" + i.ToString(),   // 将学生的姓名设置为"s_0"、"s_1"、...、"s_99"
                Score = 100 - i   // 将学生的分数设置为100、99、...、1
            };
            stuDic.Add(stu.Name, stu);   // 将学生对象添加到stuDic字典中，以学生姓名作为键
        }

        Console.WriteLine(stuDic["s_6"].Score);   // 输出stuDic字典中名为s_6的学生的分数（94）  
    }
}

class Student
{
    public string Name;   // 学生姓名
    public int Score;   // 学生成绩
}
```

以上是代码的注释，主要对代码中的关键部分进行了解释，帮助读者更好地理解代码的功能和执行过程。注释中通过注释符`//`对每一行代码进行了解释。
***
### x++ x-- 后置自增、自减操作符

***
int x = 100;
int y = x++;
Console.WriteLine(x);
Console.WriteLine(y);
***
先赋值，再自增。 
![结果](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071038880-7c4b7274-8ccc-4903-b903-14d087cbdeeb.png?x-oss-process=image%2Fresize%2Cw_238%2Climit_0)

### typeof 操作符
检测类型元数据（Metadata）。


***
// Metadata
var t = typeof(int);
Console.WriteLine(t.Namespace);
Console.WriteLine(t.FullName);
Console.WriteLine(t.Name);

int c = t.GetMethods().Length;
Console.WriteLine(c);
foreach (var m in t.GetMethods())
{
    Console.WriteLine(m.Name);
}
***
![控制台显示结果](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071068098-859ffb89-89cc-4ee4-ba4e-f2e8f8d3ba9b.png?x-oss-process=image%2Fresize%2Cw_186%2Climit_0)

### default 操作符

***
```csharp
namespace OperatorsExample
{
    class Program
    {
        static void Main(string[] args)
        {
            // 值类型内存块都刷成 0，值就是 0。
            int x = default(int);   // 声明一个int类型的变量x，并将其默认值设为0
            Console.WriteLine(x);   // 输出变量x的值，结果为0

            // 引用类型内存块刷成 0，没有引用，default 是 null。
            Form myForm = default(Form);   // 声明一个Form类型的变量myForm，并将其默认值设为null
            Console.WriteLine(myForm == null);   // 判断myForm是否为null，并输出结果，结果为True

            // 枚举类型映射到整型上，默认枚举值是对应值为 0 的那个，可能是手动指定的，也可能是系统默认赋值的。
            // 这就牵扯到我们使用枚举时，要注意枚举中是否有对应 0 的；创建枚举类型时，最好有一个对应 0 的，以免他人查找我们枚举的 default 值时报错。
            Level level = default(Level);   // 声明一个Level枚举类型的变量level，并将其默认值设为枚举中值为0的那个，默认为High
            Console.WriteLine(level);   // 输出level的值，结果为High，对应的整数值为0
        }
    }

    enum Level
    {
        Low = 1,
        Mid = 2,
        High = 0
    }
}
```

以上是代码的注释，主要对代码中的关键部分进行了解释，帮助读者更好地理解代码的功能和执行过程。注释中通过注释符`//`对每一行代码进行了解释。
***

### new 操作符
new 操作符基本功能

***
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
***

通过 C# 的语法糖，我们在声明常用类型的变量时不需要 new 操作符。

***
// 通过 C# 的语法糖，我们在声明常用类型的变量时不需要 new 操作符
string name = "Tim";
string name2 = new string(new char[]{ 'T', 'i', 'm' });

int[] myArray1 = { 1, 2, 3, 4 };
int[] myArray2 = new int[4];
***

为匿名类型创建对象。

***
// new 为匿名类型创建对象，并且用隐式类型变量（var）来引用这个实例
var person = new { Name = "Mr.Okay", Age = true,Dob=true };
Console.WriteLine(person.Name);
Console.WriteLine(person.Age);
Console.WriteLine(person.GetType().Name);
***
![结果显示](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071192665-d0866d99-bcdf-48a2-9603-fe295a60392b.png?x-oss-process=image%2Fresize%2Cw_381%2Climit_0)

new 操作符会导致依赖紧耦合，可以通过依赖注入模式来将紧耦合变成相对松的耦合。

***
// new 操作符功能强大，但会造成依赖。new 出 myForm 后，Program class 就依赖到 myForm 上了，
// 一旦 myForm 运行出错，Program 类也会出问题。
// 通过设计模式中的依赖注入模式来将紧耦合变成相对松的耦合
var myForm = new Form() { Text = "Hello" };
***
**new 作为关键字：**

***
```csharp
class Program
{
    static void Main(string[] args)
    {
        var stu = new Student();   // 创建一个Student对象stu
        stu.Report();   // 调用stu对象的Report方法，输出"I'm a student."

        var csStu = new CsStudent();   // 创建一个CsStudent对象csStu
        csStu.Report();   // 调用csStu对象的Report方法，输出"I'm CS student"，此处若没有new修饰符，会调用从Student类继承过来的Report方法
    }
}

class Student
{
    public void Report()
    {
        Console.WriteLine("I'm a student.");   // 输出"I'm a student."
    }
}

class CsStudent : Student   // 继承自Student类
{
    // new 修饰符
    new public void Report()   // 重写父类的Report方法，并用new关键字来隐藏父类的同名方法
    {
        Console.WriteLine("I'm CS student.");   // 输出"I'm CS student."
    }
}
```

以上是代码的注释，主要对代码中的关键部分进行了解释，帮助读者更好地理解代码的功能和执行过程。注释中通过注释符`//`对每一行代码进行了解释。
***

### checked & unchecked 操作符

检查一个值在内存中是否有溢出。
未 check 时，x+1直接就溢出变成 0 了。

***
```csharp
uint x = uint.MaxValue;   // 声明一个无符号整数类型的变量x，并将其赋值为uint类型的最大值
Console.WriteLine(x);   // 输出变量x的值，即uint类型的最大值

var binStr = Convert.ToString(x, 2);   // 使用Convert方法将变量x转换成二进制字符串，赋值给变量binStr
Console.WriteLine(binStr);   // 输出变量binStr的值，即变量x的二进制表示

uint y = x + 1;   // 声明一个无符号整数类型的变量y，并将其赋值为变量x加1的结果
Console.WriteLine(y);   // 输出变量y的值，即变量x加1的结果

```

以上是对代码的注释，主要对代码中的关键部分进行了解释，帮助读者更好地理解代码的功能和执行过程。注释中通过注释符`//`对每一行代码进行了解释。
***
![显示](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071262863-e102e8c2-44a2-4503-aff1-be713d203d13.png?x-oss-process=image%2Fresize%2Cw_276%2Climit_0)

checked：

***
```csharp
uint x = uint.MaxValue;   // 声明一个无符号整数类型的变量x，并将其赋值为uint类型的最大值
Console.WriteLine(x);   // 输出变量x的值，即uint类型的最大值

var binStr = Convert.ToString(x, 2);   // 使用Convert方法将变量x转换成二进制字符串，赋值给变量binStr
Console.WriteLine(binStr);   // 输出变量binStr的值，即变量x的二进制表示

try   // 使用try块进行异常处理
{
    uint y = checked(x + 1);   // 尝试将变量x加1的结果赋值给变量y，若发生溢出，则会抛出OverflowException异常
    Console.WriteLine(y);   // 输出变量y的值，即变量x加1的结果
}
catch (OverflowException ex)   // 捕获OverflowException异常
{
    Console.WriteLine("There's overflow!");   // 输出"There's overflow!"
}
```

以上是对代码的注释，主要对代码中的关键部分进行了解释，帮助读者更好地理解代码的功能和执行过程。注释中通过注释符`//`对每一行代码进行了解释。在try块中，使用checked关键字来检测算术运算是否发生溢出，如果溢出则抛出OverflowException异常，被catch块捕获并处理。
***
![显示什么](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071285060-6b86fc28-eebd-418d-b7cf-9253f37b1c7c.png?x-oss-process=image%2Fresize%2Cw_293%2Climit_0)

unchecked：

***
try
{
    // C# 默认采用的就是 unchecked 模式
    uint y = unchecked(x + 1);
    Console.WriteLine(y);
}
catch (OverflowException ex)
{
    Console.WriteLine("There's overflow!");
}
***
checked 与 unchecked 的另一种用法。

***
uint x = uint.MaxValue;
Console.WriteLine(x);

var binStr = Convert.ToString(x, 2);
Console.WriteLine(binStr);

//unchecked
checked
{
    try
    {
        uint y = x + 1;
        Console.WriteLine(y);
    }
    catch (OverflowException ex)
    {
        Console.WriteLine("There's overflow!");
    }
}
***
### delegate 操作符

现在常见的是把 delegate 当做委托关键字使用。 
delegate 也可以作为操作符使用，但由于 Lambda 表达式的流行，delegate 作为操作符的场景愈发少见（被 Lambda 替代，已经过时）。

***
public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();

        // 方法封装提高了复用性，但如果我这个方法在别的地方不太可能用到，我就可以使用匿名方法
        // 下面就是使用 delegate 来声明匿名方法
        //this.myButton.Click += delegate (object sender, RoutedEventArgs e)
        //{
        //    this.myTextBox.Text = "Hello, World!";
        //}; 

        // 现在推荐使用的是 Lambda 表达式
        this.myButton.Click += (sender, e) =>
        {
            this.myTextBox.Text = "Hello, World!";
        };
    }

    // 非匿名方法
    //private void MyButton_Click(object sender, RoutedEventArgs e)
    //{
    //    throw new NotImplementedException();
    //}
}
***

### sizeof 操作符

sizeof 用于获取对象在内存中所占字节数。 
注意：

>  1. 默认情况下 sizeof 只能获取结构体类型的实例在内存中的字节数
> > *   ○ int、uint、double 可以
> > *   ○ string、object 不行
> 2. 非默认情况下，可以使用 sizeof 获取自定义结构体类型的大小，但需要把它放在不安全的上下文中

需要在“项目属性”里面开启“允许不安全代码”。 
![unsafe](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071413076-c6f4f278-afd4-4794-a569-8466f63ed907.png?x-oss-process=image%2Fresize%2Cw_677%2Climit_0)

***
class Program
{
    static void Main(string[] args)
    {
        var x = sizeof(int);
        Console.WriteLine(x);

        unsafe
        {
            int y = sizeof(Student);
            Console.WriteLine(y);
        }
    }
}

struct Student
{
    int ID;
    long Score;
}
***
![unfatecode](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071438749-07857d85-88ea-457f-a990-f7f159cb1960.png?x-oss-process=image%2Fresize%2Cw_280%2Climit_0)
**注：int 字节数为 4，long 字节数为 8。但 sizeof(Student) 结果是 16。这涉及到了 .NET 对内存的管理，超出了现在所学内容。**

### -> 操作符

**-> 操作符**也必须放在不安全的上下文中才能使用。 
C# 中指针操作、取地址操作、用指针访问成员的操作，只能用来操作结构体类型，不能用来操作引用类型。

***
class Program
{
    static void Main(string[] args)
    {
        unsafe
        {
            Student stu;
            stu.ID = 1;
            // 用 . 直接访问
            stu.Score = 99;

            Student* pStu = &stu;
            // 用 -> 间接访问
            pStu->Score = 100;

            Console.WriteLine(stu.Score);
        }
    }
}

struct Student
{
    public int ID;
    public long Score;
}
***
