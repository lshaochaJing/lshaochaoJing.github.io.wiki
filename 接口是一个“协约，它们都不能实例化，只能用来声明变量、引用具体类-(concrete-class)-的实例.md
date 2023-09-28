"接口是一个“协约”，早已为工业生产所熟知(有分工必有协作，有协作必有协约)；它们都不能实例化，只能用来声明变量、引用具体类(concrete class)的实例" 这两句话强调了接口的抽象属性和使用方式。

1. 接口是一个"协约"：接口定义了一组操作或行为，实现这个接口的类必须要提供这些功能的具体实现。这种方式就像制定一个协定，要求实现类遵循这个接口定义的规范来提供功能。

2. 接口不能实例化：接口本身只是定义了一组功能或操作，没有实际的实现。因此，接口不能被实例化，只能被用来声明变量或应用具体类的实例。接口只是作为一个协议来约束具体类的实现，使得这些类具有一定的相似性和可替代性。

下面的示例将更好地说明这些观点：

```csharp
// 定义一个接口
interface IShape {
    void Draw();
}

// 实现接口的类
class Circle : IShape {
    public void Draw() {
        Console.WriteLine("Drawing a Circle.");
    }
}

// 实现接口的类
class Rectangle : IShape {
    public void Draw() {
        Console.WriteLine("Drawing a Rectangle.");
    }
}

class Program {
    static void Main(string[] args) {
        // 使用接口声明变量
        IShape shape1 = new Circle();
        IShape shape2 = new Rectangle();

        // 使用接口调用方法
        shape1.Draw();  // Drawing a Circle.
        shape2.Draw();  // Drawing a Rectangle.
    }
}
```

在这个示例中，我们定义了一个 `IShape` 接口，它只有一个方法 `Draw()`。而后，我们分别创建了 `Circle` 和 `Rectangle` 类，它们都实现了 `IShape` 接口的 `Draw()` 方法。

然而，需要注意的是，我们直接使用 `new Circle()` 或 `new Rectangle()` 创建对象并调用方法也是可以的。但如果我们需要对这些对象进行多态操作，例如将不同类的实例放在同一个集合中，我们就需要使用接口声明变量，并用具体的类来初始化这些变量。

在这个示例中，我们使用 `IShape` 声明了两个对象：`shape1` 和 `shape2`。由于 `Circle` 和 `Rectangle` 类都实现了 `IShape` 接口，因此可以将它们的实例赋给 `shape1` 和 `shape2`，实现多态操作。然后，我们使用接口调用 `Draw()` 方法，输出了具体的图形。

接口的抽象属性和使用约束，让不同的具体类能够实现相同的接口，使得它们具有了替代性。这种特性是在工业生产中被广泛使用的，例如定义某一个标准尺寸，不同的供货商可以提供符合该尺寸标准的材料和组件，以便在生产过程中灵活地进行替换。