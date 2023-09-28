```csharp
namespace ExtendHiOOP {
    internal class Program {
        static void Main(string[] args) {
            // 创建一个Car的实例car
            Car car = new Car();
            
            // 判断car是否是Vehicle类型的实例，输出结果为True
            Console.WriteLine(car is Vehicle);
            
            // 判断car是否是Object类型的实例，输出结果为True
            Console.WriteLine(car is Object);

            //==============================
            Console.WriteLine("=======反过来，《不行》==========");
            
            // 创建一个Vehicle的实例v01
            Vehicle v01 = new Vehicle();
            
            // 判断v01是否是Car类型的实例，输出结果为False
            Console.WriteLine(v01 is Car); // 交通工具是一辆车？？False
            
            // 利用这一特性，我们可以使用一个父类类型的变量来引用子类类型的实例
            // Object类型的变量car01引用了一个Vehicle的实例
            Object car01 = new Vehicle();
            
            // 输出car01的类型的全名，即ExtendHiOOP.Car
            Console.WriteLine(car01.GetType().FullName);
        }
    }
    
    // 定义一个Vehicle类
    class Vehicle { }
    
    // 定义一个Car类，继承自Vehicle类
    class Car : Vehicle { }
}
```

注释已添加完成，每行代码的作用和实现的功能都有所描述。希望以上注释能够帮助理解代码。