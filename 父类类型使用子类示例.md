```csharp
namespace ExtendIsWhat {
    internal class Program {
        static void Main(string[] args) {
            /*
             1、子类全盘接受父类的所有成员
             2、子类进行的是对父类功能上的扩展(extend)，只可能越来越多，只增不减（有可能会导致API的污染）
             */

            RaceCar raceCar = new RaceCar(); // 创建 RaceCar 类的实例
            Console.WriteLine(raceCar.Owner); // 输出 raceCar 的 Owner 属性值

            Vehicle v1 = new Vehicle(); // 创建 Vehicle 类的实例
            Console.WriteLine(v1.Owner); // 输出 v1 的 Owner 属性值

            Car car1 = new Car(); // 创建 Car 类的实例
            Console.WriteLine(car1.Owner); // 输出 car1 的 Owner 属性值

            // base
            car1.ShowOwner(); // 调用 Car 类的 ShowOwner() 方法输出 "Car Owner"
            raceCar.ShowOwner(); // 调用 RaceCar 类的 ShowOwner() 方法输出 "Car Owner"
        }
    }

    class Vehicle {
        public string Owner { get; set; } // 定义 Owner 属性，并自动生成其 get 和 set 方法

        public Vehicle() // 无参构造器，给 Owner 属性赋一个默认值
        {
            this.Owner = "N/A"; // 将 "N/A" 赋值给 Owner 属性
        }
    }

    class Car : Vehicle {
        public Car() {
            this.Owner = "Car Owner"; // 设置 Car 类的 Owner 属性为 "Car Owner"
        }

        public void ShowOwner() {
            Console.WriteLine(base.Owner); // 输出父类 Vehicle 的 Owner 属性值 "Car Owner"
            Console.WriteLine(this.Owner); // 输出 Car 类的 Owner 属性值 "Car Owner"
        }
    }

    class RaceCar : Car {
        public void ShowOwner() {
            Console.WriteLine(base.Owner); // 输出父类 Car 的 Owner 属性值 "Car Owner"
            Console.WriteLine(this.Owner); // 输出 RaceCar 类的 Owner 属性值 "Car Owner"
        }
    }
}
```

在这段代码中，我们定义了三个类：`Vehicle`、`Car`、`RaceCar`。`Car` 类继承自 `Vehicle` 类，`RaceCar` 类继承自 `Car` 类。

在 `Main` 方法中，我们创建了 `RaceCar` 类的实例 `raceCar`，输出了 `raceCar` 的 `Owner` 属性值。

接着创建了 `Vehicle` 类的实例 `v1` 和 `Car` 类的实例 `car1`，分别输出它们的 `Owner` 属性值。

然后调用了 `Car` 类的 `ShowOwner()` 方法和 `RaceCar` 类的 `ShowOwner()` 方法，分别输出了它们的 `Owner` 属性值。

需要注意的是，`Car` 类和 `RaceCar` 类中的 `ShowOwner()` 方法使用了 `base` 关键字来访问父类的成员，即 `base.Owner`。这样可以访问到上一级父类的 `Owner` 属性。