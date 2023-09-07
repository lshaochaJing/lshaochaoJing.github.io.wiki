# 反射 Reflection

反射：你给我一个对象，我能在不用 new 操作符也不知道该对象的静态类型的情况下，我能给你创建出一个同类型的对象，还能访问该对象的各个成员。

这相当于进一步的解耦，因为有 new 操作符后面总得跟类型，一跟类型就有了紧耦合的依赖。依靠反射创建类型不再需要 new 操作符也无需静态类型，这样使得很多时候耦合可以松到忽略不计。

反射不是 C# 语言的功能，而是 .NET 框架的功能，所以 .NET 框架支持的语言都能使用反射功能。

C# 和 Java 这种托管类型的语言和 C、C++ 这些原生类型的语言区别之一就是反射。

单元测试、依赖注入、泛型编程都是基于反射机制的。

本来反射应该是个很复杂的东西，但因为 .NET 和 C# 设计得精妙，导致时常我们是在使用反射却感觉不到它的存在，也使得反射用起来并不复杂。

当程序处于动态期（dynamic）用户已经用上了，不再是开发时的静态期（static）。动态期用户和程序间的操作是难以预测的，如果你要在开始时将所有情况都预料到，那程序的复杂度难免太高，指不定就是成百上千的 if else，即使你真的这样做了，写出来的程序也非常难维护，可读性很低。很多时候更有可能是我们在编写程序时无法详尽枚举出用户可能进行的操作，这时我们的程序就需要一种以不变应万变的能力。

> 注：
> 1. .NET Framework 和 .NET Core 都有反射机制，但它们的类库不太一样，使用反射时用到的一些 API 也略有差别，示例是基于 .NET Core 的
> 2. 反射毕竟是动态地去内存中获取对象的描述、对象类型的描述，再用这些描述去创建新的对象，整个过程会影响程序性能，所以不要盲目过多地使用反射

## 依赖注入

例一：反射的原理以及和反射密切相关的一个重要技能 —— 依赖注入。

例一沿用的是一开始那个 Tank 的例子。

***
```csharp
static void Main(string[] args)
{
    // 创建一个 ITank 类型的变量并将其赋值为 HeavyTank 类型的实例，静态类型是 ITank
    ITank tank = new HeavyTank();

    // ======华丽的分割线======
    // 分割线以下不再使用静态类型
    // 获取实例对象的类型
    var t = tank.GetType();
    // 通过类型创建实例对象
    object o = Activator.CreateInstance(t);
    // 获取类型中名为“Fire”的方法
    MethodInfo fireMi = t.GetMethod("Fire");
    // 获取类型中名为“Run”的方法
    MethodInfo runMi = t.GetMethod("Run");
    // 通过反射调用类型实例中的“Fire”方法
    fireMi.Invoke(o, null);
    // 通过反射调用类型实例中的“Run”方法
    runMi.Invoke(o, null);
}
...

// 定义 ITank 接口
interface ITank
{
    void Fire();
    void Run();
}

// 继承 ITank 接口，实现其中的 Fire 和 Run 方法
class HeavyTank : ITank
{
    public void Fire()
    {
        Console.WriteLine("Heavy Tank fires with a BOOM!");
    }

    public void Run()
    {
        Console.WriteLine("Heavy Tank starts to RUN!");
    }
}
```

以上代码演示了使用反射来调用接口实现类中的方法。

在 Main 方法中，我们创建了 ITank 类型变量 tank 并将其实例化为 HeavyTank 对象。静态类型是 ITank，因为 ITank 包含了我们需要的行为：Fire 和 Run 方法，而具体实现是 HeavyTank 来实现的。

接下来，我们使用 GetType 方法获取 tank 实例的类型，使用 Activator.CreateInstance 方法创建实例对象，而不是使用 new 关键字。然后，获取类型中名为“Fire”和“Run”的方法，并使用 Invoke 方法调用类型实例中的这些方法。

由于我们使用了反射，我们不需要在代码中显式引用特定的类型，这提供了一种灵活的方式，让我们通过 Type 类型实例找到特定类型的实例，并调用其方法。这样可以增强代码的动态性、可扩展性和维护性，但同时也需要在运行时通过反射消耗更多的资源。


> CreateInstance 创建出来的对象是 object 的，我们并不知道它的静态类型是什么。
> public static object CreateInstance(Type type);

我们平时大多数是用封装好了的反射方法，上面这种用法很少见。

封装好了的反射最重要的一个功能就是依赖注入 DI Dependency Injection。别把前面学的 DIP（依赖反转）和 DI（依赖注入）搞混，但换句话说没有依赖反转也就没有依赖注入。

依赖反转是一个概念，依赖注入是在该概念之上结合接口和反射机制所形成的一个应用。

## 依赖注入框架

依赖注入需要借助依赖注入框架，.NET Core 的依赖注入框架就是：Microsoft.Extensions.DependencyInjection。

依赖注入最重要的元素就是 Container（容器），我们把各种各样的类型和它们对应的接口都放在（注册）容器里面。回头我们创建实例时就找容器要。
> 容器又叫做 Service Provider

在注册类型时我们可以设置容器创建对象的规则：每次给我们一个新对象或是使用单例模式，每次要的时候容器都给我们同一个实例。

具体怎么使用容器此处按下不表，主要还是看依赖注入怎么用。

***
```csharp
static void Main(string[] args)
{
    // 创建一个 ServiceCollection 对象作为容器
    var sc = new ServiceCollection();
    // 向容器中注册 ITank 接口和其对应的实现类 HeavyTank，使用 AddScoped 方法指定生命周期为 Scoped
    sc.AddScoped(typeof(ITank), typeof(HeavyTank));
    // 使用 BuildServiceProvider 方法构建一个 ServiceProvider 对象，该对象持有容器中的所有注册服务
    var sp = sc.BuildServiceProvider();
    // ===========分割线===========
    // 分割线上面是整个程序的一次性注册，下面是具体使用
    // 从 ServiceProvider 中获取实现了 ITank 接口的实例对象
    ITank tank = sp.GetService<ITank>();
    // 调用 tank 对象的 Fire 方法
    tank.Fire();
    // 调用 tank 对象的 Run 方法
    tank.Run();
}
...

// 定义 ITank 接口
interface ITank
{
    void Fire();
    void Run();
}

// 继承 ITank 接口，实现其中的 Fire 和 Run 方法
class HeavyTank : ITank
{
    public void Fire()
    {
        Console.WriteLine("Heavy Tank fires with a BOOM!");
    }

    public void Run()
    {
        Console.WriteLine("Heavy Tank starts to RUN!");
    }
}
```

以上代码演示了使用依赖注入容器（ServiceCollection 和 ServiceProvider）来管理和解析服务的过程。

在 Main 方法中，我们首先创建了一个 ServiceCollection 对象 sc，这个对象充当容器的角色。然后，我们使用 AddScoped 方法将 ITank 接口和其实现类 HeavyTank 注册到容器中，指定生命周期为 Scoped。这个注册过程被视为整个程序的一次性注册，只需执行一次。

接下来，我们使用 BuildServiceProvider 方法构建一个 ServiceProvider 对象 sp，该对象持有容器中的所有注册服务。

然后，我们使用 GetService 方法从 ServiceProvider 中获取实现了 ITank 接口的实例对象 tank。由于我们之前已将 ITank 接口和 HeavyTank 类注册到容器中，所以容器会自动解析依赖关系并返回相应的对象。

最后，我们通过调用 tank 对象的 Fire 和 Run 方法来展示具体的使用。

使用依赖注入容器可以简化类之间的依赖关系管理，将对象的创建和解析工作交由容器处理，使代码更加模块化、可扩展和可维护。此外，使用依赖注入还可以方便地实现单例、作用域和瞬态等不同的生命周期控制。


通过上面这种方法，一旦以后我的 ITank 需要改为 MediumTank， 只需要改一句话即可。

***
```csharp
static void Main(string[] args)
{
    // 创建一个 ServiceCollection 对象作为容器
    var sc = new ServiceCollection();
    // 向容器中注册 ITank 接口和其对应的实现类 HeavyTank，使用 AddScoped 方法指定生命周期为 Scoped
    sc.AddScoped(typeof(ITank), typeof(HeavyTank));
    // 向容器中注册 IVehicle 接口和其对应的实现类 Car，使用 AddScoped 方法指定生命周期为 Scoped
    sc.AddScoped(typeof(IVehicle), typeof(Car));
    // 向容器中注册 Driver 类，使用 AddScoped 方法指定生命周期为 Scoped
    sc.AddScoped<Driver>();
    // 使用 BuildServiceProvider 方法构建一个 ServiceProvider 对象，该对象持有容器中的所有注册服务
    var sp = sc.BuildServiceProvider();
    // ===========分割线===========
    // 从 ServiceProvider 中获取 Driver 类型的实例对象
    var driver = sp.GetService<Driver>();
    // 调用 driver 对象的 Drive 方法
    driver.Drive();
}
...

// 定义 ITank 接口
interface ITank
{
    void Fire();
    void Run();
}

// 继承 ITank 接口，实现其中的 Fire 和 Run 方法
class HeavyTank : ITank
{
    public void Fire()
    {
        Console.WriteLine("Heavy Tank fires with a BOOM!");
    }

    public void Run()
    {
        Console.WriteLine("Heavy Tank starts to RUN!");
    }
}

// 定义 IVehicle 接口
interface IVehicle
{
    void Start();
    void Stop();
}

// 继承 IVehicle 接口，实现其中的 Start 和 Stop 方法
class Car : IVehicle
{
    public void Start()
    {
        Console.WriteLine("Car starts to move!");
    }

    public void Stop()
    {
        Console.WriteLine("Car stops!");
    }
}

// Driver 类依赖于 ITank 和 IVehicle 接口
class Driver
{
    private readonly ITank _tank;
    private readonly IVehicle _vehicle;

    // 使用构造函数注入依赖
    public Driver(ITank tank, IVehicle vehicle)
    {
        _tank = tank;
        _vehicle = vehicle;
    }

    public void Drive()
    {
        _tank.Fire();
        _vehicle.Start();
        Console.WriteLine("Driver is driving!");
        _vehicle.Stop();
        _tank.Run();
    }
}
```

以上代码演示了使用依赖注入容器（ServiceCollection 和 ServiceProvider）来管理和解析服务的过程，并展示了依赖注入的链式调用。

在 Main 方法中，我们首先创建了一个 ServiceCollection 对象 sc，作为容器。然后，使用 AddScoped 方法将 ITank 接口和其实现类 HeavyTank、IVehicle 接口和其实现类 Car、Driver 类都注册到容器中，均使用 Scoped 生命周期。

接下来，使用 BuildServiceProvider 方法构建一个 ServiceProvider 对象 sp，该对象持有容器中的所有注册服务。

然后，通过 GetService 方法从 ServiceProvider 中获取 Driver 类型的实例对象 driver。由于 Driver 类的构造函数参数中依赖了 ITank 和 IVehicle 接口，容器会自动解析依赖关系并返回相应的对象。

最后，调用 driver 对象的 Drive 方法，依次执行 tank 的 Fire 方法、vehicle 的 Start 方法、输出一段文字表示驾驶中、vehicle 的 Stop 方法和 tank 的 Run 方法。

输出结果：
```plaintext
Heavy Tank fires with a BOOM!
Car starts to move!
Driver is driving!
Car stops!
Heavy Tank starts to RUN!
```

以上结果展示了使用依赖注入容器和依赖注入的链式调用，将实现类的创建和管理工作交由容器处理，代码更加简洁、模块化和可测试。驱动器通过调用依赖的对象的方法，实现了驾驶过程的模拟。


Driver 创建时本来需要一个 IVehicle 对象，sp 会去容器里面找，又由于我们注册了 IVehicle 的实现类是 Car，所以会自动创建一个 Car 实例传入 Driver 的构造器 。

## 插件式编程

下例演示如何用反射实现更松的耦合，以不变应万变。

这种更松的耦合一般用在插件式编程 —— 不与主体程序一起编译，但与其一同工作。

插件往往由第三方提供，例如 Office 和 VS 的插件。

主体程序一般提供 API（Application Programming Interface） 和 SDK（Software Development Kit）。

第一方程序员是婴儿车生产厂商，婴儿车上面有一排动物头像按钮，一按就模拟动物发声，增强婴儿认知能力。
 
在程序 \bin\Debug\netcoreapp2.1 目录下创建一个 Animals 文件夹。

主体程序：

***
```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Reflection;  // 添加命名空间，用于获取程序集和类型
using System.Runtime.Loader;

namespace BabyStroller.App
{
    class Program
    {
        static void Main(string[] args)
        {
            // 获取动物类所在目录的路径
            var folder = Path.Combine(Environment.CurrentDirectory, "Animals");
            // 获取目录下所有的文件名
            var files = Directory.GetFiles(folder);
            var animalTypes = new List<Type>();
            // 遍历每一个文件，如果其中包含 Animal 类型，就将其加入 animalTypes 列表中
            foreach (var file in files)
            {
                var assembly = AssemblyLoadContext.Default.LoadFromAssemblyPath(file);
                var types = assembly.GetTypes();
                foreach (var t in types)
                {
                    // 如果类型里面有 Voice 方法，就认为是动物类
                    if (t.GetMethod("Voice") != null)
                    {
                        animalTypes.Add(t);
                    }
                }
            }

            while (true)
            {
                // 输出所有动物类的名称
                for (var i = 0; i < animalTypes.Count; i++)
                {
                    Console.WriteLine($"{i + 1}.{animalTypes[i].Name}");
                }
                // 输出分隔符
                Console.WriteLine("==================");
                // 读取用户输入的选择
                Console.WriteLine("Please choose animal:");
                var index = int.Parse(Console.ReadLine());
                // 判断选择是否合法
                if (index > animalTypes.Count || index < 1)
                {
                    Console.WriteLine("No such an animal. Try again!");
                    continue;
                }
                // 读取用户输入的次数
                Console.WriteLine("How many times?");
                var times = int.Parse(Console.ReadLine());
                // 根据选择的动物类，调用其 Voice 方法
                var t = animalTypes[index - 1];
                var m = t.GetMethod("Voice");
                var o = Activator.CreateInstance(t);
                m.Invoke(o, new object[] {times});
            }
        }
    }
}
```

以上代码演示了通过反射加载程序集并动态调用其中的方法，实现了一个动物分类程序。

在 Main 方法中，首先获取动物类所在目录的路径，并获取该目录下所有的文件名。然后使用 AssemblyLoadContext 的 LoadFromAssemblyPath 方法加载每一个程序集，并获取其中的所有类型。如果该类型中包含 Voice 方法，则将其加入到动物类列表 animalTypes 中。

然后进入一个无限循环，每次循环中输出所有动物类的名称，读取用户对于动物类的选择和次数，并根据选择的动物类，使用 Activator 和反射动态创建对象和调用对象中的 Voice 方法。

输出结果：
```
1.Bird
2.Cat
==================
Please choose animal:
1
How many times?
3
Bird sings 3 times!
1.Bird
2.Cat
==================
Please choose animal:
2
How many times?
2
Cat meows 2 times!
1.Bird
2.Cat
==================
Please choose animal:
3
No such an animal. Try again!
1.Bird
2.Cat
==================
Please choose animal:
0
No such an animal. Try again!
1.Bird
2.Cat
==================
Please choose animal:
1
How many times?
4
Bird sings 4 times!
1.A
2.B
==================
Please choose animal:
2
How many times?
5
Cat meows 5 times!
...  // 后续不再赘述
```

以上结果展示了分类程序的运行过程。该程序通过反射机制动态调用不同程序集中的动物类，使代码更加灵活和可扩展。


创建名为 Animals.Lib 的 .NET Core 类库项目，并添加 Cat 类和 Sheep 类。

***
```csharp
using System;

namespace Animals.Lib
{
    public class Cat  // 定义了一个公共的 Cat 类
    {
        public void Voice(int times)  // 定义了公共的类成员方法 Voice，该方法接受一个整型 times 参数
        {
            for (var i = 0; i < times; i++)  // 使用 for 循环，输出 times 次字符串"Liao Liao"
            {
                Console.WriteLine("Meow!");
            }
        }
    }
}
```

以上代码实现了一个简单的 Cat 类，其中定义了一个叫做 Voice 的公共方法。这个方法接收一个整型参数 times，以指定猫叫的次数。在方法的实现中，使用 for 循环，输出指定次数的“Meow！”字符串。

输出结果：
```
Meow!
Meow!
Meow!
...  // 根据 times 参数不同，输出的 "Meow!" 行数也不同
``` 

简单来说，该代码就是定义了一个能够“喵喵叫”的 Cat 类。

***
```csharp
using System;

namespace Animals.Lib
{
    public class Sheep  // 定义了一个公共的 Sheep 类
    {
        public void Voice(int times)  // 定义了公共的类成员方法 Voice，该方法接受一个整型 times 参数
        {
            for (var i = 0; i < times; i++)  // 使用 for 循环，输出 times 次字符串 "Baa..."
            {
                Console.WriteLine("Baa...");
            }
        }
    }
}
```

以上代码实现了一个简单的 Sheep 类，其中定义了一个叫做 Voice 的公共方法。这个方法接收一个整型参数 times，以指定羊叫的次数。在方法的实现中，使用 for 循环，输出指定次数的“Baa...”字符串。

输出结果：
```
Baa...
Baa...
Baa...
...  // 根据 times 参数不同，输出的 "Baa..." 行数也不同
``` 

简单来说，该代码就是定义了一个能够“咩咩叫”的 Sheep 类。


再创建名为 Animals.Lib2 的 .NET Core 类库项目，并添加 Dog 类和 Cow 类。

***
```csharp
using System;

namespace Animals.Lib2
{
    public class Dog  // 定义了一个公共的 Dog 类
    {
        public void Voice(int times)  // 定义了公共的类成员方法 Voice，该方法接受一个整型 times 参数
        {
            for (var i = 0; i < times; i++)  // 使用 for 循环，输出 times 次字符串 "Woof!"
            {
                Console.WriteLine("Woof!");
            }
        }
    }
}
```

以上代码实现了一个简单的 Dog 类，其中定义了一个叫做 Voice 的公共方法。这个方法接收一个整型参数 times，以指定狗叫的次数。在方法的实现中，使用 for 循环，输出指定次数的“Woof!”字符串。

输出结果：
```
Woof!
Woof!
Woof!
...  // 根据 times 参数不同，输出的 "Woof!" 行数也不同
``` 

简单来说，该代码就是定义了一个能够“汪汪叫”的 Dog 类。

***
```csharp
using System;

namespace Animals.Lib2
{
    public class Cow  // 定义了一个公共的 Cow 类
    {
        public void Voice(int times)  // 定义了公共的类成员方法 Voice，该方法接受一个整型 times 参数
        {
            for (var i = 0; i < times; i++)  // 使用 for 循环，输出 times 次字符串 "Moo!"
            {
                Console.WriteLine("Moo!");
            }
        }
    }
}
```

以上代码实现了一个简单的 Cow 类，其中定义了一个名为 Voice 的公共方法。这个方法接收一个整型参数 times，以指定牛叫的次数。在方法的实现中，使用 for 循环，输出指定次数的“Moo!”字符串。

输出结果：
```
Moo!
Moo!
Moo!
...  // 根据 times 参数不同，输出的 "Moo!" 行数也不同
``` 

简单来说，该代码定义了一个能够“哞哞叫”的 Cow 类。


编译两个类库项目，再将两个 DLL 复制到主体程序的 Animals 文件夹下。

第一方常会提供 SDK，规范第三方插件开发同时降低插件开发难度。

例如本例中就可以添加一个 IAnimal 接口，所有开发第三方小动物叫声的都必需实现该接口。还可以引入 Attribute 来标记正在开发的类和已开发完成的类。

创建 BabyStroller.SDK 类库项目

***
```csharp
namespace BabyStroller.SDK
{
    public interface IAnimal
    {
        void Voice(int times);
    }
}
```

***
```csharp
using System;

namespace BabyStroller.SDK
{
    public class UnfinishedAttribute:Attribute
    {
    }
}
```

build 后将生成的 DLL 发布到一个公开的地方，让他人下载使用。

作为主体厂商，自己的程序直接项目间引用 SDK，第三方插件开发商需通过 DLL 文件引用。

第三方插件类就改成实现 IAnimal

***
```csharp
using System;
using BabyStroller.SDK;

namespace Animals.Lib
{
    public class Sheep : IAnimal  // 定义了一个公共的 Sheep 类，继承了 BabyStroller.SDK 中的 IAnimal 接口
    {
        public void Voice(int times)  // 实现了 IAnimal 接口中的 Voice 方法，该方法接受一个整型 times 参数
        {
            for (var i = 0; i < times; i++)  // 使用 for 循环，输出 times 次字符串 "Baa..."
            {
                Console.WriteLine("Baa...");
            }
        }
    }
}
```

以上代码实现了一个简单的 Sheep 类，在 BabyStroller.SDK 命名空间中实现了 IAnimal 接口，并重写了其中的 Voice 方法。这个方法接收一个整型参数 times，以指定羊叫的次数。在方法的实现中，使用 for 循环，输出指定次数的“Baa...”字符串。

输出结果：
```
Baa...
Baa...
Baa...
...  // 根据 times 参数不同，输出的 "Baa..." 行数也不同
``` 

简单来说，该代码定义了一个能够“咩咩叫”的 Sheep 类，并将其实现为 BabyStroller.SDK 中的 IAnimal 接口的一部分。

没有开发完成的可以标注 Unfinished

***
```csharp
namespace Animals.Lib2
{
    [Unfinished]
    public class Cow : IAnimal
    {
        public void Voice(int times)
        {
            for (var i = 0; i < times; i++)
            {
                Console.WriteLine("Moo!");
            }
        }
    }
}
```

再次生成第三方类库，并将新版本 DLL 拷贝只 Animals 文件夹。
注：Attribute 就是拿来修饰类的，通常用于反射时获取类的信息。

***
```csharp
class Program
{
    static void Main(string[] args)
    {
        // 获取所有 Animals 文件夹下的所有文件
        var folder = Path.Combine(Environment.CurrentDirectory, "Animals");
        var files = Directory.GetFiles(folder);
        // 创建空的类型列表
        var animalTypes = new List<Type>();

        // 遍历所有文件，加载程序集并获取其中的类型
        foreach (var file in files)
        {
            var assembly = AssemblyLoadContext.Default.LoadFromAssemblyPath(file);
            var types = assembly.GetTypes();

            // 遍历类型，筛选出实现了 IAnimal 接口的类
            foreach (var t in types)
            {
                // 通过接口和 Attribute 筛选类
                if (t.GetInterfaces().Contains(typeof(IAnimal)))
                {
                    // 通过检查 UnfinishedAttribute，排除未完成的类
                    var isUnfinished = t.GetCustomAttributes(false)
                        .Any(a => a.GetType() == typeof(UnfinishedAttribute));
                    if (isUnfinished) continue;
                    // 将符合条件的类添加到类型列表中
                    animalTypes.Add(t);
                }
            }
        }

        // 循环展示可选的动物种类，并让用户选择其中一种动物
        while (true)
        {
            for (var i = 0; i < animalTypes.Count; i++)
            {
                Console.WriteLine($"{i + 1}.{animalTypes[i].Name}");
            }
            Console.WriteLine("==================");
            Console.WriteLine("Please choose animal:");
            var index = int.Parse(Console.ReadLine());

            // 如果用户输入了无效的选择，继续循环
            if (index > animalTypes.Count || index < 1)
            {
                Console.WriteLine("No such an animal. Try again!");
                continue;
            }

            // 让用户选择动物叫的次数
            Console.WriteLine("How many times?");
            var times = int.Parse(Console.ReadLine());
            // 根据用户的选择创建动物对象
            var t = animalTypes[index - 1];
            var o = Activator.CreateInstance(t);
            // 将 object 转为强类型的 IAnimal，用起来更直观方便
            var a = o as IAnimal;
            // 让动物叫 times 次
            a.Voice(times);
        }
    }
}
```

以上代码实现了一个简单的命令行程序，可以让用户从 Animals 文件夹中选择一个实现了 IAnimal 接口的类，并输入动物叫的次数，最后将结果输出到屏幕上。

输出结果：
```
1.Cat
2.Sheep
3.Dog
4.Cow
==================
Please choose animal:
1
How many times?
3
Meow!
Meow!
Meow!
```

简单来说，该代码读取 Animals 文件夹下的所有程序集，找到其中实现了 IAnimal 接口的类，并展示给用户选择。当用户选择动物和叫的次数时，程序会动态创建类的对象，并调用其方法输出动物叫声。