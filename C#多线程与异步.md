# 一、[多线程](https://so.csdn.net/so/search?q=%E5%A4%9A%E7%BA%BF%E7%A8%8B&spm=1001.2101.3001.7020)相关的基本概念

**进程（Process）**：是系统中的一个基本概念。 一个正在运行的应用程序在操作系统中被视为一个进程，包含着一个运行程序所需要的资源，进程可以包括一个或多个线程 。
进程之间是相对独立的，一个进程无法访问另一个进程的数据（除非利用[分布式](https://so.csdn.net/so/search?q=%E5%88%86%E5%B8%83%E5%BC%8F&spm=1001.2101.3001.7020)计算方式），一个进程运行的失败也不会影响其他进程的运行，Windows系统就是利用进程把工作划分为多个独立的区域的。

进程可以理解为一个程序的基本边界。

**线程（Thread）：**是 进程中的基本执行单元，是操作系统分配CPU时间的基本单位 ，在进程入口执行的第一个线程被视为这个进程的 主线程 。

## 多线程能实现的基础：

　　1、CPU运行速度太快，硬件处理速度跟不上，所以操作系统进行分时间片管理。这样，宏观角度来说是多线程并发 ，看起来是同一时刻执行了不同的操作。但是从微观角度来讲，同一时刻只能有一个线程在处理。

　　2、目前电脑都是多核多CPU的，一个CPU在同一时刻只能运行一个线程，但是 多个CPU在同一时刻就可以运行多个线程 。

## 多线程的优点：

　　可以同时完成多个任务；可以让占用大量处理时间的任务或当前没有进行处理的任务定期将处理时间让给别的任务；可以随时停止任务；可以设置每个任务的优先级以优化程序性能。

## 多线程的缺点：

　　1、 内存占用  线程也是程序，所以线程需要占用内存，线程越多，占用内存也越多(每个线程都需要开辟堆栈空间，多线程时有时需要切换时间片)。

　　2、 管理协调 多线程需要协调和管理，所以需要占用CPU时间以便跟踪线程，线程太多会导致控制太复杂。

　　3、 资源共享   线程之间对共享资源的访问会相互影响，必须解决争用共享资源的问题。

二、C#中的线程使用

## 基本使用

### 无参时

```csharp
using System;
using System.Threading;

class Program
{
    // 主程序入口
    static void Main(string[] args)
    {
        ThreadTest test = new ThreadTest();
        
        // 创建一个新的线程，调用实例方法 Func2
        Thread thread1 = new Thread(test.Func2);
        thread1.Start(); // 启动线程

        Console.ReadKey(); // 等待用户按下任意键结束程序
    }
}

class ThreadTest
{
    // 实例方法，输出一条消息
    public void Func2()
    {
        Console.WriteLine("这是实例方法");
    }
}
```

代码解析：
- 在主程序入口(Main)中，创建了一个 ThreadTest 类的实例对象 test。
- 创建了一个新的线程 thread1，并使用 test 对象的实例方法 Func2 来作为线程的执行代码。
- 调用线程的 Start 方法，启动新线程。
- 主线程调用 ReadKey 方法等待用户按下任意键，以防止程序立即结束。
- 当用户按下键后，程序结束。

输出结果：
```
这是实例方法
```

程序输出了一个消息 "这是实例方法"，表明线程成功执行了实例方法 Func2 中的逻辑。


### 有参时

```csharp
using System;
using System.Threading;

class Program
{
    // 主程序入口
    static void Main(string[] args)
    {
        ThreadTest test = new ThreadTest();
        
        // 创建一个新的线程，调用带有参数的实例方法 Func1
        Thread thread1 = new Thread(new ParameterizedThreadStart(test.Func1));
        thread1.Start("有参的实例方法"); // 启动线程并传递字符串参数

        Console.ReadKey(); // 等待用户按下任意键结束程序
    }
}

class ThreadTest
{
    // 带有参数的实例方法，输出传入的参数值
    public void Func1(object o)
    {
        Console.WriteLine(o);
    }
}
```

代码解析：
- 在主程序入口(Main)中，创建了一个 ThreadTest 类的实例对象 test。
- 创建了一个新的线程 thread1，并使用 test 对象的带有参数的实例方法 Func1 来作为线程的执行代码。这里使用了 ParameterizedThreadStart 委托来指定线程的入口点，该委托接受一个 object 类型的参数。
- 调用线程的 Start 方法并传递参数，启动新线程。
- 主线程调用 ReadKey 方法等待用户按下任意键，以防止程序立即结束。
- 当用户按下键后，程序结束。

输出结果：
```
有参的实例方法
```

程序输出了传递给线程的参数值 "有参的实例方法"，表明线程成功执行了带有参数的实例方法 Func1 中的逻辑。

## 常用的属性和方法

属性名称                          说明
CurrentThread                    获取当前正在运行的线程

ExecutionContext                 获取一个 ExecutionContext 对象，该对象包含有关当前线程的各种上下文的信息。

sBackground                      bool，指示某个线程是否为后台线程

IsThreadPoolThread               bool，指示线程是否属于托管线程池

ManagedThreadld                  int,获取当前托管线程的唯一标识符

Name                             string,获取或设置线程的名称。

Priority                         获取或设置一个值，该值指示线程的调度优先级。Lowest<BelowNormal<Normal<AboveNormalHighest

ThreadState                      获取一个值，该值包含当前线程的状态。Unstarted、Sleeping、Running 等


方法名称                         说明

GetDomain()                      返回当前线程正在其中运行的当前域

GetDomainld()                    返回当前线程正在其中运行的当前域ld。

start()                          执行本线程。(不一定立即执行，只是标记为可以执行)

Suspend()                        挂起当前线程，如果当前线程已属于挂起状态则此不起作用

Resume()                         继续运行已挂起的线程

Interrupt()                      中断处于 WaitSleepJoin 线程状态的线程

Abort()                           终结线程

Join()                            阻塞调用线程，直到某个线程终止

Sleep()                          把正在运行的线程挂起一段时间


让我们一起来看一简单的演示线程方法的栗子

![线程方法巧记](https://img-blog.csdnimg.cn/img_convert/9bb0dd4739d8ffb5bb8653216176aba8.png)

解析：

当点击Start按钮，线程启动文本框会开始追加【第x次】字符串；点击Suspend按钮，线程挂起，停止追加字符串；点击Resume按钮会让挂起线程继续运行；点击Interrupt按钮弹出一个异常信息，线程状态从WaitSleepJoin变为Running，线程继续运行；点击Abort按钮会弹出一个异常信息并销毁线程。

一点补充：Suspend、Resume方法已不建议使用，推荐使用AutoResetEvent和ManualResetEvent来控制线程的暂停和继续，用法也十分简单，这里不详细介绍，有兴趣的小伙伴可以研究下。

所谓同步： 是指在某一时刻只有一个线程可以访问变量 。

　　c#为同步访问变量提供了一个非常简单的方式，即使用c#语言的关键字Lock，它可以把一段代码定义为互斥段，互斥段在一个时刻内只允许一个线程进入执行，实际上是Monitor.Enter(obj),Monitor.Exit(obj)的语法糖。在c#中，lock的用法如下：

```csharp
lock (obj) { dosomething... }
```
　
obj代表你希望锁定的对象，注意一下几点：

　　1. lock不能锁定空值 ，因为Null是不需要被释放的。 2. 不能锁定string类型 ，虽然它也是引用类型的。因为字符串类型被CLR“暂留”，这意味着整个程序中任何给定字符串都只有一个实例，具有相同内容的字符串上放置了锁，就将锁定应用程序中该字符串的所有实例。 3. 值类型不能被lock ，每次装箱后的对象都不一样 ，锁定时会报错 4  避免锁定public类型 如果该实例可以被公开访问，则 lock(this) 可能会有问题，因为不受控制的代码也可能会锁定该对象。

   推荐使用 private static readonly类型的对象，readonly是为了避免lock的代码块中修改对象，造成对象改变后锁失效。

以书店卖书为例

