# Task类

在C#中，声明一个Task类的实例有以下几种方法：

1. 使用Task.Run方法创建并执行一个匿名的方法（Action）：

```csharp
Task task = Task.Run(() =>
{
    // 在这里执行需要异步执行的操作
});
```

2. 使用Task.Factory.StartNew方法创建并执行一个匿名的方法（Action）：

```csharp
Task task = Task.Factory.StartNew(() =>
{
    // 在这里执行需要异步执行的操作
});
```

3. 使用Task.FromResult方法创建一个已完成的Task对象，该对象返回指定的结果：

```csharp
Task<int> task = Task.FromResult(42);
```

4. 使用Task.Delay方法创建一个经过指定时间后返回的延迟任务：

```csharp
Task task = Task.Delay(5000); // 在5秒后返回一个已完成的任务
```

5. 使用TaskCompletionSource类创建一个自定义的Task对象，通过该对象可以手动设置任务的完成状态和结果：

```csharp
TaskCompletionSource<int> tcs = new TaskCompletionSource<int>();
tcs.SetResult(42); // 手动设置任务的结果
Task<int> task = tcs.Task; // 获得Task对象
```

以上是几种常见的声明Task类的方法，每种方法都适用于不同的使用场景。选择一个合适的方法取决于你需要实现的异步操作的具体需求。

***
Task类是C#中用于异步操作的重要类。以下是Task类常用的一些方法：

1. Task.Run(Action)：创建一个Task实例并开始执行指定的Action。返回的Task对象，表示异步操作的状态和进度。

```csharp
Task task = Task.Run(() =>
{
    // 执行异步操作
});
```

2. Task.Factory.StartNew(Action)：与Task.Run类似，也可以创建Task实例并开始执行指定的Action。不同的是，StartNew可以指定TaskCreationOptions选项和TaskScheduler对象。

```csharp
Task task = Task.Factory.StartNew(() =>
{
    // 执行异步操作
});
```

3. Task.WhenAll(IEnumerable<Task>)：等待所有指定的Task对象完成。如果任何一个Task对象发生异常，结果也会是一个异常。返回的Task对象表示所有指定Task操作的完成状态。

```csharp
Task task1 = Task.Run(() =>
{
    // 执行异步操作 1
});
Task task2 = Task.Run(() =>
{
    // 执行异步操作 2
});
Task task3 = Task.Run(() =>
{
    // 执行异步操作 3
});

await Task.WhenAll(task1, task2, task3); // 阻塞等待所有异步操作完成
```

4. Task.WaitAll(params Task[])：阻塞当前线程，直到所有指定的Task对象完成执行。Task.WaitAll方法的参数是一个Task数组。

```csharp
Task task1 = Task.Run(() =>
{
    // 执行异步操作 1
});
Task task2 = Task.Run(() =>
{
    // 执行异步操作 2
});
Task task3 = Task.Run(() =>
{
    // 执行异步操作 3
});

Task.WaitAll(task1, task2, task3); // 阻塞等待所有异步操作完成
```

5. Task<T>.Result：获取异步操作的返回结果。

```csharp
Task<int> task = Task.Run(() =>
{
    // 执行异步操作
    return 123;
});

int result = task.Result;
```

6. Task.ConfigureAwait(bool)：指定Task的延续是在哪个线程上执行的。默认情况下，Task的延续会在任何线程上执行。

```csharp
Task.Run(async () =>
{
    // 执行异步操作，然后返回到UI线程
    await DoSomethingAsync().ConfigureAwait(false);

    // 再次回到UI线程
    UpdateUI();
});
```

以上是Task类的一些常用方法，还有其他方法，如Task.ContinueWith、Task.FromCanceled、Task.FromException等。开发者可以在具体使用中选择适合自己的方法。


