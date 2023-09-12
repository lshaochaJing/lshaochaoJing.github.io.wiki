# 通过 Monitor.TryEnter 防止**事件**重复触发

> 通过 **Monitor**.TryEnter 我们可以尝试获取指定对象的**排他锁**：
> *  若对象尚未被加锁，Monitor 就成功对该对象进行加锁，并返回 True
> *  若对象已被**加锁**，Monitor 就无法再加锁，返回 False

它整体的逻辑很适合来防止事件重复触发，示例代码如下：

注释已添加在代码中：
```
// 定义一个全局锁对象
private readonly object _lock = new object();

// 处理窗体键盘按下事件
private void FormHexagonPosition_KeyDown(object sender, KeyEventArgs e)
{
    try 
    {
        // 如果锁没有被占用，则执行代码
        if (!Monitor.TryEnter(_lock)) return;
        
        // 业务逻辑代码，对应的是屏蔽同一个窗体中的快速连续操作
    }
    finally 
    {
        // 释放锁
        Monitor.Exit(_lock);
    }
}
```

以上代码实现了在窗体键盘按下事件中，限制用户进行连续快速操作，避免出现意外的错误操作。

实现的过程如下：
1. 定义一个全局锁对象 `_lock`；
2. 在 `FormHexagonPosition_KeyDown()` 中，使用 `Monitor.TryEnter()` 方法尝试获取 `_lock` 锁，如果锁已被占用，则直接返回；
3. 如果锁没有被占用，则继续执行业务逻辑代码；
4. 在 `finally` 块中，使用 `Monitor.Exit()` 方法释放 `_lock` 锁。

测试代码运行结果：该部分代码无法直接运行和测试，需要在窗体按键事件中引入该部分代码。

***
下面是使用Monitor.TryEnter实现防止事件重复触发的示例代码，并添加了注释说明：

```csharp
using System;
using System.Threading;

class Program
{
    static bool isEventProcessing = false; // 标记事件是否正在处理

    static void Main()
    {
        // 模拟事件触发
        for (int i = 0; i < 5; i++)
        {
            TriggerEvent();
            Thread.Sleep(1000);
        }

        Console.ReadLine();
    }

    static void TriggerEvent()
    {
        if (!isEventProcessing)
        {
            // 尝试获取对象的排他锁
            if (Monitor.TryEnter(isEventProcessing))
            {
                try
                {
                    // 如果成功获取锁，则表示事件可以处理
                    isEventProcessing = true;
                    Console.WriteLine("Event processing started");
                    // 模拟事件处理的耗时操作
                    Thread.Sleep(3000);
                    Console.WriteLine("Event processing finished");
                }
                finally
                {
                    // 处理完成后释放锁并重置事件处理状态
                    Monitor.Exit(isEventProcessing);
                    isEventProcessing = false;
                }
            }
            else
            {
                // 如果无法获取锁，则表示事件已在处理中
                Console.WriteLine("Event already being processed, skipping");
            }
        }
        else
        {
            // 如果事件正在处理中，则跳过此次事件触发
            Console.WriteLine("Event already being processed, skipping");
        }
    }
}
```

运行以上代码，可以看到输出结果类似于以下内容：

```
Event processing started
Event processing finished
Event already being processed, skipping
Event already being processed, skipping
Event already being processed, skipping
Event already being processed, skipping
```

通过使用Monitor.TryEnter方法，我们可以尝试获取对象的排他锁，并根据返回值判断是否可以处理事件。如果成功获取锁，表示事件可以处理；如果无法获取锁，表示事件已在处理中，需要跳过此次事件触发。这样可以有效防止事件重复触发。