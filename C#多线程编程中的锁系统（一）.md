# C#多线程编程中的锁系统

## 一：lock、Monitor

### 1：基础

Lock是Monitor语法糖简化写法。Lock在IL会生成Monitor。

使用`lock`关键字实现互斥锁，确保多个线程对同一资源的互斥访问。

```csharp
string obj = "helloworld"; // 定义一个字符串变量

lock(obj) // 使用 obj 对象进行互斥锁，保证多个线程对 obj 的访问是互斥的
{
    Console.WriteLine(obj); // 输出字符串
}

// 编译器会自动将 lock 语句转换为 Monitor.Enter / Monitor.Exit 语句
bool isGetLock = false; // 定义一个变量，标识是否获取到锁
Monitor.Enter(obj, ref isGetLock); // 获取锁
try
{
    Console.WriteLine(obj); // 输出字符串
}
finally
{
    if (isGetLock)
    {
        Monitor.Exit(obj); // 释放锁
    }
}
```

以上代码会输出字符串"helloworld"，确保多个线程对共享资源的互斥访问，保证线程安全。同时，这里使用了`lock`关键字，它可以让代码更简洁易读，省去了手动执行获取/释放锁的过程。

isGetLock参数是Framework  4.0后新加的。 为了使程序在所有情况下都能够确定，是否有必要释放锁。例: Monitor.Enter拿不到锁

Monitor.Enter 是可以锁值类型的。锁时会装箱成新对象，所以无法做到线程同步。

## 2：作用域

*      一：Lock是只能在进程内锁，不能跨进程。走的是混合构造，先自旋再转成内核构造。

*      二：关于对type类型的锁。如下：

上述代码创建了两个线程并使用 `lock` 关键字实现了互斥锁。

```csharp
new Thread(new ThreadStart(() => {
    lock (typeof(int)) // 使用 typeof(int) 对象进行互斥锁，确保其他线程无法同时访问该锁
    {
        Thread.Sleep(10000); // 休眠 10 秒钟，模拟线程执行耗时操作
        Console.WriteLine("Thread1释放");
    }
})).Start(); // 开启新的线程

Thread.Sleep(1000); // 主线程休眠 1 秒钟

lock (typeof(int)) // 使用 typeof(int) 对象进行互斥锁
{
    Console.WriteLine("Thread2释放");
}
```
![res001](https://img.jbzj.com/file_images/article/201504/201541092924421.png?201531092930)

以上代码的执行步骤及结果如下：

1. 创建一个新线程并在其上执行代码块：
    a. 锁定 `typeof(int)` 对象，确保其他线程无法进入该代码块；
    b. 线程休眠 10 秒钟；
    c. 输出 "Thread1释放"。
2. 主线程休眠 1 秒钟。
3. 主线程锁定 `typeof(int)` 对象，确保其他线程无法进入该代码块。
4. 输出 "Thread2释放"。

结果输出顺序可能有所不同，因为两个线程的执行是异步的。但是由于 `lock` 关键字对 `typeof(int)` 对象进行了互斥锁，所以确保了在输出 "Thread1释放" 之前不会输出 "Thread2释放"，避免了并发访问的问题。

示例代码实现了对临界资源的互斥访问，保证了线程安全。同时，注意到这里为了锁定一个对象而使用 `typeof(int)`，这在实际代码中可能不常见，主要是为了演示使用不同的对象进行锁定。

上述代码创建了两个应用程序域，并在每个应用程序域中启动一个 `LockTest` 对象的 `Run` 方法。在 `Run` 方法中使用 `lock` 关键字实现了互斥锁。

```csharp
Console.WriteLine(DateTime.Now); // 输出当前时间

// 创建一个名为 "AppDomain1" 的应用程序域
AppDomain appDomain1 = AppDomain.CreateDomain("AppDomain1");

// 在 "AppDomain1" 应用程序域中创建 LockTest 对象
LockTest Worker1 = (LockTest)appDomain1.CreateInstanceAndUnwrap(
    Assembly.GetExecutingAssembly().FullName,
    "ConsoleApplication1.LockTest");
Worker1.Run(); // 调用 LockTest 对象的 Run() 方法

// 创建另一个名为 "AppDomain2" 的应用程序域
AppDomain appDomain2 = AppDomain.CreateDomain("AppDomain2");

// 在 "AppDomain2" 应用程序域中创建 LockTest 对象
LockTest Worker2 = (LockTest)appDomain2.CreateInstanceAndUnwrap(
    Assembly.GetExecutingAssembly().FullName,
    "ConsoleApplication1.LockTest");
Worker2.Run(); // 调用 LockTest 对象的 Run() 方法

// LockTest 类，通过实现 MarshalByRefObject 接口实现了跨应用程序域边界的远程访问
public class LockTest : MarshalByRefObject
{
    public void Run()
    {
        lock (typeof(int)) // 使用 typeof(int) 对象进行互斥锁，确保其他线程无法进入该代码块；
        {
            Thread.Sleep(10000); // 休眠 10 秒钟，模拟线程执行耗时操作；
            Console.WriteLine(AppDomain.CurrentDomain.FriendlyName + ": Thread 释放," + DateTime.Now); // 输出应用程序域名称和当前时间
        }
    }
}
```
![res002](https://img.jbzj.com/file_images/article/201504/201541092938448.png?201531092945)

以上代码的执行步骤及结果如下：

1. 输出当前时间；
2. 创建名为 "AppDomain1" 的应用程序域并在其中启动一个名为 "ConsoleApplication1.LockTest" 的 `LockTest` 对象的 `Run` 方法；
3. 创建名为 "AppDomain2" 的应用程序域并在其中启动一个名为 "ConsoleApplication1.LockTest" 的 `LockTest` 对象的 `Run` 方法；
4. `LockTest` 对象的 `Run` 方法中，使用 `lock` 关键字对 `typeof(int)` 对象进行互斥锁，确保并发访问安全；
5. 输出应用程序域名称和当前时间，表明哪个应用程序域正在运行该操作。

以上代码的结果输出顺序可能会有所不同，但应用程序域的名称是确定的。在 `Run` 方法中使用 `lock` 关键字确保了在输出后面应用程序域的名称和当前时间点之前不会输出其他线程的信息，从而确保了操作的并发安全。

同时，在该示例代码中，一个应用程序域的工作过程不影响另一个应用程序域的工作，它们是两个互相独立的工作空间。

第一个例子说明，在同进程同域，不同线程下，锁type int，其实锁的是同一个int对象。所以要慎用。

第二个例子，这里就简单说下。

      A: CLR启动时，会创建 系统域（System Domain）和共享域（Shared Domain）， 默认程序域（Default AppDomain）。 系统域和共享域是单例的。程序域可以有多个，例子中我们使用AppDomain.CreateDomain方法创建的。

      B:  按正常来说，每个程序域的代码都是隔离，互不影响的。但对于一些基础类型来说，每个程序域都重新加载一份，就显得有点浪费，带来额外的损耗压力。聪明的CLR会把一些基本类型Object, ValueType, Array, Enum, String, and Delegate等所在的程序集MSCorLib.dll，在CLR启动过程中都会加载到共享域。  每个程序域都会使用共享域的基础类型实例。 

      C: 而每个程序域都有属于自己的托管堆。托管堆中最重要的是GC heap和Loader heap。GC heap用于引用类型实例的存储，生命周期管理和垃圾回收。Loader heap保存类型系统，如MethodTable，数据结构等，Loader heap生命周期不受GC管理，跟程序域卸载有关。

     所以共享域中Loader heap MSCorLib.dll中的int实例会一直保留着，直到进程结束。单个程序域卸载也不受影响。作用域很大有没有！！！

     这时第二个例子也很容易理解了。 锁int实例是跨程序域的，MSCorLib中的基础类型都是这样。 极容易造成死锁，慎用。  而自定义类型则会加载到自己的程序域，不会影响别人。

3：字符串的锁

我们都知道锁的目的，是为了多线程下值被破坏。也知道string在c#是个特殊对象，值是不变的，每次变动都是一个新对象值，这也是推荐stringbuilder原因。如例：

上述代码定义了两个字符串，使用 `ReferenceEquals` 方法检查它们是否引用同一个字符串，同时还检查了一个字符串字面量是否与已知字符串引用相同。

```csharp
string str1 = "mushroom"; // 定义一个字符串变量 "mushroom"
string str2 = "mushroom"; // 定义另一个字符串变量 "mushroom"
var result1 = object.ReferenceEquals(str1, str2); // 检查 str1 和 str2 是否引用同一个字符串，存储检查结果到 result1 变量中
var result2 = object.ReferenceEquals(str1, "mushroom"); // 检查 str1 是否引用 "mushroom" 字符串，存储检查结果到 result2 变量中
Console.WriteLine(result1 + "-" + result2); // 输出检查结果

// 检查结果为 True-True
```

以上代码输出了 True-True，表示两个字符串引用了同一个字符串。这是因为字符串字面量在编译时被存储在常量池中，所以当定义另一个字符串并将其赋值为相同的字面量时，它们引用相同的对象。

在 C# 中，字符串属于引用类型，使用 `ReferenceEquals` 方法来比较两个字符串是否引用相同的对象。本例中使用了 `object.ReferenceEquals` 方法，这在实际代码中可能会更少见。

可以从上述代码中了解到字符串的引用类型特点，同时还演示了如何使用 `ReferenceEquals` 方法来比较两个字符串是否引用相同的对象。

 正式由于c#中字符串的这种特性，所以字符串是在多线程下是不会被修改的，只读的。它存在于SystemDomain域中managed heap中的一个hash table中。Key为string本身，Value为string对象的地址。

 当程序域需要一个string的时候，CLR首先在这个Hashtable根据这个string的hash code试着找对应的Item。如果成功找到，则直接把对应的引用返回，否则就在SystemDomain对应的managed heap中创建该 string，并加入到hash table中，并把引用返回。所以说字符串的生命周期是基于整个进程的，也是跨AppDomain。

4：monitor用法

介绍下Wait，Pulse,PulseAll的用法。有注释，大家直接看代码吧。

上述代码演示了如何使用 `Monitor` 类的 `Enter`、`Wait` 和 `Pulse` 方法来实现线程间的同步和通信。

```csharp
static string str = "mushroom"; // 定义一个静态字符串

static void Main(string[] args)
{
    // 创建一个新线程
    new Thread(() =>
    {
        bool isGetLock = false;

        // 尝试获取锁
        Monitor.Enter(str, ref isGetLock);
        try
        {
            Console.WriteLine("Thread1第一次获取锁");
            Thread.Sleep(5000);
            Console.WriteLine("Thread1暂时释放锁，并等待其他线程释放通知信号。");

            // 等待从其他线程发送的通知信号
            Monitor.Wait(str);

            Console.WriteLine("Thread1接到通知,第二次获取锁。");
            Thread.Sleep(1000);
        }
        finally
        {
            if (isGetLock)
            {
                // 释放锁
                Monitor.Exit(str);

                Console.WriteLine("Thread1释放锁");
            }
        }
    }).Start();

    Thread.Sleep(1000);

    // 创建另一个新线程
    new Thread(() =>
    {
        bool isGetLock = false;

        // 尝试获取锁，但会一直等待
        Monitor.Enter(str, ref isGetLock); 

        try
        {
            Console.WriteLine("Thread2获得锁");
            Thread.Sleep(5000);

            // 发送通知信号给等待的线程
            Monitor.Pulse(str);

            Console.WriteLine("Thread2通知其他线程，改变状态。");
            Thread.Sleep(1000);
        }
        finally
        {
            if (isGetLock)
            {
                // 释放锁
                Monitor.Exit(str);

                Console.WriteLine("Thread2释放锁");
            }
        }
    }).Start();

    Console.ReadLine();
}
```

以上代码演示了两个线程之间的同步和通信。主要步骤如下：

1. 创建一个静态字符串 `str`；
2. 在主线程中创建一个新线程代表 `Thread1`，该线程尝试获取 `str` 的锁，并输出相应的信息；
3. 在主线程中创建另一个新线程代表 `Thread2`，该线程尝试获取 `str` 的锁，等待一段时间后发送通知信号给 `Thread1`，并输出相应的信息；
4. 主线程等待用户输入后结束。

代码运行结果如下：

```
Thread1第一次获取锁
Thread2获得锁
Thread1暂时释放锁，并等待其他线程释放通知信号。
Thread2通知其他线程，改变状态。
Thread1接到通知,第二次获取锁。
Thread2释放锁
Thread1释放锁
```

上述输出结果说明了以下情况：
- `Thread1` 获取了 `str` 的锁，然后释放锁并等待通知；
- `Thread2` 获取了 `str` 的锁，并发送通知给 `Thread1`；
- `Thread1` 接收到通知后再次获取 `str` 的锁； 
- 最后，两个线程依次释放了 `str` 的锁。

通过这个例子，我们可以看到 `Monitor.Enter` 和 `Monitor.Exit` 的使用来控制共享资源的互斥访问，以及 `Monitor.Wait` 和 `Monitor.Pulse` 的使用来实现线程间的通信。

## 二：mutex

 lock是不能跨进程锁的。 mutex作用和lock类似，但是它能跨进程锁资源(走的是windows内核构造)。 我们来看个例子

上述代码演示了如何使用 `Mutex` 类来实现进程间的同步。代码中定义了一个名为 `mutex` 的静态 `Mutex` 对象，用于同步多个进程的访问，并使用 `out` 参数返回了一个名为 `createNew` 的布尔值，指示是否已经创建了名为 "mushroom.mutex" 的互斥对象。

```csharp
static bool createNew = false; // 布尔值，指示是否已经创建了名为 "mushroom.mutex" 的互斥对象

public static Mutex mutex = new Mutex(true, "mushroom.mutex", out createNew); // 创建一个新的互斥对象，并将 createNew 变量用于检查是否创建成功

static void Main(string[] args)
{
    if (createNew) // 如果当前进程是第一个进程，则拥有互斥对象的所有权
    {
        try
        {
            Run(); // 启动主要的程序
        }
        finally
        {
            mutex.ReleaseMutex(); // 释放互斥对象
        }
    }
    else if (mutex.WaitOne(10000, false)) // 如果当前进程不是第一个进程，等待互斥对象的释放
    {
        try
        {
            Run(); // 启动主要的程序
        }
        finally
        {
            mutex.ReleaseMutex(); // 释放互斥对象
        }
    }
    else // 如果无法获取互斥对象的所有权，则显示“已经有实例了”等信息
    {
        Console.WriteLine("已经有实例了。");
        Console.ReadLine();
    }
}

static void Run()
{
    Console.WriteLine("实例1");
    Console.ReadLine(); // 等待用户的输入，然后结束程序
}
```

以上代码演示了如何使用 `Mutex` 类来实现进程间的同步。主要步骤如下：

1. 创建一个名为 "mushroom.mutex" 的互斥对象，并将 `createNew` 变量用于检查是否创建成功；
2. 如果当前进程是第一个使用 `mutex` 的进程，则拥有互斥对象的所有权，并启动主要的程序；
3. 如果当前进程不是第一个使用 `mutex` 的进程，则等待互斥对象的释放，并启动主要的程序；
4. 如果无法获取互斥对象的所有权，则显示“已经有实例了”等信息；
5. `Run` 方法实际上是主要的程序，它只输出一个 "实例1" 字符串，等待用户输入并结束程序。

可以从上述代码中了解到 `Mutex` 类的使用方法，该类是用于控制多个进程之间的同步和互斥访问。其具体使用方式为调用 `WaitOne` 方法来尝试获取互斥对象的所有权，并调用 `ReleaseMutex` 方法来释放互斥对象。同时，在代码中还使用了 `out` 参数来确定互斥对象是否已经被创建。

我们顺序起A  B实例测试下。   A首先拿到锁，输出 实例1 。   B在等待， 如果10秒内A释放，B拿到执行Run()。  超时后输出  已经有实例了。

这里注意的是第一个拿到处理信号 的实例，已经拿到锁了。不需要再WaitOne。  否则报异常。 

## 三：Semaphore

 即信号量，我们可以把它理解为升级版的mutex。mutex对一个资源进行锁，semaphore则是对多个资源进行加锁。

semaphore是由windows内核维持一个int32变量的线程计数器，线程每调用一次、计数器减一、释放后对应加一， 超出的线程则排队等候。

走的是内核构造，所以semaphore也是可以跨进程的。

上述代码演示了如何使用 `Semaphore` 类来控制同时访问共享资源的线程数量。代码中创建了一个名为 "mushroom.Semaphore" 的信号量，并将 `createNew` 变量用于检查是否已经创建，同时设置初始和最大计数为 2。

`Semaphore` 类实现了 `IDisposable` 接口，因此在使用完成之后需要调用 `Dispose` 方法来释放信号量对象。

```csharp
static void Main(string[] args)
{
    Console.WriteLine("准备处理队列");
    bool createNew = false;
    SemaphoreSecurity ss = new SemaphoreSecurity(); //信号量权限控制

    Semaphore semaphore = new Semaphore(2, 2, "mushroom.Semaphore", out createNew, null); // 创建一个名为 "mushroom.Semaphore" 的信号量

    for (int i = 1; i <= 5; i++)
    {
        new Thread((arg) =>
        {
            semaphore.WaitOne(); // 在访问共享资源之前，等待信号量的计数器减一

            Console.WriteLine(arg + "处理中");
            Thread.Sleep(10000);

            semaphore.Release(); // 在完成共享资源的访问后，将信号量的计数器加一
        }).Start(i);
    }

    Console.ReadLine(); // 等待用户的输入，然后结束程序

    semaphore.Dispose(); // 释放信号量对象
}
```

以上代码演示了如何使用 `Semaphore` 类来控制同时访问共享资源的线程数量。主要步骤如下：

1. 创建一个初始计数和最大计数均为 2 的信号量对象；
2. 在一个 `for` 循环中创建 5 个线程，并在每个线程中调用 `WaitOne` 方法来等待信号量对象；
3. 输出 "处理中" 的字符串并休眠 10 秒钟模拟正在访问共享资源；
4. 在访问完成之后，调用 `Release` 方法释放信号量对象；
5. `Console.ReadLine()` 方法用于让程序在所有线程都运行完之前等待用户的输入，并显示 "准备处理队列" 的提示信息；
6. `Dispose` 方法在程序结束时释放信号量对象。

可以从上述代码中了解到 `Semaphore` 类的使用方式，该类是用于控制同时访问共享资源的线程数量。 `Semaphore`的初始计数和最大计数可以通过参数进行控制。同时，在使用完成之后需要调用 `Dispose` 方法来释放信号量对象。 运行该程序，可以看到输出结果类似于：

```
准备处理队列
4处理中
2处理中
3处理中
1处理中
5处理中
``` 

其中，输出表示线程正在处理的编号。由于每次只能有 2 个线程访问共享资源，因此输出顺序不一定是从 1 到 5。


## 四：总结

 mutex、Semaphore  需要由托管代码转成本地用户模式代码、再转换为本地内核代码。 

 反之同样，饶了一大圈，性能肯定不会很好。所以仅在需要跨进程的场景才使用。
