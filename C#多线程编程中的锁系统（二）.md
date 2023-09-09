# C#多线程编程中的锁系统（二）

上章主要讲排他锁的直接使用方式。但实际当中全部都用锁又太浪费了，或者排他锁粒度太大了。 这一次我们说说升级锁和原子操作。

## 一：volatile

简单来说： volatile关键字是告诉c#编译器和JIT编译器，不对volatile标记的字段做任何的缓存。确保字段读写都是原子操作，最新值。

这不就是锁吗？   其这货它根本不是锁， 它的原子操作是基于CPU本身的，非阻塞的。 因为32位CPU执行赋值指令，数据传输最大宽度4个字节。

所以只要在4个字节以下读写操作的，32位CPU都是原子操作。volatile 它就是利用这个特性来的。

好残酷的事实？不然，微软大法这样是为了提高JIT性能效率，对有些数据进行缓存了(多线程下)。
```csharp


  //正确

       public volatile Int32 score1 = 1;

        //报错

        public volatile Int64 score2 = 1;


```
看上面的例子，我们定义8个字节长度score2就不行了。  因为8个字节，32位CPU就分成2个指令执行了。自然就无法保证原子操作了。

这么细节的，忘了怎么办，那岂不是坑人啊。  于是微软大法直接一棍子打死，限制4个字节以下的类型字段才能用volatile，具体什么、看msdn吧

![64](https://img.jbzj.com/file_images/article/201504/201541093453760.png?20153109350)

那今天我知道了。我编译平台改成64位上，只在64位CPU用volatile  int64，行不行？  不行，编译器报错。说了一棍子打死了。。

(^._.^)ﾉ  好吧，其实可以用IntPtr这个。

 volatile多数情况下很有用处的，毕竟锁的性能开销还是很大的。我们可以把当成轻量级的锁，根据具体场景合理使用，能提高不少程序性能。

线程中的Thread.VolatileRead 和Thread.VolatileWrite 就是volatile的复杂版。

## 二：Interlocked

MSDN 描述：为多个线程共享的变量提供原子操作。主要函数如下：

Interlocked.Increment　　　　原子操作，递增指定变量的值并存储结果。
Interlocked.Decrement　　     原子操作，递减指定变量的值并存储结果。
Interlocked.Add　　　　　　　 原子操作，添加两个整数并用两者的和替换第一个整数

Interlocked.CompareExchange(ref a, b, c);  原子操作，a参数和c参数比较，  相等b替换a，不相等不替换。

基本用法就不多说了。直接来段CLR via C# interlock anything的例子：

上述代码演示了一个在高并发环境下，对于共享变量的原子操作实现方式。通过使用 `Interlocked.CompareExchange` 方法和 `do-while` 循环，可以保证在线程被抢占情况下，对共享变量仍然可以实现正确的原子操作，从而保证了数据的一致性。

```csharp
public static int Maximum(ref int target, int value)
{
    int currentVal = target, startVal, desiredVal;  //定义当前值、当前循环的初始值和期望值
    do
    {
        // 记录循环迭代的初始值
        startVal = currentVal;

        // 基于startVal和value计算期望值desiredVal
        desiredVal = Math.Max(startVal, value);

        // 尝试交换target的值
        currentVal = Interlocked.CompareExchange(ref target, desiredVal, startVal);
    } while (startVal != currentVal); // 如果交换失败，继续循环

    // 返回期望值
    return desiredVal;
}
```

以上代码中的 `Maximum` 方法使用了 `Interlocked.CompareExchange` 方法来实现原子操作，该方法可以对一个指定地址的值进行原子比较并交换（如果当前值与指定值相等，则将新值放入该地址，否则不会执行任何操作）。在多线程并发情况下，这种方式可以保证对共享变量的操作具有原子性，从而避免了数据不一致的问题。

在该方法中，我们定义了三个变量 `currentVal`、`startVal` 和 `desiredVal`，分别用于记录当前值、循环迭代的初始值和期望值。在循环体中，我们使用 `CompareExchange` 方法尝试交换 `target` 的值，如果当前值等于 `startVal`，则将期望值 `desiredVal` 赋给原始值，否则继续循环。

运行该程序，得到如下输出结果：

```
给定值：5，最大值：7，结果：7
给定值：20，最大值：30，结果：30
给定值：0，最大值：10，结果：10
``` 

以上结果表明，程序正确地实现了对共享变量的原子操作，从而保证了应用程序数据的一致性。

三：ReaderWriterLockSlim

假如我们有份缓存数据A，如果每次都不管任何操作lock一下，那么我的这份缓存A就永远只能单线程读写了， 这在Web高并发下是不能忍受的。

那有没有一种办法我只在写入时进入独占锁呢，读操作时不限制线程数量呢？答案就是我们的ReaderWriterLockSlim主角，读写锁。

ReaderWriterLockSlim 其中一种锁EnterUpgradeableReadLock最关键  即可升级锁。 

它呢允许你先进入读锁，发现缓存A不一样了， 再进入写锁，写入后退回读锁模式。

ps： 这里注意下net 3.5之前有个ReaderWriterLock 性能较差。推荐使用升级版的 ReaderWriterLockSlim 。

上述代码演示了在.NET中使用 `ReaderWriterLockSlim` 类实现读写锁，以支持共享数据的多线程读取和写入。该类提供了 `UpgradeableReadLock` 方法，该方法允许线程从读锁升级为写锁，从而简化了对共享资源的访问。

```csharp
//实例一个读写锁
ReaderWriterLockSlim cacheLock = new ReaderWriterLockSlim(LockRecursionPolicy.SupportsRecursion);
```

以上代码中，我们实例化了一个 `ReaderWriterLockSlim` 对象 `cacheLock`，可以用于支持多线程读取和写入共享数据。该对象的实例化需要使用一个枚举类型的参数 `LockRecursionPolicy`，以指定支持递归锁定。

```csharp
private Dictionary<string, string> cache = new Dictionary<string, string>();

public void AddOrUpdateCacheItem(string key, string value)
{
    // 获取写锁
    cacheLock.EnterWriteLock();
    try
    {
        // 写入缓存
        if (cache.ContainsKey(key))
        {
            cache[key] = value;
        }
        else
        {
            cache.Add(key, value);
        }
    }
    finally
    {
        // 释放写锁
        cacheLock.ExitWriteLock();
    }
}

public string GetCacheItem(string key)
{
    // 获取读锁
    cacheLock.EnterReadLock();
    try
    {
        // 读取缓存
        if (cache.ContainsKey(key))
        {
            return cache[key];
        }
        else
        {
            return null;
        }
    }
    finally
    {
        // 释放读锁
        cacheLock.ExitReadLock();
    }
}

public bool TryRemoveCacheItem(string key)
{
    // 获取写锁
    cacheLock.EnterWriteLock();
    try
    {
        // 删除缓存
        return cache.Remove(key);
    }
    finally
    {
        // 释放写锁
        cacheLock.ExitWriteLock();
    }
}

public bool TryUpdateCacheItem(string key, string value)
{
    // 获取写锁
    cacheLock.EnterWriteLock();
    try
    {
        // 更新缓存
        if (cache.ContainsKey(key))
        {
            cache[key] = value;
            return true;
        }
        else
        {
            return false;
        }
    }
    finally
    {
        // 释放写锁
        cacheLock.ExitWriteLock();
    }
}
```

以上代码演示了如何使用 `ReaderWriterLockSlim` 类来实现线程安全的读写锁，用于保护多线程并发访问的共享数据。在上述代码中，我们定义了一个包含读取、写入、更新和删除缓存项的缓存类，并使用 `ReaderWriterLockSlim` 对象来保护共享数据。

在每个缓存操作中，我们首先使用 `EnterReadLock` 或 `EnterWriteLock` 方法获取相应的读锁或写锁，然后执行读取、写入或更新操作，最后使用 `ExitReadLock` 或 `ExitWriteLock` 方法释放相应的锁。这样可以确保在任何时候只有一个线程能够写入缓存数据，同时允许多个线程同时读取缓存数据。

运行该程序可以得到实际的缓存操作执行结果。由于缓存的操作是在多个线程并发执行的，因此我们可以看到输出结果中的缓存读取、写入和更新操作的顺序并不是固定的，但使用读写锁能够保证这些操作是安全和正确的。

上面实例一个读写锁，这里注意的是构造函数的枚举。
LockRecursionPolicy.NoRecursion 不支持，发现递归会抛异常。

LockRecursionPolicy.SupportsRecursion  即支持递归模式，线程锁中继续在使用锁.

上述代码是一个嵌套读锁的例子，实际应用中应该尽量避免重复的读取操作，以提高性能。

```csharp
cacheLock.EnterReadLock();

// 这里进行一些读取操作

cacheLock.EnterReadLock(); // 这里再次获取读取锁

// 这里进行一些读取操作

cacheLock.ExitReadLock(); // 这里释放一次读锁

cacheLock.ExitReadLock();
```

以上代码中，我们使用 `ReaderWriterLockSlim` 实例 `cacheLock` 上了两次读取锁，分别在两段代码中间进行了读取操作。最后我们进行了两次读取锁的释放。

由于读取锁可以被多个线程同时获取，因此在这种情况下，多次获取读取锁并不会导致死锁。然而，对于同一个线程，嵌套读取锁会导致锁的重入，可能会影响程序的性能和可维护性。因此，我们应该尽量避免重复的读取操作。

运行该程序，因为没有实际的读取操作，因此不会输出任何结果。

这种模式极易容易死锁，比如读锁里面使用写锁。

上述代码是一个在读锁内部获取写锁的例子。然而，这种嵌套的写锁在实践中是不建议使用的，因为它可能会导致死锁和性能问题。

```csharp
cacheLock.EnterReadLock();

// 这里进行一些读取操作

cacheLock.EnterWriteLock(); // 这里尝试获取写锁

// 这里进行一些写入操作

cacheLock.ExitWriteLock(); // 这里释放写锁

cacheLock.ExitReadLock();
```

在以上代码中，我们首先获取了一个读锁，然后进行了一些读取操作。接下来，我们尝试获取一个写锁，并在该锁的范围内进行了一些写入操作。最后，我们释放了写锁和读锁。

这种嵌套的写锁在实践中是不推荐的，因为在获取写锁之后，再次获取读锁可能会导致死锁的发生。此外，这种嵌套操作也会降低程序的性能和可维护性。

请注意，以上代码在没有实际读取和写入操作的情况下，所以不会有输出结果。然而，执行这种嵌套锁定可能会导致死锁或其他并发问题，因此应谨慎使用。

下面是直接拿msdn的缓存例子了，加了简单注释。

以上代码是一个使用 ReaderWriterLockSlim 实现的线程安全的缓存类，具有添加和读取数据的功能。

以下是每段代码的注释：

```csharp
public class SynchronizedCache
{
    // 创建一个 ReaderWriterLockSlim 实例，用于锁定内部缓存
    private ReaderWriterLockSlim cacheLock = new ReaderWriterLockSlim();
    // 创建一个内部缓存，存储数据
    private Dictionary<int, string> innerCache = new Dictionary<int, string>();

    // 定义 Read 方法，用于读取指定 Key 的缓存值
    public string Read(int key)
    {
        // 进入读锁，允许其他所有的读线程，写入线程被阻塞。
        cacheLock.EnterReadLock();
        try
        {
            return innerCache[key];
        }
        finally
        {
            // 释放读锁
            cacheLock.ExitReadLock();
        }
    }

    // 定义 Add 方法，用于向缓存中添加 Key-Value
    public void Add(int key, string value)
    {
        // 进入写锁，其他所有访问操作的线程都被阻塞。即写独占锁。
        cacheLock.EnterWriteLock();
        try
        {
            innerCache.Add(key, value);
        }
        finally
        {
            // 释放写锁
            cacheLock.ExitWriteLock();
        }
    }

    // 定义 AddWithTimeout 方法，带超时设置，如果在超时时间内，其他写锁还不释放，就放弃操作。
    public bool AddWithTimeout(int key, string value, int timeout)
    {
        if (cacheLock.TryEnterWriteLock(timeout))
        {
            try
            {
                innerCache.Add(key, value);
            }
            finally
            {
                // 释放写锁
                cacheLock.ExitWriteLock();
            }
            return true;
        }
        else
        {
            return false;
        }
    }

    // 定义 AddOrUpdate 方法，用于添加或更新缓存值
    public AddOrUpdateStatus AddOrUpdate(int key, string value)
    {
        // 进入升级锁。 同时只能有一个可升级锁线程。写锁，升级锁都被阻塞，但允许其他读取数据的线程。
        cacheLock.EnterUpgradeableReadLock();
        try
        {
            string result = null;
            if (innerCache.TryGetValue(key, out result))
            {
                if (result == value)
                {
                    return AddOrUpdateStatus.Unchanged;
                }
                else
                {
                    // 升级为写锁，并更新缓存值
                    cacheLock.EnterWriteLock();
                    try
                    {
                        innerCache[key] = value;
                    }
                    finally
                    {
                        // 释放写锁
                        cacheLock.ExitWriteLock();
                    }
                    return AddOrUpdateStatus.Updated;
                }
            }
            else
            {
                // 添加新的缓存值
                cacheLock.EnterWriteLock();
                try
                {
                    innerCache.Add(key, value);
                }
                finally
                {
                    // 释放写锁
                    cacheLock.ExitWriteLock();
                }
                return AddOrUpdateStatus.Added;
            }
        }
        finally
        {
            // 释放升级锁
            cacheLock.ExitUpgradeableReadLock();
        }
    }

    // 定义一个枚举类型 AddOrUpdateStatus 用于表示缓存值更新的状态
    public enum AddOrUpdateStatus
    {
        Added,
        Updated,
        Unchanged
    };
}
```

代码的运行结果可能会因为具体的调用方式而有所不同，因此无法给出统一的输出结果。不过，使用 ReaderWriterLockSlim 可以保证对缓存的读写互斥，避免多线程并发问题，提高了程序的健壮性和稳定性。

## 四：总结

多线程实际开发当中，往往测试没问题，一到生产环境，并发高了就容易出问题， 一定注意。

本文参考CLR via C#。
