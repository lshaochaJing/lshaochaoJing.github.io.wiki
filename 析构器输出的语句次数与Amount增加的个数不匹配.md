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
            1. 是一种数据结构(data structure)
            2. 是一种数据类型
            3. 代表现实世界中的"种类"
             */

            Student stu = new Student(); // 创建一个Student类的实例对象
            stu.Id = 1001; // 设置stu对象的Id属性值为1001
            stu.Name = "Jiojio"; // 设置stu对象的Name属性值为"Jiojio"
            stu.PrintIm(); // 调用stu对象的PrintIm()方法
            Console.WriteLine("========================");

            Student stu01 = new Student(45233,"Jingjing"); // 使用带有参数的构造函数创建stu01对象
            stu01.PrintIm(); // 调用stu01对象的PrintIm()方法
            Console.WriteLine("========================");

            //new Student();
            //Student stu001;
            //Student stu007 = new Student();//调用默认构造函数()

            //如何不使用new任创建Student类类型

            //Type tOne = typeof(Object);
            //Object o = Activator.CreateInstance(t);
            //Console.WriteLine(o.GetType().Id);

            Type t = typeof(Student); // 获取Student类的Type对象
            dynamic dy = Activator.CreateInstance(t,1001,"Jiojio"); // 使用反射的方式创建Student类的实例对象
            Console.WriteLine(dy.Name); // 输出dy对象的Name属性值

            Console.WriteLine();
            Object o = Activator.CreateInstance(t,1002,"Jingjing"); // 使用反射的方式创建Student类的实例对象
            Console.WriteLine(o.GetType().Name); // 输出o对象的类型名
            Student stu009 = o as Student; // 将o对象转换为Student类型的对象
            Console.WriteLine(stu009.Id + stu009.Name); // 输出stu009的Id和Name属性值
            Console.WriteLine("============================");

            Console.WriteLine("Student.Amount = {0}",Student.Amount); // 输出Student类的Amount属性值

            Console.WriteLine();
        }
    }

    class Student {
        public static int Amount { get; set; }  // 静态属性Amount，记录了Student类的实例对象数量
       
        static Student()
        {
            Amount = 100; // 静态构造函数，在Student类第一次使用之前执行，初始化Amount属性为100
        }

        public string Name { get; set; } // 学生的姓名
        public int Id { get; set; } // 学生的ID

        public Student()
        {
            // 默认构造函数，为空
        }
        public Student(int id, string name)
        {
            this.Id = id; // 使用参数初始化学生的Id
            this.Name = name; // 使用参数初始化学生的Name
            Amount++; // Amount属性加1，表示创建了一个新的Student对象
        }
        ~Student() {
            Console.WriteLine("404"); // 析构函数，在对象被销毁之前执行，输出"404"
            Amount--; // Amount属性减1，表示销毁了一个Student对象
        }

        public void PrintIm() {
            Console.WriteLine("I'm #{0} student, my name is {1}.",Id,Name); // 输出学生的信息
        }
    }
}
```

如果将注释掉的代码打开，输出结果会有所不同：
- `new Student();`：调用了默认构造函数，并创建了一个新的Student对象实例。
- `Student stu001;`：声明了一个Student类型的变量stu001，但没有对其进行初始化，此时stu001的值为null。
- `Student stu007 = new Student();`：调用了默认构造函数，并创建了一个新的Student对象实例。
- `Type tOne = typeof(Object);`：获取了Object类型的Type对象。
- `Object o = Activator.CreateInstance(t);`：使用反射创建了一个Object类型的实例对象。
- `Console.WriteLine(o.GetType().Id);`：输出了实例对象的类型的Id属性值。

析构器输出的语句次数与Amount增加的个数不匹配的原因是，析构函数的触发是由垃圾回收器(GC)控制的，它并不能保证在实例对象被销毁时立即执行析构函数。因此，在程序运行结束时，垃圾回收器可能还没有对所有销毁的对象执行析构函数，这就导致析构器输出的次数与Amount增加的个数不严格匹配。另外，如果在代码中主动调用了`GC.Collect()`来强制执行垃圾回收，可能会看到更准确的结果。但是，正常情况下不建议手动调用垃圾回收，垃圾回收会在合适的时机自动执行。