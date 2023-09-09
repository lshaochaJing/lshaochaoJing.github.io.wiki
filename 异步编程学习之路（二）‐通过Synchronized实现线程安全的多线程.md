## [异步编程学习之路（二）‐通过Synchronized实现线程安全的多线程](https://blog.csdn.net/qq_19734597/article/details/85174886)

前文我们通过Thread实现了几种线程不安全的[多线程](https://so.csdn.net/so/search?q=%E5%A4%9A%E7%BA%BF%E7%A8%8B&spm=1001.2101.3001.7020)写法，导致最后的结果与预期的值不一样。

## 一、通过Synchronized实现安全的多线程

***
```csharp
using System;
using System.Collections.Generic;
using System.Threading;

public class TestThread
{
    private int count = 0;

    public static void Main(string[] args)
    {
        TestThread testThread = new TestThread();
        testThread.Calculation();
    }

    public void Calculation()
    {
        List<Thread> threads = new List<Thread>();

        // 定义一个Action对象，实现线程所需的操作
        Action action = () =>
        {
            lock (this) // 使用lock语句保证线程安全
            {
                for (int i = 0; i < 10000; i++)
                {
                    count++;
                }
            }
        };

        // 创建10个线程并启动
        for (int i = 0; i < 10; i++)
        {
            Thread thread = new Thread(new ThreadStart(action));
            threads.Add(thread);
            thread.Start();
        }

        // 循环判断所有线程是否都执行完毕
        while (true)
        {
            if (AllThreadFinish(threads))
            {
                Console.WriteLine(count); // 输出结果
                break;
            }
        }
    }

    // 判断所有线程是否执行完毕
    public Boolean AllThreadFinish(List<Thread> threads)
    {
        foreach (Thread thread in threads)
        {
            if (thread.IsAlive)
            {
                return false;
            }
        }
        return true;
    }
}
```

以上是使用C#语言实现的等效代码。在C#中，可以使用`lock`语句来实现可重入锁，保证线程安全性。通过在方法内部使用`Monitor.Wait(this)`来让线程等待，然后通过`Monitor.Pulse(this)`来唤醒等待的线程。在C#中，可以使用`Monitor`类来实现对监视器对象的锁定和等待通知机制。在以上代码中，创建了一个`Action`对象`action`，它实现了线程所需的操作，然后使用`lock`关键字对`count`变量进行累加操作。创建了10个线程并启动，每个线程都执行`lock`块中的累加操作。然后使用`AllThreadFinish()`方法判断所有线程是否执行完毕，最终输出结果。
结果可能会是一个不确定的数字，因为`count`变量在多个线程中被并发访问和修改，无法保证线程执行的顺序。为了获得正确的结果，可以在判断所有线程都执行完毕后进行输出。
***

有人说通过volatile也能够实现安全的多线程，得到正确的结果，代码如下：

***
```csharp
using System;
using System.Collections.Generic;
using System.Threading;

public class TestThread
{
    private volatile int count = 0;

    public static void Main(string[] args)
    {
        TestThread testThread = new TestThread();
        testThread.Calculation();
    }

    public void Calculation()
    {
        List<Thread> threads = new List<Thread>();

        // 定义一个Action对象，实现线程所需的操作
        Action action = () =>
        {
            for (int i = 0; i < 10000; i++)
            {
                count++;
            }
        };

        // 创建10个线程并启动
        for (int i = 0; i < 10; i++)
        {
            Thread thread = new Thread(new ThreadStart(action));
            threads.Add(thread);
            thread.Start();
        }

        // 循环判断所有线程是否都执行完毕
        while (true)
        {
            if (AllThreadFinish(threads))
            {
                Console.WriteLine(count); // 输出结果
                break;
            }
        }
    }

    // 判断所有线程是否执行完毕
    public Boolean AllThreadFinish(List<Thread> threads)
    {
        foreach (Thread thread in threads)
        {
            if (thread.IsAlive)
            {
                return false;
            }
        }
        return true;
    }
}
```

以上是使用C#语言实现的等效代码。与之前的代码相比，唯一的差别是在`count`变量前面加上了`volatile`修饰符。在C#中，`volatile`修饰符用来标记一个字段，确保多个线程对该字段的读取和写入操作都是原子的。这样可以保证不会出现线程安全问题。在以上代码中，`volatile`修饰符确保了多个线程对`count`变量的操作是可见的，避免了可能的线程安全问题，最终输出结果。
结果可能会是一个不确定的数字，因为`count`变量在多个线程中被并发访问和修改，无法保证线程执行的顺序。为了获得正确的结果，可以在判断所有线程都执行完毕后进行输出。
***

## C#内存模式
参考：[C#内存模式](https://blog.csdn.net/xuefeiliuyuxiu/article/details/81124146?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522169416224216800225541709%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=169416224216800225541709&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~blog~baidu_landing_v2~default-1-81124146-null-null.268^v1^control&utm_term=C%23%E5%86%85%E5%AD%98%E6%A8%A1%E5%BC%8F&spm=1018.2226.3001.4450)

导致多线程编程具有复杂性的原因之一是编译器和硬件可能会悄然改变程序的内存操作，尽管其方式不会影响单线程行为，但可能会影响多线程行为。 请考虑以下方法：
```csharp
void Init() {
  _data = 42;
  _initialized = true;
```
如果 _data 和 _initialized 是普通（即，非可变）字段，则允许编译器和处理器对这些操作重新排序，以便 Init 执行起来就像是用以下代码编写的：
```csharp
void Init() {
  _initialized = true;
  _data = 42;
}
```
在编译器和处理器中存在可导致此类型重新排序的不同优化，我将在第 2 部分中讨论这些情况。

在单线程程序中，Init 中语句的重新排序不会改变程序的意义。 只要在该方法返回之前更新 _initialized 和 _data，采用何种分配顺序就没有差别。 在单线程程序中，没有可以观察更新之间状态的第二个线程。

但在多线程程序中，分配顺序的不同可能会产生影响，因为当 Init 处于执行状态时另一个线程可能会读取字段。 因此，在 Init 的重新排序后的版本中，另一个线程可能会遵守 _initialized=true 和 _data=0 的条件。

C# 内存模型是一组规则，描述允许和不允许的内存操作重新排序类型。 所有程序都应该根据在规范中定义的保证进行编写。

但是，即使允许编译器和处理器对内存操作进行重新排序，也不意味着它们在实际情况下会始终这样做。 根据这个抽象 C# 内存模型而包含“错误”的许多程序仍会在运行特定版本 .NET Framework 的特定硬件上正确执行。 值得注意的是，x86 和 x64 处理器仅在某些范围较窄的方案中对操作重新排序；同样，CLR 实时 (JIT) 编译器不会执行所允许的许多转换。

尽管您在编写新代码时应该对这个抽象的 C# 内存模型已心中有数，但理解这个内存模型在不同体系结构上的实际实现方式是很有用的，特别是在尝试理解现有代码的行为时。










