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
