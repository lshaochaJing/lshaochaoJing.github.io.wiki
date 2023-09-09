# C#多线程编程中的锁系统（四）：自旋锁

：基础

内核锁：基于内核对象构造的锁机制，就是通常说的内核构造模式。[用户模式构造和内核模式构造](https://www.jb51.net/article/63819.htm)

           优点：cpu利用最大化。它发现资源被锁住，请求就排队等候。线程切换到别处干活，直到接受到可用信号，线程再切回来继续处理请求。

           缺点：托管代码->用户模式代码->内核代码损耗、线程上下文切换损耗。

                   在锁的时间比较短时，系统频繁忙于休眠、切换，是个很大的性能损耗。

自旋锁：原子操作+自循环。通常说的用户构造模式。  线程不休眠，一直循环尝试对资源访问，直到可用。

           优点：完美解决内核锁的缺点。

           缺点：长时间一直循环会导致cpu的白白浪费，高并发竞争下、CPU的消耗特别严重。

混合锁：内核锁+自旋锁。 混合锁是先自旋锁一段时间或自旋多少次，再转成内核锁。

           优点：内核锁和自旋锁的折中方案，利用前二者优点，避免出现极端情况（自旋时间过长，内核锁时间过短）。

           缺点： 自旋多少时间、自旋多少次，这些策略很难把控。

           ps：操作系统或net框架，这块算法策略做的已经非常优了，有些API函数也提供了时间及次数可配置项，让开发者根据需求自行判断。

 

二:自旋锁示例

来看下我们自己简单实现的自旋锁：

以下是每段代码的注释：

```csharp
int signal = 0;
// 定义一个整型变量 signal，用作锁的标识。

var li = new List<int>();
// 创建一个整型列表 li，用于存储结果。

Parallel.For(0, 1000 * 10000, r =>
{
    while (Interlocked.Exchange(ref signal, 1) != 0)
    {
        // 加自旋锁，使用 Interlocked.Exchange 方法交换 signal 的值为 1，直到成功获取锁为止（signal 的初始值为 0）。
        // 在这里使用空循环等待获取锁。

        // 黑魔法（假设是一段复杂的处理逻辑）
        // 省略黑魔法的具体内容...
    }

    li.Add(r);  // 将数据 r 添加到列表 li 中。

    Interlocked.Exchange(ref signal, 0);
    // 释放锁，将 signal 的值重新设置为 0，允许其他线程获取锁。
});

Console.WriteLine(li.Count);
// 输出列表 li 的元素个数。

// 输出结果：10000000
```

总结：以上代码使用 Parallel.For 方法启动多个并行线程，在每个线程中执行循环。通过自旋锁（spin lock）机制实现了对临界区的互斥访问，确保每次只有一个线程可以进行列表 li 的添加操作。最终输出列表 li 的元素个数（10000000），即循环的执行次数。这段代码演示了并行计算的应用，并且通过自旋锁实现了对共享资源的线程安全访问。

上面就是自旋锁：Interlocked.Exchange+while

1：定义signal  0可用，1不可用。

2：Parallel模拟并发竞争，原子更改signal状态。 后续线程自旋访问signal，是否可用。

3：A线程使用完后，更改signal为0。 剩余线程竞争访问资源，B线程胜利后，更改signal为1，失败线程继续自旋，直到可用。

三：SpinLock

SpinLock是net4.0后系统帮我们实现的自旋锁，内部做了优化。

简单看下实例：

以下是每段代码的注释：

```csharp
var li = new List<int>();
// 创建一个整型列表 li，用于存储结果。

var sl = new SpinLock();
// 创建一个自旋锁（SpinLock）实例 sl，用于保护临界区。

Parallel.For(0, 1000 * 10000, r =>
{
    bool gotLock = false;     //释放成功
    // 定义一个布尔变量 gotLock，用于标识是否成功获取到锁，并初始化为 false。

    sl.Enter(ref gotLock);
    // 进入自旋锁，如果获取锁成功，则将 gotLock 设置为 true（通过引用传递）。

    li.Add(r);
    // 将数据 r 添加到列表 li 中。

    if (gotLock) sl.Exit();
    // 如果成功获取到锁，则释放自旋锁。
});

Console.WriteLine(li.Count);
// 输出列表 li 的元素个数。

// 输出结果：10000000
```

总结：以上代码使用 Parallel.For 方法启动多个并行线程，在每个线程中执行循环。通过 SpinLock 类实现了对临界区的互斥访问。使用 bool 变量 gotLock 标识是否成功获取到自旋锁。在进入临界区之前，调用 Enter 方法获取锁；在离开临界区之后，根据 gotLock 的值决定是否调用 Exit 方法释放锁。最终输出列表 li 的元素个数（10000000），即循环的执行次数。这段代码演示了使用自旋锁实现线程安全的并行计算，并且通过自旋来等待获取锁的过程。
***

***
四：继续SpinLock

new SpinLock(false)   这个构造函数主要用来帮我们检查死锁用，true是开启。

开启状态下，如果发生死锁会直接抛异常的。

贴了一部分源码(已折叠)，我们来看下：

// 当前代码是一个使用 SpinLock 实现的锁机制，用于线程同步和互斥操作。

// Enter 方法用于获取锁，并且支持超时设置。下面是代码实现及注释：

using System.Diagnostics.Contracts;
using System.Threading;
using System;

public void Enter(ref bool lockTaken)
{
    if (lockTaken)
    {
        lockTaken = false;
        throw new System.ArgumentException(Environment.GetResourceString("SpinLock_TryReliableEnter_ArgumentException"));
    }

    // Fast path to acquire the lock if the lock is released
    // If the thread tracking enabled set the new owner to the current thread id
    // Id not, set the anonymous bit lock
    // 获取锁的快速路径，如果锁已释放，则直接获取
    // 如果启用了线程跟踪，则将新的拥有者设置为当前线程的ID
    // 如果没有启用，则设置为匿名的位锁
    int observedOwner = m_owner;
    int newOwner = 0;
    bool threadTrackingEnabled = (m_owner & LOCK_ID_DISABLE_MASK) == 0;
    if (threadTrackingEnabled)
    {
        if (observedOwner == LOCK_UNOWNED)
            newOwner = Thread.CurrentThread.ManagedThreadId;
    }
    else if ((observedOwner & LOCK_ANONYMOUS_OWNED) == LOCK_UNOWNED)
    {
        newOwner = observedOwner | LOCK_ANONYMOUS_OWNED; // set the lock bit
    }
    if (newOwner != 0)
    {
#if !FEATURE_CORECLR
        Thread.BeginCriticalRegion();
#endif

#if PFX_LEGACY_3_5
if (Interlocked.CompareExchange(ref m_owner, newOwner, observedOwner) == observedOwner)
{
lockTaken = true;
return;
}
#else
        if (Interlocked.CompareExchange(ref m_owner, newOwner, observedOwner, ref lockTaken) == observedOwner)
        {
            // Fast path succeeded
            return;
        }
#endif
#if !FEATURE_CORECLR
        Thread.EndCriticalRegion();
#endif
    }

    //Fast path failed, try slow path
    ContinueTryEnter(Timeout.Infinite, ref lockTaken);
}

// ContinueTryEnter 方法是 Enter 方法的一部分，用于在获取锁失败时执行的慢速路径。
// 它包含了自旋、休眠等策略尝试获取锁，下面是代码实现及注释：

private void ContinueTryEnter(int millisecondsTimeout, ref bool lockTaken)
{
    long startTicks = 0;
    if (millisecondsTimeout != Timeout.Infinite && millisecondsTimeout != 0)
    {
        startTicks = DateTime.UtcNow.Ticks;
    }

    if (IsThreadOwnerTrackingEnabled)
    {
        // Slow path for enabled thread tracking mode
        // 启用了线程跟踪模式的慢速路径
        ContinueTryEnterWithThreadTracking(millisecondsTimeout, startTicks, ref lockTaken);
        return;
    }

    // then thread tracking is disabled
    // In this case there are three ways to acquire the lock
    // 1- the first way the thread either tries to get the lock if it's free or updates the waiters, if the turn >= the processors count then go to 3 else go to 2
    // 2- In this step the waiter threads spins and tries to acquire the lock, the number of spin iterations and spin count is dependent on the thread turn
    // the late the thread arrives the more it spins and less frequent it check the lock availability
    // Also the spins count is increased each iteration
    // If the spins iterations finished and failed to acquire the lock, go to step 3
    // 3- This is the yielding step, there are two ways of yielding Thread.Yield and Sleep(1)
    // If the timeout is expired in after step 1, we need to decrement the waiters count before returning

    int observedOwner;

    //***Step 1, take the lock or update the waiters
    // 第1步，获取锁或更新等待者

    SpinWait spinner = new SpinWait();
    while (true)
    {
        observedOwner = m_owner;
        if ((observedOwner & LOCK_ANONYMOUS_OWNED) == LOCK_UNOWNED)
        {
#if !FEATURE_CORECLR
            Thread.BeginCriticalRegion();
#endif

#if PFX_LEGACY_3_5
if (Interlocked.CompareExchange(ref m_owner, observedOwner | 1, observedOwner) == observedOwner)
{
lockTaken = true;
return;
}
#else
            if (Interlocked.CompareExchange(ref m_owner, observedOwner | 1, observedOwner, ref lockTaken) == observedOwner)
            {
                return;
            }
#endif

#if !FEATURE_CORECLR
            Thread.EndCriticalRegion();
#endif
        }
        else if ((observedOwner & WAITERS_MASK) == MAXIMUM_WAITERS || Interlocked.CompareExchange(ref m_owner, observedOwner + 2, observedOwner) == observedOwner)
            break;

        spinner.SpinOnce();
    }

    if (millisecondsTimeout == 0 ||
    (millisecondsTimeout != Timeout.Infinite &&
    TimeoutExpired(startTicks, millisecondsTimeout)))
    {
        DecrementWaiters();
        return;
    }

    //***Step 2. Spinning
    // 第2步，自旋

    int turn = ((observedOwner + 2) & WAITERS_MASK) / 2;
    int processorCount = PlatformHelper.ProcessorCount;
    if (turn < processorCount)
    {
        int processFactor = 1;
        for (int i = 1; i <= turn * SPINNING_FACTOR; i++)
        {
            Thread.SpinWait((turn + i) * SPINNING_FACTOR * processFactor);
            if (processFactor < processorCount)
                processFactor++;
            observedOwner = m_owner;
            if ((observedOwner & LOCK_ANONYMOUS_OWNED) == LOCK_UNOWNED)
            {
#if !FEATURE_CORECLR
                Thread.BeginCriticalRegion();
#endif

                int newOwner = (observedOwner & WAITERS_MASK) == 0 ?
                observedOwner | 1
                : (observedOwner - 2) | 1;
                Contract.Assert((newOwner & WAITERS_MASK) >= 0);
#if PFX_LEGACY_3_5
if (Interlocked.CompareExchange(ref m_owner, newOwner, observedOwner) == observedOwner)
{
lockTaken = true;
return;
}
#else
                if (Interlocked.CompareExchange(ref m_owner, newOwner, observedOwner, ref lockTaken) == observedOwner)
                {
                    return;
                }
#endif

#if !FEATURE_CORECLR
                Thread.EndCriticalRegion();
#endif
            }
        }
    }

    if (millisecondsTimeout != Timeout.Infinite && TimeoutExpired(startTicks, millisecondsTimeout))
    {
        DecrementWaiters();
        return;
    }

    //*** Step 3, Yielding
    // 第3步，让出 CPU

    int yieldsoFar = 0;
    while (true)
    {
        observedOwner = m_owner;
        if ((observedOwner & LOCK_ANONYMOUS_OWNED) == LOCK_UNOWNED)
        {
#if !FEATURE_CORECLR
            Thread.BeginCriticalRegion();
#endif
            int newOwner = (observedOwner & WAITERS_MASK) == 0 ?
            observedOwner | 1
            : (observedOwner - 2) | 1;
            Contract.Assert((newOwner & WAITERS_MASK) >= 0);
#if PFX_LEGACY_3_5
if (Interlocked.CompareExchange(ref m_owner, newOwner, observedOwner) == observedOwner)
{
lockTaken = true;
return;
}
#else
            if (Interlocked.CompareExchange(ref m_owner, newOwner, observedOwner, ref lockTaken) == observedOwner)
            {
                return;
            }
#endif

#if !FEATURE_CORECLR
            Thread.EndCriticalRegion();
#endif
        }

        if (yieldsoFar % SLEEP_ONE_FREQUENCY == 0)
        {
            Thread.Sleep(1);
        }
        else if (yieldsoFar % SLEEP_ZERO_FREQUENCY == 0)
        {
            Thread.Sleep(0);
        }
        else
        {
#if PFX_LEGACY_3_5
Platform.Yield();
#else
            Thread.Yield();
#endif
        }

        if (yieldsoFar % TIMEOUT_CHECK_FREQUENCY == 0)
        {
            if (millisecondsTimeout != Timeout.Infinite && TimeoutExpired(startTicks, millisecondsTimeout))
            {
                DecrementWaiters();
                return;
            }
        }

        yieldsoFar++;
    }
}

/// <summary>
/// Decrements the waiters, in case of the timeout is expired
/// </summary>


从代码中发现SpinLock并不是我们简单的实现那样一直自旋，其内部做了很多优化。 

1：内部使用了Interlocked.CompareExchange保持原子操作， m_owner 0可用，1不可用。

2：第一次获得锁失败后，继续调用ContinueTryEnter，ContinueTryEnter有三种获得锁的情况。

3：ContinueTryEnter函数第一种获得锁的方式。 使用了while+SpinWait，后续再讲。

4：第一种方式达到最大等待者数量后，命中走第二种。 继续自旋 turn * 100次。100这个值是处理器核数(4, 8 ,16)下最好的。

5：第二种如果还不能获得锁，走第三种。   这种就有点混合构造的意味了，如下：


以下是对每一段代码的注释：

1、if (yieldsoFar % 40 == 0)
   // 判断当前已经产生的yield数量除以40的余数是否为0
   
2、Thread.Sleep(1);
   // 如果上面的if条件成立，则当前线程暂停1毫秒
   
3、else if (yieldsoFar % 10 == 0)
   // 如果上面的if条件不成立，再次判断当前已经产生的yield数量除以10的余数是否为0
   
4、Thread.Sleep(0);
   // 如果上面的else if条件成立，则当前线程暂停0毫秒
   
5、else
   // 如果上面两个条件都不成立，则执行else语句
   
6、Thread.Yield();
   // 让出控制权，让其他线程有机会执行

这段代码的作用是控制当前线程的执行，让出一部分CPU时间片给其他线程执行，以防止线程饥饿。具体地说，当该线程已经执行了一定量的yield方法时，会根据产生yield的数量进行判断，选择暂停1ms或者0ms，或者直接让出CPU执行权，让其他线程执行。这样可以有效控制线程执行的频率，防止相互之间互相饥饿，提高系统的运行效率和稳定性。

由于以上代码只是具体场景下的一个片段，不能直接运行，因此没有输出结果。

Thread.Sleep(1) ： 终止当前线程，放弃剩下时间片 休眠1毫秒。 退出跟其他线程抢占cpu。当然这个一般会更多，系统无法保证这么细的时间粒度。

Thread.Sleep(0)：  终止当前线程，放弃剩下时间片。  但立马还会跟其他线程抢cpu，能不能抢到跟线程优先级有关。

Thread.Yeild()：       结束当前线程。让出cpu给其他准备好的线程。其他线程ok后或没有准备好的线程，继续执行。 跟优先级无关。

Thread.Yeild()还会返回个bool值，是否让出成功。

从源码中，我们可以学到不少编程技巧。 比如我们也可以使用  自旋+Thread.Yeild()   或 while+Thread.Yeild() 等组合。


### 五：总结

本章谈了自旋锁的基础+楼主的经验。  SpinLock类源码这块，只粗浅理解了下，并没有深究。

测了下SpinLock和自己实现的自旋锁性能对比（并行添加1000w List<int>()），SpinLock是单纯的自旋锁性能2倍以上。

还测了下lock的性能，是系统SpinLock性能的3倍以上。  可见lock内部自旋的效率更高，CLR暂没开源，所以看不到CLR具体实现的代码。




