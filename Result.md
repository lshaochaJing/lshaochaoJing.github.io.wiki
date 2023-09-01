     
***
   
        //default操作符
        //值类型内存块都刷成0，值都是0
        int c = default(int);
        Console.WriteLine(c);//0

        //引用类型内存块刷成0，没有引用，default是null。
        Form myForm = new Form();
        Console.WriteLine(myForm == null);//false

        //枚举类型映射到整型上，默认枚举值是对应值为0的那个，可能是你手动指定的，也可能是系统默认赋值的
        //这就牵扯到我们使用枚举时，要注意枚举中是否有对应0的；
        //创建枚举类型时，最好有一个对应0的，以免他人查找我们枚举的default值时报错
        Level level = default(Level);
        Console.WriteLine(level);//null
        Console.ReadLine();

    }
}

//枚举enum
enum Level
{
    Low = 1,
    Mid = 2,
    High = 0
}

***

代码的输出结果是：

***

```
0
True
High
```

***

代码中使用了`default`关键字来初始化各种类型的变量，并通过`Console.WriteLine`输出其默认值。

对于值类型`int`，它的默认值是0，因此输出`0`。

对于引用类型`Form`，它的默认值是`null`，因为引用类型内存块刷成`0`，没有引用，默认是`null`。所以输出`True`。

对于枚举类型`Level`，因为枚举类型映射到整型上，默认枚举值是对应值为0的那个，因此输出`High`。需要注意的是，在枚举类型中，我们最好有一个对应0的值，避免出现异常情况。


***
namespace CreateOperator
{
    class Program
    {
        static void Main(string[] args)
        {
            Person person1 = new Person();
            Person person2 = new Person();
            person1.Name = "Deer";
            person2.Name = "Deer's wife";
            //var nation = Person.GetMarry(person1, person2);
            var nation = person1 + person2;
            foreach (var p in nation)
            {
                Console.WriteLine(p.Name);
            }
        }
    }

    class Person
    {
        public string Name;

        //public static List<Person> GetMarry(Person p1, Person p2)
        public static List<Person> operator + (Person p1, Person p2)
        {
            List<Person> people = new List<Person>();
            people.Add(p1);
            people.Add(p2);
            for (int i = 0; i < 11; i++)
            {
                var child = new Person();
                child.Name = p1.Name + " & " + p2.Name + "s child";
                people.Add(child);
            }

            return people;
        }
    }
}
***
代码的输出结果应该是：

***

```
Deer
Deer's wife
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
Deer & Deer's wife's child
```

***

代码中定义了一个Person类，该类重载了"+"运算符，用于模拟两个人结婚并生小孩。在Main方法中创建了两个Person对象，分别为person1和person2，并将它们的Name属性设置为"Deer"和"Deer's wife"。接着通过重载的"+"运算符将这两个Person对象相加，得到一个包含父母和子女的Person List对象。最后通过循环将这些Person对象的Name属性依次输出，输出结果为以上所示。

***
namespace CreateOperator
{
    class Program
    {
        static void Main(string[] args)
        {
            Person person1 = new Person();
            Person person2 = new Person();
            person1.Name = "Deer";
            person2.Name = "Deer's wife";
            var nation = Person.GetMarry(person1, person2);
            //var nation = person1 + person2;
            foreach (var p in nation)
            {
                Console.WriteLine(p.Name);
            }
        }
    }

    class Person
    {
        public string Name;

        //public static List<Person> GetMarry(Person p1, Person p2)
        public static List<Person> operator + (Person p1, Person p2)
        {
            List<Person> people = new List<Person>();
            people.Add(p1);
            people.Add(p2);
            for (int i = 0; i < 11; i++)
            {
                var child = new Person();
                child.Name = p1.Name + " & " + p2.Name + "s child";
                people.Add(child);
            }

            return people;
        }
    }
}
***
修改后的代码会输出以下结果：

```
Deer
Deer's wife
```

这是因为在Main方法中，通过调用`Person.GetMarry(person1, person2)`方法来获得结婚的人以及他们的子女列表。在重载的"+"运算符被注释掉的情况下，该方法并没有被调用。因此，只有两个人的Name属性被输出，而没有子女被创建和输出。

所以输出结果只有"Deer"和"Deer's wife"两个名字。
***


***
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
***
这段代码的输出结果是：

```
4294967295
11111111111111111111111111111111
There's overflow!
```

代码中首先声明了一个无符号整数类型的变量`x`，并将其赋值为`uint`类型的最大值，即`4294967295`。
然后使用`Convert.ToString(x, 2)`方法将变量`x`转换为二进制字符串，并赋值给变量`binStr`，所以`binStr`的值为`11111111111111111111111111111111`。
接下来使用`checked`关键字在`try`块中将变量`x`加1赋值给变量`y`，由于加1后的结果超出了`uint`类型的最大值，就会抛出`OverflowException`异常。
因此，程序会进入`catch`块，输出"There's overflow!"。


***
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
***
代码的输出结果为：

I'm a student.
I'm CS student.
该程序定义了一个Student类，其中包含一个Report()方法，该方法输出"I'm a student."，还定义了一个CsStudent类，该类继承自Student类，并重写了Student类的Report()方法，输出"I'm CS student."。
在Main()方法中先创建一个Student类型的对象stu，再调用它的Report()方法，输出"I'm a student."。
然后创建一个CsStudent类型的对象csStu，因为CsStudent类重写了Student类的Report()方法，因此调用csStu的Report()方法会输出"I'm CS student."。
如果在子类CsStudent的Report()方法的声明中没有使用new关键字，而只使用了重写方法的语法，那么调用csStu的Report()方法时就会输出"I'm a student."。

