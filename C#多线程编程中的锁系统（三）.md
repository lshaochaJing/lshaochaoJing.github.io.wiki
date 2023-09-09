## C#多线程编程中的锁系统（三）

### 一：理论

我们晓得线程同步可分为，用户模式构造和内核模式构造。

内核模式构造：是由windows系统本身使用，内核对象进行调度协助的。内核对象是系统地址空间中的一个内存块，由系统创建维护。

　　内核对象为内核所拥有，而不为进程所拥有，所以不同进程可以访问同一个内核对象, 如进程，线程，作业，事件，文件，信号量，互斥量等都是内核对象。

　　而信号量，互斥体，事件是windows专门用来帮助我们进行线程同步的内核对象。

　　对于线程同步操作来说，内核对象只有2个状态， 触发(终止，true)、未触发(非终止，false)。 未触发不可调度，触发可调度。

用户模式构造：是由特殊CPU指令来协调线程，上节讲的volatile实现就是一种，Interlocked也是。  也可称为非阻塞线程同步。

### 二：WaitHandle

在windows编程中，我们通过API创建一个内核对象后会返回一个句柄，句柄则是每个进程句柄表的索引，而后可以拿到内核对象的指针、掩码、标示等。

 而WaitHandle抽象基类类作用是包装了一个windows内核对象的句柄。我们来看下其中一个WaitOne的函数源码(略精简)。

以上代码是 .NET Framework 中 WaitHandle 类的一部分实现，用于等待事件的发生，并阻塞当前的线程。WaitHandle 类提供了三种方法 WaitOne、WaitAny 和 WaitAll，分别对应等待一个事件、等待多个事件中任意一个事件发生以及等待多个事件全部发生。本文重点解释 WaitOne 方法的实现。

以下是每段代码的注释：

```csharp
public virtual bool WaitOne(TimeSpan timeout)

{
    // 调用 WaitOne 方法的重载，传入一个超时时间，单位为 TimeSpan
    return WaitOne(timeout, false); 
}

// 等待一个事件的发生，其中 safeWaitHandle 是一个安全的包装器，用于线程间通信
// timeout 表示超时时间，单位为毫秒，exitContext 表示是否退出上下文（即是否关闭当前线程中的所有处理器亲和力）
[System.Security.SecuritySafeCritical]
[SuppressMessage("Microsoft.Concurrency", "CA8001", Justification = "Reviewed for thread-safety.")]
private bool WaitOne(long timeout, bool exitContext)
{
    // 调用 Win API 执行内部等待
    return InternalWaitOne(safeWaitHandle, timeout, hasThreadAffinity, exitContext);
}

// 调用 Win API 执行 WaitOne 操作，并返回执行结果
[System.Security.SecurityCritical] 
internal static bool InternalWaitOne(SafeHandle waitableSafeHandle, long millisecondsTimeout, bool hasThreadAffinity, bool exitContext)
{
    // 终止当前调用线程的执行，直到指定的 waitableSafeHandle 收到信号或者超时
    int ret = WaitOneNative(waitableSafeHandle, (uint)millisecondsTimeout, hasThreadAffinity, exitContext);

    // 如果收到 WAIT_ABANDONED 信号，则抛出一个 AbandonedMutexException 异常
    if (ret == WAIT_ABANDONED)
    {
        ThrowAbandonedMutexException();
    }

    // 根据返回结果判断 WaitOne 操作是否超时
    return (ret != WaitTimeout);
}

// 调用 Win API 实现 WaitOne 操作，返回 Win API 的执行结果
[System.Security.SecurityCritical]
[ResourceExposure(ResourceScope.None)]
[MethodImplAttribute(MethodImplOptions.InternalCall)]
private static extern int WaitOneNative(SafeHandle waitableSafeHandle, uint millisecondsTimeout, bool hasThreadAffinity, bool exitContext);
```

注意，以上代码摘自 .NET Framework 的核心类库，如果想要尝试运行这个方法，需要将该代码段嵌入到完整的 .NET Framework 环境中才能运行。因此，无法给出具体的代码运行结果。然而，可以确定的是，WaitOne 方法会阻塞当前的线程，直到传入的事件发生。如果 WaitOne 方法执行正常，则会返回 true，如果超时则返回 false。

 WaitAll 和WaitAny 调用win32中，waitformultipleobjectsEx函数。

SignalAndWaitOne 调用win32中，signalandwait函数。

调用api带ex都是设置超时的。 如果我们在c#中不传，默认是-1 表示无限期等待。

其中SafeWaitHandle字段，包含了一个win32内核对象句柄。

理解了WaitHandle其他都好办了，我们来看下它的派生类型。

以下是每段代码的注释：

```csharp
WaitHandle
    |——EventWaitHandle    // EventWaitHandle 是 WaitHandle 的子类，用于创建和操作系统事件相关的操作。
        |——AutoResetEvent    // AutoResetEvent 是 EventWaitHandle 的子类，它表示一个可以自动重置的事件。
        |——ManualResetEvent    // ManualResetEvent 是 EventWaitHandle 的子类，它表示一个需要手动重置的事件。
    |——Semaphore    // Semaphore 类用于创建和操作系统信号量相关的操作。信号量是一种用于控制并发访问资源的机制。
    |——Mutex    // Mutex 类用于创建和操作系统互斥体相关的操作。互斥体用于控制对共享资源的独占访问。

以上代码片段列出了 .NET Framework 中 WaitHandle 类的一些子类。这些子类提供了不同类型的等待句柄，用于实现线程同步和资源管理。

代码运行结果：
没有具体的代码运行结果，因为以上代码只是声明了一些类的结构，具体的运行结果取决于实际使用这些类的代码。这些类提供了一些方法和属性，例如 WaitOne、Set、Reset 等，可以根据需要来使用这些方法实现线程同步和资源管理的逻辑。具体的代码运行结果会根据实际使用情况而有所不同。

其中Semaphore和mutex第一章已经说过了，下面来看看其他的。

### 三：AutoResetEvent

   使用示例如下，有简单注释。   关于描述，尽量贴近系统自身术语。

以下是每段代码的注释：

```csharp
static void Main(string[] args)
{
    // 创建一个 AutoResetEvent 对象，初始状态为非终止，即触发状态为 false
    AutoResetEvent waitHandler = new AutoResetEvent(false);

    // 启动一个新的线程，该线程等待 AutoResetEvent 收到信号
    new Thread(() =>
    {
        waitHandler.WaitOne();  // 阻塞当前线程，等待底层内核对象收到信号
        Console.WriteLine("接收到信号，开始处理。");
    }).Start();

    // 启动一个新的线程，并在 2 秒后向 AutoResetEvent 对象发送信号
    new Thread(() =>
    {
        Thread.Sleep(2000);
        Console.WriteLine("发信号");
        waitHandler.Set();    // 向内核对象发送信号。设置事件对象为非终止状态、false，解除阻塞。
    }).Start();

    //waitHandler.Close(); // 释放句柄资源。
    //waitHandler.Reset();  // 手动设置事件为非终止状态、false，线程阻塞。

    Console.ReadLine();
}
```

代码的执行过程如下：

1. 程序运行后，首先创建了一个 AutoResetEvent 对象，并将触发状态设置为 false。

2. 程序启动了两个线程，第一个线程等待 AutoResetEvent 收到信号并处理。第二个线程在等待 2 秒后向 AutoResetEvent 对象发送信号。

3. 第一个线程调用 WaitOne 方法阻塞自己，等待 AutoResetEvent 收到信号。

4. 第二个线程经过 2 秒后调用 Set 方法向 AutoResetEvent 对象发送信号。

5. AutoResetEvent 收到信号后，触发状态变为 true。此时，WaitOne 方法阻塞的线程接收到信号解除阻塞，开始执行相应的处理逻辑。在本例中，由于只有一个线程在等待信号，因此此线程将开始运行。

6. 主线程等待用户输入后结束。

总结：以上代码演示了 AutoResetEvent 的基本用法，包括等待信号和发送信号的过程。其中，使用 WaitOne 方法阻塞当前线程等待信号，使用 Set 方法发送信号。由于 AutoResetEvent 只能触发一次，因此每次需要等待信号时，都需要将触发状态重置为 false，即使用构造函数的参数重新初始化对象或调用 Reset 方法。

WaitOne 阻塞线程，非自旋。

Set()   发出一个信号后，设置事件状态为false。  这本应该是2步的操作，AutoResetEvent.set()函数，给2步一起自动做了，很方便。

### 四：ManualResetEvent

 这个和上面基本一样，从字面来说需要手动重置状态，我们来看例子。

以下是每段代码的注释：

```csharp
ManualResetEvent manualWaitHandler = new ManualResetEvent(false); //创建 ManualResetEvent 对象，将触发状态设置为 false。

new Thread(() =>
{
    manualWaitHandler.WaitOne();  //阻塞当前线程对象，等待信号。
    Console.WriteLine("接收到信号，开始处理。");
    manualWaitHandler.Reset();  //手动设置 ManualResetEvent 对象状态为非终止状态，false。
    manualWaitHandler.WaitOne();  //这里直接阻塞等待无效，因为 ManualResetEvent 对象还是 true，必须手动调用 Reset 方法。
    Console.WriteLine("第二次接收到信号，开始处理。");
}).Start();

new Thread(() =>
{
    Thread.Sleep(2000);
    Console.WriteLine("发信号");
    manualWaitHandler.Set();    //向事件对象发送 ok 信号。
    Thread.Sleep(2000);
    Console.WriteLine("第二次发信号");
    manualWaitHandler.Set();
}).Start();

Console.ReadLine();
```

代码的执行过程如下：

1. 程序运行后，首先创建了一个 ManualResetEvent 对象，并将触发状态设置为 false。

2. 程序启动了两个线程，第一个线程等待 ManualResetEvent 对象收到信号并处理。第二个线程在等待 2 秒后向 ManualResetEvent 对象发送信号。

3. 第一个线程调用 WaitOne 方法阻塞自己，等待 ManualResetEvent 对象收到信号。

4. 第二个线程等待 2 秒后调用 Set 方法向 ManualResetEvent 对象发送信号，将触发状态设置为 true。

5. ManualResetEvent 收到第一个信号后，触发状态变为 true。此时第一个线程接收到信号解除阻塞，开始执行相应的处理逻辑。

6. 第一个线程处理完任务后，手动调用 Reset 方法将触发状态重置为 false。

7. 第一个线程再次调用 WaitOne 方法阻塞自己等待信号。此时由于 ManualResetEvent 对象状态已经被重置为 false，因此调用 WaitOne 方法将会阻塞线程，等待 ManualResetEvent 对象接收到新的信号。

8. 第二个线程经过 4 秒后再次调用 Set 方法向 ManualResetEvent 对象发送信号，将触发状态再次设置为 true。

9. ManualResetEvent 对象收到第二个信号后，第一个线程重新接收到信号解除阻塞，开始执行相应的处理逻辑。

10. 主线程等待用户输入后结束。

总结：以上代码演示了 ManualResetEvent 的基本用法，包括等待信号、发送信号以及手动重置触发状态的过程。与 AutoResetEvent 不同，ManualResetEvent 的触发状态可以被多次触发。正是由于这种特性，ManualResetEvent 在一些需要多次等待信号的场景中更为适用。

这2则区别很小，其实是系统Api的区分，不是net类库实现的。

在Win32Native类中，我可以看到KERNEL32 api 有这么个参数isManualReset。

以下是每行代码的注释：

```csharp
[DllImport(KERNEL32, SetLastError=true, CharSet=CharSet.Auto, BestFitMapping=false)]
// 使用 DllImport 特性引入 KERNEL32.dll 动态链接库。SetLastError 表示指示是否将最后的 Win32 错误代码保存到错误状态中。
// CharSet.Auto 表示根据当前系统的字符集自动选择字符集。
// BestFitMapping=false 表示禁用默认的字符集映射。

[ResourceExposure(ResourceScope.Machine)]
// 表示本次调用会对机器资源进行访问。

internal static extern SafeWaitHandle CreateEvent(SECURITY_ATTRIBUTES lpSecurityAttributes, bool isManualReset, bool initialState, String name);
// 使用 extern 关键字声明外部方法，指示该方法定义在外部的动态链接库中。
// SafeWaitHandle 是一个安全的包装类，包装了操作系统提供的等待句柄，确保资源的正确使用和释放。
// CreateEvent 是 KERNEL32.dll 中的函数，用于创建一个事件对象。

```

总结：以上代码通过 DllImport 特性引入了 KERNEL32.dll 动态链接库，并声明了 CreateEvent 方法用于创建事件对象。使用 SafeWaitHandle 类型指定函数返回值，以确保对等待句柄的正确使用和释放。ResourceExposure 特性指示这段代码访问了机器资源。

### 五：总结

基于内核模式构造的同步步骤是：   托管代码->用户模式代码->内核模式代码。

用户模式构造， 是利用CPU特殊指令，进行原子操作。

用户模式代码，如图。 是指  托管代码调用 win32代码 这一层，   之后在调内核模式代码。

![用户模式](https://img.jbzj.com/file_images/article/201504/201541093940738.jpg?201531093952)












