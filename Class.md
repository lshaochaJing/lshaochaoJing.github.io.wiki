[Class的作用](https://www.bilibili.com/video/BV13b411b7Ht?t=1474.6&p=23)

```csharp
namespace ClassSampleTest
{
    internal class Program
    {
        static void Main(string[] args)
        {
            /*
             * 类是一种数据结构，它可以包含数据成员
             * (常量和字段)、函数成员(方法属性、事件、
             * 索引器、运算符、实例构造函数、静态构造函数
             * 和析构函数)以及嵌套类型。类类型支持继承，
             * 继承是一种机制，它使派生类可以对基类进行扩展
             * 和专用化。
            1.是一种数据结构(data structure)
            2.是一种数据类型
            3.代表现实世界中的"种类"
             */

            Student stu = new Student(); // 创建一个Student对象stu
            stu.Id = 1001; // 给stu对象的Id属性赋值
            stu.Name = "Jiojio"; // 给stu对象的Name属性赋值
            stu.PrintIm(); // 调用stu对象的PrintIm方法，输出相关信息
            Console.WriteLine("========================");
            Student stu01 = new Student(45233,"Jingjing"); // 创建一个Student对象stu01，并传入初始化参数
            stu01.PrintIm(); // 调用stu01对象的PrintIm方法，输出相关信息

            Console.WriteLine("========================");
            new Student(); // 创建一个未赋值的Student对象，但没有引用该对象
            Student stu001; // 声明一个Student类型的变量stu001，但未赋值
            Student stu007 = new Student(); // 创建一个Student对象stu007，并调用默认构造函数

        }
    }
    class Student {
        public string Name { get; set; } // 定义一个公共属性Name
        public int Id { get; set; } // 定义一个公共属性Id

        public Student() // 默认构造函数
        {
            
        }
        public Student(int id, string name) // 带有参数的构造函数
        {
            this.Id = id; // 将传入的id赋值给对象的属性Id
            this.Name = name; // 将传入的name赋值给对象的属性Name
        }

        public void PrintIm() {
            Console.WriteLine("I'm #{0} student, my name is {1}.",Id,Name); // 输出相关信息，利用占位符
            Console.WriteLine($"I'm #{Id} student, my name is {Name}.."); // 输出相关信息，利用插值字符串
            Console.WriteLine($"I'm #{this.Id} student, my name is {this.Name}..."); // 输出相关信息，利用插值字符串和this关键字
        }
    }
}
```

