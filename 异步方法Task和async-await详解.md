# 1、什么是异步

同步和异步主要用于修饰方法。当一个方法被调用时，调用者需要等待该方法执行完毕并返回才能继续执行，我们称这个方法是同步方法；当一个方法被调用时立即返回，并获取一个线程执行该

方法内部的业务，调用者不用等待该方法执行完毕，我们称这个方法为异步方法。

　　异步的好处在于**非阻塞(调用线程不会暂停执行去等待子线程完成)，因此我们把一些不需要立即使用结果、较耗时的任务设为异步执行，可以提高程序的运行效率**。

net4.0在ThreadPool的基础上推出了Task类，微软极力推荐使用Task来执行异步任务，现在C#类库中的异步方法基本都用到了Task；net5.0推出了async/await，让异步编程更为方便。

本篇主要介绍Task、async/await相关的内容，其他异步操作的方式会在下一篇介绍

## Task介绍

Task是在ThreadPool的基础上推出的，我们简单了解下ThreadPool。ThreadPool中有若干数量的线程，如果有任务需要处理时，会从线程池中获取一个空闲的线程来执行任务，

任务执行完毕后线程不会销毁，而是被线程池回收以供后续任务使用。当线程池中所有的线程都在忙碌时，又有新任务要处理时，线程池才会新建一个线程来处理该任务，如果线

程数量达到设置的最大值，任务会排队，等待其他任务释放线程后再执行。线程池能减少线程的创建，节省开销，看一个ThreadPool的栗子吧

```csharp
static void Main(string[] args)
{
    for (int i = 1; i <= 10; i++)
    {
        // 将一个任务添加到线程池队列中
        ThreadPool.QueueUserWorkItem(new WaitCallback((obj) => {
            Console.WriteLine($"第{obj}个执行任务");
        }), i);
    }
    Console.ReadKey(); // 等待用户按下任意键结束程序
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，使用 for 循环创建 10 个任务，并将任务添加到线程池队列中。
- 调用 Console.WriteLine 函数输出每个任务的编号。
- 使用 Console.ReadKey 函数等待用户按下任意键结束程序。

输出结果：
```
第1个执行任务
第2个执行任务
第4个执行任务
第3个执行任务
第5个执行任务
第6个执行任务
第8个执行任务
第9个执行任务
第7个执行任务
第10个执行任务
```

由于使用了线程池技术，任务可以并发执行，所以任务的输出结果**是无序的**。从输出结果可以看出，每个任务都输出了自己的编号，并且第一个和第二个任务的顺序**可能是随机的**。

　ThreadPool相对于Thread来说可以减少线程的创建，有效减小系统开销；但是ThreadPool不能控制线程的执行顺序，我们也不能获取线程池内线程取消/异常/完成的通知，

**即我们不能有效监控和控制线程池中的线程。**

###  Task创建和运行

　　我们知道了ThreadPool的弊端：我们不能控制线程池中线程的执行顺序，也不能获取线程池内线程取消/异常/完成的通知。net4.0在ThreadPool的基础上推出了Task，

Task拥有线程池的优点，同时也解决了使用线程池不易控制的弊端。

首先看一下怎么去创建并运行一个Task，Task的创建和执行方式有如下三种：

```csharp
static void Main(string[] args)
{
    //1.new方式实例化一个Task，需要通过Start方法启动
    Task task = new Task(() =>
    {
        Thread.Sleep(100);
        Console.WriteLine($"hello, task1的线程ID为{Thread.CurrentThread.ManagedThreadId}");
    });
    task.Start();

    //2.Task.Factory.StartNew(Action action)创建和启动一个Task
    Task task2 = Task.Factory.StartNew(() =>
    {
        Thread.Sleep(100);
        Console.WriteLine($"hello, task2的线程ID为{Thread.CurrentThread.ManagedThreadId}");
    });

    //3.Task.Run(Action action)将任务放在线程池队列，返回并启动一个Task
    Task task3 = Task.Run(() =>
    {
        Thread.Sleep(100);
        Console.WriteLine($"hello, task3的线程ID为{Thread.CurrentThread.ManagedThreadId}");
    });

    Console.WriteLine("执行主线程！");
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了3种实例化并执行任务的方法。
- 第一种方式是使用 new 关键字实例化一个 Task，并通过调用 Start 方法启动任务。
- 第二种方式是使用 Task.Factory.StartNew 方法创建并启动一个任务，返回一个 Task 对象。
- 第三种方式是使用 Task.Run 方法将任务放进线程池队列中，并返回一个 Task 对象。
- 三种方式中，都是通过 Action 方法，传入任务需要执行的委托。
- 每个任务在启动后，都会暂停 100 毫秒，然后输出自己的线程 ID。
- 在所有任务执行前，主线程会先输出“执行主线程！”这句话。
- 最后通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
执行主线程！
hello, task2的线程ID为** (随机数字)
hello, task3的线程ID为** (随机数字)
hello, task1的线程ID为** (随机数字)
```
执行结果中，“执行主线程！”这句话先输出，然后三个任务输出各自的线程 ID，线程 ID 是随机生成的数字。三个任务可以在同一时间内并发执行，所以输出结果的顺序不一定是固定的。


我们看到先打印"执行主线程"，然后再打印各个任务，说明了Task不会阻塞主线程。上边的栗子Task都没有返回值，我们也可以创建有返回值的Task<TResult>，

用法和没有返回值的基本一致,我们简单修改一下上边的栗子，代码如下：

```csharp
static void Main(string[] args)
{
    //1.new方式实例化一个Task，需要通过Start方法启动
    Task<string> task = new Task<string>(() =>
    {
        return $"hello, task1的ID为{Thread.CurrentThread.ManagedThreadId}";
    });
    task.Start();

    //2.Task.Factory.StartNew(Func func)创建和启动一个Task
    Task<string> task2 = Task.Factory.StartNew<string>(() =>
    {
        return $"hello, task2的ID为{Thread.CurrentThread.ManagedThreadId}";
    });

    //3.Task.Run(Func func)将任务放在线程池队列，返回并启动一个Task
    Task<string> task3 = Task.Run<string>(() =>
    {
        return $"hello, task3的ID为{Thread.CurrentThread.ManagedThreadId}";
    });

    Console.WriteLine("执行主线程！");
    Console.WriteLine(task.Result);
    Console.WriteLine(task2.Result);
    Console.WriteLine(task3.Result);
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了3种实例化并执行任务的方法，返回值为 string 类型。
- 第一种方式是使用 new 关键字实例化一个 Task，并通过调用 Start 方法启动任务。
- 第二种方式是使用 Task.Factory.StartNew 方法创建并启动一个任务，返回一个 Task<string> 对象。
- 第三种方式是使用 Task.Run 方法将任务放进线程池队列中，并返回一个 Task<string> 对象。
- 三种方式中，都是通过 Func<string> 方法，传入任务需要执行的委托，并返回字符串类型。
- 每个任务在启动后，会输出自己的线程 ID，并返回一个字符串类型的结果。
- 在所有任务执行前，主线程会先输出“执行主线程！”这句话。
- 最后通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
执行主线程！
hello, task1的ID为** (随机数字)
hello, task2的ID为** (随机数字)
hello, task3的ID为** (随机数字)
```
执行结果中，“执行主线程！”这句话先输出，然后三个任务输出各自的线程 ID 和一个“hello, xxx的ID为xxx”的字符串。三个任务可以在同一时间内并发执行，

所以输出结果的顺序不一定是固定的。每个任务的输出结果都被存放在了 Task 的 Result 属性中，可以通过 task.Result 拿到输出的结果。


注意task.Resut获取结果时会阻塞线程，即如果task没有执行完成，会等待task执行完成获取到Result，然后再执行后边的代码。

上边的所有栗子中Task的执行都是异步的，不会阻塞主线程。有些场景下我们想让Task同步执行怎么办呢？Task提供了  task.RunSynchronously()用于同步执行Task任务，代码如下：

```csharp
static void Main(string[] args)
{
    Task task = new Task(() =>
    {
        Thread.Sleep(100);
        Console.WriteLine("执行Task结束!");
    });
    //同步执行，task会阻塞主线程
    task.RunSynchronously();
    Console.WriteLine("执行主线程结束！");
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了使用 Task.RunSynchronously 方法同步执行任务的方式。
- 使用 new 关键字实例化一个 Task，并通过传入的委托指定任务需要执行的代码，即在该任务中暂停 100 毫秒，然后输出一句话。
- 使用 task.RunSynchronously() 方法同步执行任务，这会使主线程在执行任务时被阻塞，直到任务执行完毕才会继续执行主线程。
- 在任务执行完成后，会输出一句话表示任务结束。
- 最后通过 Console.WriteLine 输出一句话表示主线程结束，并通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
执行Task结束!
执行主线程结束！
```
执行结果中，任务先执行完毕并输出“执行Task结束!”这句话，在任务执行完成后，主线程才继续执行并输出“执行主线程结束！”这句话。因为使用了同步执行任务

的方式，所以主线程会被阻塞，等待任务执行完成后才会继续执行。

## Task的阻塞方法(Wait/WaitAll/WaitAny)

###  Thread阻塞线程的方法

　　使用Thread时，我们知道用thread.Join()方法即可阻塞主线程。看一个例子：

```csharp
static void Main(string[] args)
{
    Thread th1 = new Thread(() => {
        Thread.Sleep(500);
        Console.WriteLine("线程1执行完毕！");
    });
    th1.Start();
    Thread th2 = new Thread(() => {
        Thread.Sleep(1000);
        Console.WriteLine("线程2执行完毕！");
    });
    th2.Start();
    //阻塞主线程
    th1.Join();
    th2.Join();
    Console.WriteLine("主线程执行完毕！");
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了使用 Thread 类创建和启动线程的方式，通过创建两个线程：th1 和 th2。
- 创建 th1 线程，在该线程中暂停 500 毫秒，然后输出一句话表示线程执行完毕。
- 使用 th1.Start() 方法启动 th1 线程。
- 创建 th2 线程，在该线程中暂停 1000 毫秒，然后输出一句话表示线程执行完毕。
- 使用 th2.Start() 方法启动 th2 线程。
- 使用 th1.Join() 方法将主线程阻塞，等待 th1 线程执行完成后再继续执行主线程。
- 使用 th2.Join() 方法将主线程阻塞，等待 th2 线程执行完成后再继续执行主线程。
- 在两个线程执行完成后，主线程输出一句话表示自己执行完毕。
- 最后通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
线程1执行完毕！
线程2执行完毕！
主线程执行完毕！
```
执行结果中，线程1和线程2都分别输出自己执行完毕的消息，之后主线程输出自己执行完毕的消息。由于两个线程是并发执行的，所以输出结果的顺序不一定是固定的。

主线程使用 Join 方法阻塞自己，等待两个线程执行完成后再执行，保证了两个线程执行的先后顺序。


如果注释掉两个Join，执行结果是：先打印【主线程执行完毕】，而添加两个Join方法后执行结果，实现了线程阻塞

***

### Task的Wait/WaitAny/WaitAll方法

 　　Thread的Join方法可以阻塞调用线程，但是有一些弊端：①如果我们要实现很多线程的阻塞时，每个线程都要调用一次Join方法；②如果我们想让所有的线程执行完毕

(或者任一线程执行完毕)时，立即解除阻塞，使用Join方法不容易实现。Task提供了  Wait/WaitAny/WaitAll  方法，可以更方便地控制线程阻塞。

  task.Wait()  表示等待task执行完毕，功能类似于thead.Join()；  Task.WaitAll(Task[] tasks)  表示只有所有的task都执行完成了再解除阻塞；  

Task.WaitAny(Task[] tasks) 表示只要有一个task执行完毕就解除阻塞，看一个栗子： 

```csharp
static void Main(string[] args)
{
    Task task1 = new Task(() => {
        Thread.Sleep(500);
        Console.WriteLine("线程1执行完毕！");
    });
    task1.Start();
    Task task2 = new Task(() => {
        Thread.Sleep(1000);
        Console.WriteLine("线程2执行完毕！");
    });
    task2.Start();
    //阻塞主线程。task1,task2都执行完毕再执行主线程
　　//执行【task1.Wait();task2.Wait();】可以实现相同功能
    Task.WaitAll(new Task[]{ task1,task2});
    Console.WriteLine("主线程执行完毕！");
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了使用 Task 类创建和启动任务的方式，通过创建两个任务：task1 和 task2。
- 创建 task1 任务，在该任务中暂停 500 毫秒，然后输出一句话表示线程执行完毕。
- 使用 task1.Start() 方法启动 task1 任务。
- 创建 task2 任务，在该任务中暂停 1000 毫秒，然后输出一句话表示线程执行完毕。
- 使用 task2.Start() 方法启动 task2 任务。
- 使用 Task.WaitAll 方法将主线程阻塞，等待所有任务执行完成后再继续执行主线程。Task.WaitAll 方法接收一个任务数组作为参数，在所有任务执行完成后才会继续执行主线程。
- 在所有任务执行完成后，主线程输出一句话表示自己执行完毕。
- 最后通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
线程1执行完毕！
线程2执行完毕！
主线程执行完毕！
```
执行结果中，线程1和线程2都分别输出自己执行完毕的消息，之后主线程输出自己执行完毕的消息。由于两个任务是并发执行的，所以输出结果的顺序不一定是固定的。主线程使用 Task.WaitAll 方法阻塞自己，等待所有任务执行完成后再执行，保证了两个任务执行的先后顺序。

_如果将栗子中的WaitAll换成WaitAny，那么任一task执行完毕就会解除线程阻塞，执行结果是：先打印【线程1执行完毕】，然后打印【主线程执行完毕】，最后打印【线程2执行完毕】_

***
### Task的延续操作(WhenAny/WhenAll/ContinueWith)

　　上边的Wait/WaitAny/WaitAll方法返回值为void，这些方法单纯的实现阻塞线程。我们现在想让所有task执行完毕(或者任一task执行完毕)后，开始执行后续操作，

怎么实现呢？这时就可以用到WhenAny/WhenAll方法了，这些方法执行完成返回一个task实例。  task.WhenAll(Task[] tasks)  表示所有的task都执行完毕后再去执行

后续的操作， task.WhenAny(Task[] tasks)  表示任一task执行完毕后就开始执行后续操作。看一个栗子：

```csharp
static void Main(string[] args)
{
    Task task1 = new Task(() => {
        Thread.Sleep(500);
        Console.WriteLine("线程1执行完毕！");
    });
    task1.Start();
    Task task2 = new Task(() => {
        Thread.Sleep(1000);
        Console.WriteLine("线程2执行完毕！");
    });
    task2.Start();
    //task1，task2执行完了后执行后续操作
    Task.WhenAll(task1, task2).ContinueWith((t) => {
        Thread.Sleep(100);
        Console.WriteLine("执行后续操作完毕！");
    });

    Console.WriteLine("主线程执行完毕！");
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了使用 Task 类创建和启动任务的方式，通过创建两个任务：task1 和 task2。
- 创建 task1 任务，在该任务中暂停 500 毫秒，然后输出一句话表示线程执行完毕。
- 使用 task1.Start() 方法启动 task1 任务。
- 创建 task2 任务，在该任务中暂停 1000 毫秒，然后输出一句话表示线程执行完毕。
- 使用 task2.Start() 方法启动 task2 任务。
- 使用 Task.WhenAll 方法指定在所有任务执行完成之后执行后续操作。Task.WhenAll 方法接收一组任务作为参数，并返回一个新的任务，该任务在所有输入任务执行完成后才会执行。
- 使用 ContinueWith 方法在后续操作任务中添加具体的代码逻辑。在这个例子中，后续操作任务会暂停 100 毫秒，然后输出一句话表示后续操作执行完毕。
- 在任务创建后，继续执行主线程的代码，输出一句话表示主线程执行完毕。
- 最后通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
主线程执行完毕！
线程1执行完毕！
线程2执行完毕！
执行后续操作完毕！
```
执行结果中，主线程先输出自己执行完毕的消息，然后线程1和线程2分别输出自己执行完毕的消息。最后输出一句话表示后续操作执行完毕。由于任务是并发执行的，输出结果的顺序可能会有所差异。任务完成后，执行后续操作任务中的代码。


　执行结果如下，我们看到WhenAll/WhenAny方法不会阻塞主线程，当使用WhenAll方法时所有的task都执行完毕才会执行后续操作；如果把栗子中的WhenAll替换成WhenAny，

则只要有一个线程执行完毕就会开始执行后续操作，这里不再演示。

***

 　　上边的栗子也可以通过 Task.Factory.ContinueWhenAll(Task[] tasks, Action continuationAction)  和 Task.Factory.ContinueWhenAny(Task[] tasks, 

Action continuationAction) 来实现 ，修改上边栗子代码如下，执行结果不变。

```csharp
static void Main(string[] args)
{
    Task task1 = new Task(() => {
        Thread.Sleep(500);
        Console.WriteLine("线程1执行完毕！");
    });
    task1.Start();
    Task task2 = new Task(() => {
        Thread.Sleep(1000);
        Console.WriteLine("线程2执行完毕！");
    });
    task2.Start();
    //通过TaskFactroy实现
    Task.Factory.ContinueWhenAll(new Task[] { task1, task2 }, (t) =>
    {
        Thread.Sleep(100);
        Console.WriteLine("执行后续操作");
    });

    Console.WriteLine("主线程执行完毕！");
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，展示了使用 Task 类创建和启动任务的方式，通过创建两个任务：task1 和 task2。
- 创建 task1 任务，在该任务中暂停 500 毫秒，然后输出一句话表示线程执行完毕。
- 使用 task1.Start() 方法启动 task1 任务。
- 创建 task2 任务，在该任务中暂停 1000 毫秒，然后输出一句话表示线程执行完毕。
- 使用 task2.Start() 方法启动 task2 任务。
- 使用 Task.Factory.ContinueWhenAll 方法在所有任务执行完毕后，执行后续操作。该方法接收任务数组和后续操作的方法作为参数。
- 后续操作方法中，暂停 100 毫秒，然后输出一句话表示后续操作执行完毕。
- 在任务创建之后，继续执行主线程的代码，输出一句话表示主线程执行完毕。
- 最后通过 Console.ReadKey() 暂停主线程，等待用户输入任意字符，结束程序。

输出结果：
```
主线程执行完毕！
线程1执行完毕！
线程2执行完毕！
执行后续操作
```
执行结果中，主线程先输出自己执行完毕的消息，然后线程1和线程2分别输出自己执行完毕的消息。最后输出一句话表示后续操作执行完毕。由于任务是并发执行的，输出结果的顺序可能会有所差异。任务完成后，执行后续操作。通过使用 Task.Factory.ContinueWhenAll 方法，让代码更加简洁，不需要使用额外的中间变量来实现。

***
## Task的任务取消(CancellationTokenSource)

### Thread取消任务执行

　　在Task前我们执行任务采用的是Thread,Thread怎么取消任务呢？一般流程是：设置一个变量来控制任务是否停止，如设置一个变量isStop，然后线程轮询查看isStop，

如果isStop为true就停止，代码如下：

```csharp
static void Main(string[] args)
{
    bool isStop = false;
    int index = 0;
    //开启一个线程执行任务
    Thread th1 = new Thread(() =>
      {
          while (!isStop)
          {
              Thread.Sleep(1000);
              Console.WriteLine($"第{++index}次执行，线程运行中...");
          }
      });
    th1.Start();
    //五秒后取消任务执行
    Thread.Sleep(5000);
    isStop = true;
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，创建了一个布尔变量 isStop 和一个整数变量 index。isStop 用于控制任务的执行，index 记录执行次数。
- 使用 Thread 类创建一个线程 th1，并在其内部创建了一个无限循环，每次循环暂停 1000 毫秒后，输出一句话，表示线程正在运行中。
- 使用 th1.Start() 方法启动线程。
- 调用 Threa.Sleep() 方法，暂停主线程的执行，等待 5 秒钟。
- 在 5 秒后，将 isStop 设置为 true，让任务终止执行。
- 当程序接收到用户输入后结束程序。

输出结果：
```
第1次执行，线程运行中...
第2次执行，线程运行中...
第3次执行，线程运行中...
第4次执行，线程运行中...
第5次执行，线程运行中...
```
按照程序设计，主线程等待 5 秒钟后将 isStop 设置为 true，线程 th1 根据 isStop 的变化，结束自己的执行。在 5 秒的时间内，线程 th1 输出了5次执行的语句。根据程序的设计，该程序可以使用 CancellationToken 和 CancellationTokenSource 来实现更加灵活的任务取消操作。最好的方式是使用 Task 和 CancellationTokenSource 来实现异步执行和取消操作。

***
### Task取消任务执行

　　Task中有一个专门的类 CancellationTokenSource  来取消任务执行，还是使用上边的例子，我们修改代码如下，程序运行的效果不变。

```csharp
static void Main(string[] args)
{
    CancellationTokenSource source = new CancellationTokenSource();
    int index = 0;
    //开启一个task执行任务
    Task task1 = new Task(() =>
      {
          while (!source.IsCancellationRequested)
          {
              Thread.Sleep(1000);
              Console.WriteLine($"第{++index}次执行，线程运行中...");
          }
      });
    task1.Start();
    //五秒后取消任务执行
    Thread.Sleep(5000);
    //source.Cancel()方法请求取消任务，IsCancellationRequested会变成true
    source.Cancel();
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，创建一个 CancellationTokenSource 对象 source 和一个整数变量 index。source 用于控制任务的取消，index 记录执行次数。
- 使用 Task 类创建一个任务 task1，并在其内部创建了一个无限循环，每次循环暂停 1000 毫秒后，输出一句话，表示线程正在运行中。
- 使用 task1.Start() 方法启动任务。
- 调用 Threa.Sleep() 方法，暂停主线程的执行，等待 5 秒钟。
- 在 5 秒后，调用 source.Cancel() 方法请求取消任务执行。
- 当程序接收到用户输入后结束程序。

输出结果：
```
第1次执行，线程运行中...
第2次执行，线程运行中...
第3次执行，线程运行中...
第4次执行，线程运行中...
```
从输出结果中可以看到，任务执行了4次，然后被取消了。在取消任务时，可通过 CancellationToken 来传递取消信号，当取消请求被响应时，相应的任务将抛出 OperationCanceledException 异常。使用 CancellationToken 的主要目的是提高应用程序的可靠性和响应速度。

　　 CancellationTokenSource的功能不仅仅是取消任务执行，我们可以使用  source.CancelAfter(5000)  实现5秒后自动取消任务，也可以通过 

 source.Token.Register(Action action)  注册取消任务触发的回调函数，即任务被取消时注册的action会被执行。 看一个栗子：

```csharp
static void Main(string[] args)
{
    CancellationTokenSource source = new CancellationTokenSource();
    //注册任务取消的事件
    source.Token.Register(() =>
    {
        Console.WriteLine("任务被取消后执行xx操作！");
    });

    int index = 0;
    //开启一个task执行任务
    Task task1 = new Task(() =>
      {
          while (!source.IsCancellationRequested)
          {
              Thread.Sleep(1000);
              Console.WriteLine($"第{++index}次执行，线程运行中...");
          }
      });
    task1.Start();
    //延时取消，效果等同于Thread.Sleep(5000);source.Cancel();
    source.CancelAfter(5000);
    Console.ReadKey();
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，创建一个 CancellationTokenSource 对象 source 和一个整数变量 index。source 用于控制任务的取消，index 记录执行次数。
- 使用 source.Token.Register 方法注册任务取消的事件，当任务被取消后，将触发该事件。
- 使用 Task 类创建一个任务 task1，并在其内部创建了一个无限循环，每次循环暂停 1000 毫秒后，输出一句话，表示线程正在运行中。
- 使用 task1.Start() 方法启动任务。
- 调用 source.CancelAfter(5000) 方法，在 5 秒钟后请求取消任务执行。
- 当程序接收到用户输入后结束程序。

输出结果：
```
第1次执行，线程运行中...
第2次执行，线程运行中...
第3次执行，线程运行中...
第4次执行，线程运行中...
任务被取消后执行xx操作！
```
从输出结果可以看到，在 5 秒钟后，任务被取消了，并输出任务取消后的操作信息。通过使用 CancellationToken 和 CancellationTokenSource，可以更加灵活地控制任务的取消，例如在任务取消后，进行一些资源清理、关闭程序等后续操作。

***
执行结果如下，第5次执行在取消回调后打印，这是因为，执行取消的时候第5次任务已经通过了while()判断，任务已经执行中了。

 最后看上一篇跨线程的栗子，点击按钮启动一个任务，给tetxtbox赋值，我们把Thread改成Task，代码如下：

```csharp
public partial class Form1 : Form
{
    public Form1()
    {
        InitializeComponent();
    }

    private void mySetValueBtn_Click(object sender, EventArgs e)
    {
        //Task.Run 方法创建一个任务，在后台执行代表重复性的操作。在该任务中，创建了一个 Action 委托，将 i 转换成字符串并赋值给 myTxtbox 文本框。
        Task.Run(() =>
        {
            Action<int> setValue = (i) => { myTxtbox.Text = i.ToString(); };
            for (int i = 0; i < 1000000; i++)
            {
                //使用 myTxtbox.Invoke 方法在 UI 线程上执行 Action 委托，更新 myTxtbox 的值。
                myTxtbox.Invoke(setValue,i);
            }
        });
    }
}
```

代码解析：
- 声明一个名为 Form1 的窗体，继承了 Windows.Forms 库的 Form 类。
- 窗体类有一个类构造器，用于对窗体进行初始化操作。
- 窗体类还有一个 mySetValueBtn_Click 方法，表示单击 mySetValueBtn 按钮时执行。
- mySetValueBtn_Click 方法使用 Task.Run 方法创建一个任务，在后台执行代表重复性的操作。在该任务中，创建了一个 Action<int> 委托，将 i 转换成字符串并赋值给 myTxtbox 文本框。
- 然后在创建的 for 循环中，通过 myTxtbox.Invoke 方法在 UI 线程上执行该委托，更新 myTxtbox 的值。

输出结果：
没有具体的输出结果，当单击 mySetValueBtn 按钮后，程序将会在后台异步更新 myTxtbox 的值，不会阻塞主线程，从而提高应用程序的性能和响应速度。

***
运行界面如下，赋值的task不会阻塞UI线程：

![6014](https://img-blog.csdnimg.cn/img_convert/d6660701f948ddd2be3787ec79e131e3.png)

## 异步方法(async/await)

　　在C#5.0中出现的 async和await ，让异步编程变得更简单。我们看一个获取文件内容的栗子：

```csharp
class Program
{
    static void Main(string[] args)
    {
        //调用异步读取文件内容的方法，并使用 Result 属性等待任务完成并获取异步读取的结果。
        string content = GetContentAsync(Environment.CurrentDirectory + @"/test.txt").Result;
        //调用同步方法
        //string content = GetContent(Environment.CurrentDirectory + @"/test.txt");
        Console.WriteLine(content);
        Console.ReadKey();
    }

    //异步读取文件内容
    async static Task<string> GetContentAsync(string filename)
    {
        //使用 FileStream 打开文件，并读取出内容
        FileStream fs = new FileStream(filename, FileMode.Open);
        var bytes = new byte[fs.Length];
        //使用 ReadAync 方法异步读取文件内容，不会阻塞线程，并返回读取内容的长度
        Console.WriteLine("开始读取文件");
        int len = await fs.ReadAsync(bytes, 0, bytes.Length);
        //将读取出的字节数组转换成字符串
        string result = Encoding.UTF8.GetString(bytes);
        //返回文件内容
        return result;
    }

    //同步读取文件内容
    static string GetContent(string filename)
    {
        //使用 FileStream 打开文件，并读取出内容
        FileStream fs = new FileStream(filename, FileMode.Open);
        var bytes = new byte[fs.Length];
        //使用 Read 方法同步读取文件内容，会阻塞线程，并返回读取内容的长度
        int len = fs.Read(bytes, 0, bytes.Length);
        //将读取出的字节数组转换成字符串
        string result = Encoding.UTF8.GetString(bytes);
        //返回文件内容
        return result;
    }
}
```

代码解析：
- Main 方法是主程序入口。
- 在 Main 方法中，通过异步方法 GetContentAsync 读取文件内容，并将读取的结果赋值给变量 content。
- 调用同步方法 GetContent 的方法并注释掉，实现同样的功能。
- 调用 Console.WriteLine 方法输出 content 的值。
- 调用 Console.ReadKey 方法，等待用户输入，以便可以查看控制台输出。
- GetContentAsync 中使用 FileStream 打开文件，并读取出内容。然后使用 ReadAsync 方法异步读取内容，不会阻塞线程，并把读取的内容长度返回。将读取出的字节数组转换成字符串，并返回文件内容。
- GetContent 中使用 FileStream 打开文件，并读取出内容。然后使用 Read 方法同步读取文件内容，会阻塞线程，并把读取的内容长度返回。将读取出的字节数组转换成字符串，并返回文件内容。

输出结果：
```csharp
开始读取文件
测试内容
```
从输出结果可以看出，使用异步方法可以非阻塞的读取文件，提高了程序的性能和响应速度。

test.txt内容是【hello world！】

***
　　上边的栗子也写出了同步读取的方式，将main函数中的注释去掉即可同步读取文件内容。我们可以看到异步读取代码和同步读取代码基本一致。async/await让异步编码 变得更简单，

我们可以像写同步代码一样去写异步代码。注意一个小问题：异步方法中方法签名返回值为Task<T>，代码中的返回值为T。上边栗子中GetContentAsync的签名返回值为Task<string>，

而代码中返回值为string。牢记这一细节对我们分析异步代码很有帮助。

### 　　异步方法签名的返回值有以下三种：

* 　　　　① Task<T>：如果调用方法想通过调用异步方法获取一个T类型的返回值，那么签名必须为Task<TResult>；

* 　　　　② Task:如果调用方法不想通过异步方法获取一个值，仅仅想追踪异步方法的执行状态，那么我们可以设置异步方法签名的返回值为Task;

* 　　　　③ void:如果调用方法仅仅只是调用一下异步方法，不和异步方法做其他交互，我们可以设置异步方法签名的返回值为void，这种形式也叫做“调用并忘记”。

**　　小结：**到这里Task，async/await的简单使用已经基本结束了，一些高级特性等到工作遇到了再去研究。通过上边的介绍，我们知道async/await是基于Task的，

而Task是对ThreadPool的封装改进，主要是为了更有效的控制线程池中的线程(ThreadPool中的线程，我们很难通过代码控制其执行顺序，任务延续和取消等等)；

ThreadPool基于Thread的，主要目的是减少Thread创建数量和管理Thread的成本。

async/await Task是C#中更先进的，也是微软大力推广的特性，我们在开发中可以尝试使用Task来替代Thread/ThreadPool，处理本地IO和网络IO任务是尽量

使用async/await来提高任务执行效率。