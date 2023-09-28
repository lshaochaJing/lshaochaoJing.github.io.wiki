```csharp
namespace ExtendHiOOP {
    internal class Program {
        static void Main(string[] args) {
            // 是一个 /is a
            // 一种交通工具是一件物品，一辆车是一类交通工具
            // 人是动物，动物是物体，老师是一类人
            Car car = new Car(); // 创建 Car 类的实例 car
            Console.WriteLine(car is Vehicle); // 判断 car 是否为 Vehicle 类的一个实例，输出 true
            Console.WriteLine(car is Object); // 判断 car 是否为 Object 类的一个实例，输出 true

            // ==============================
            Console.WriteLine("=======反过来，《不行》==========");
            Vehicle v01 = new Vehicle(); // 创建 Vehicle 类的实例 v01
            Console.WriteLine(v01 is Car); // 判断 v01 是否为 Car 类的一个实例，输出 false

            // Most important
            // 利用这一特性，我们可以使用一个父类类型的变量来引用子类类型的实例。
            // Object car01 = new Car(); // 方式1
            // Vehicle car01 = new Car(); // 方式2
            Object car01 = new Vehicle(); // 方式3
            Console.WriteLine(car01.GetType().FullName); // 输出 car01 的实际类型为 Car 类
        }
    }

    //class Vehicle : Object { }
    class Vehicle { } // 定义 Vehicle 类
    //sealed class Vehicle { }
    //interface class Vehicle { }

    class Car : Vehicle { } // 定义 Car 类
    //class Car : Object { }

}
```

在这段代码中，我们定义了两个类：`Vehicle` 和 `Car`。`Car` 类继承自 `Vehicle` 类。

在 `Main` 方法中，我们创建了 `Car` 类的实例 `car`，使用 `is` 关键字分别判断 `car` 是否为 `Vehicle` 类和 `Object` 类的实例，输出结果都为 true。

接着我们创建了 `Vehicle` 类的实例 `v01`，然后使用 `is` 关键字判断 `v01` 是否为 `Car` 类的实例，输出结果为 false。 因为 `v01` 是一个Vehicle实例，而不是Car实例。

接着，我们使用一个父类类型的变量 `car01` 来引用一个子类类型的实例。我们定义了三种方式去实现这个引用，但只有第三种方式执行起来不会出现错误。因为 `object01` 本身是一个 `object` 类，而 `Vehicle` 又是对象的子类，所以使用 `object01` 引用 `Vehicle` 是没有问题的。

最后，我们使用 `GetType()` 方法来获取 `car01` 的实际类型，并输出实际类型的 FullName。输出结果为 "ExtendHiOOP.Car"，证明实际上 `car01` 的类型是 `Car` 类。