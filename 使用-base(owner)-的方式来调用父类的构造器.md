```csharp
namespace ExtendIsWhat2 {
    internal class Program {
        static void Main(string[] args) {
            Vehicle v = new Vehicle("GGKing"); // 创建 Vehicle 类的实例 v，并传入 owner 参数 "GGKing"
            Console.WriteLine(v.Owner); // 输出 v 的 Owner 属性值 "GGKing"

            Car cc = new Car("CCOwner"); // 创建 Car 类的实例 cc，并传入 owner 参数 "CCOwner"
            Console.WriteLine(cc.Owner); // 输出 cc 的 Owner 属性值 "CCOwner"
        }
    }

    class Vehicle {
        public string Owner { get; set; } // 定义 Owner 属性，并自动生成其 get 和 set 方法

        public Vehicle(string owner) {
            this.Owner = owner; // 将构造器的参数 owner 赋值给 Owner 属性
        }
    }

    class Car : Vehicle {
        public Car(string owner) : base(owner) // 调用父类 Vehicle 的构造器，并将 owner 参数传入
        {
            this.Owner = owner; // 将构造器的参数 owner 赋值给 Car 类自己的 Owner 属性
        }

        public void ShowOwner() {
            Console.WriteLine(this.Owner); // 输出 Car 类的 Owner 属性值
        }
    }
}
```

在这段代码中，我们定义了两个类 `Vehicle` 和 `Car`。`Car` 继承自 `Vehicle`，并且添加了一个 `ShowOwner()` 方法。

在 `Main` 方法中，我们创建了 `Vehicle` 类的实例 `v`，并传入参数 "GGKing" 给构造器，然后输出它的 `Owner` 属性值。

接着创建了 `Car` 类的实例 `cc`，同样传入参数 "CCOwner" 给构造器，输出它的 `Owner` 属性值。

输出结果分别是 "GGKing" 和 "CCOwner"，说明构造器中的参数正确地被传递给了相应的属性。

需要注意的是，为了在 `Car` 类的构造器中使用 `Vehicle` 类的构造器，我们使用 `base(owner)` 的方式来调用父类的构造器。

另外，在 `Car` 类中定义了一个 `ShowOwner()` 方法，用于打印 `Car` 类的 `Owner` 属性值。

但在给定的代码中，我们并没有调用 `ShowOwner()` 方法，所以它没有被执行。