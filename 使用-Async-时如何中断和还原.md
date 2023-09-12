# 使用 Async 时如何中断和还原

本篇是 [使用 Async 时如何汇报进度及取消任务](https://www.yuque.com/yuejiangliu/dotnet/xy613y) 的狗尾续貂，演示了使用 async 时如何中断任务和如何在中断（或取消）任务后执行还原任务。

### 中断任务

外部中断通过 CancellationToken，就是之前提到的[取消任务](https://www.yuque.com/yuejiangliu/dotnet/xy613y#EIKrb)，此处不再复述。

内部中断参考 CancellationToken.ThrowIfCancellationRequested，通过抛出 OperationCanceledException：

```csharp
// 创建 OperationCanceledException 异常对象，用于表示任务被取消
// 使用字符串插值的方式将中断任务原因传递给异常对象的构造函数
var ex = new OperationCanceledException($"Interrupt: {reason}");

// 使用 Data 属性携带一些和中断任务相关的信息
// 添加一个键值对到异常对象的 Data 属性中
ex.Data.Add("IsNeedCleanup", isNeedCleanup);

// 抛出异常以中断任务的执行
throw ex;
```

以上代码创建了一个 `OperationCanceledException` 异常对象，并使用字符串插值的方式将中断任务的原因传递给异常对象的构造函数。然后，使用 `Data` 属性添加了一个键值对到异常对象中，用于携带一些和中断任务相关的信息。最后，使用 `throw` 关键字将异常对象抛出，用于中断任务的执行。

在中断任务时，我们通常会使用异常来进行标识和处理。通过使用异常的 `Data` 属性，我们可以向异常对象添加额外的信息，便于在异常处理程序中了解和处理异常。

运行以上代码，将会抛出 `OperationCanceledException` 异常，并将异常传递给上层调用堆栈，直到有对应的异常处理程序捕获并进行处理。具体的处理逻辑需要根据情况进行编写，可以根据 `Data` 属性中的信息来判断应该执行什么样的清理操作或其他特定的中断处理逻辑。


### 调用者依然通过捕获异常来处理中断：

以下是给以上代码添加注释的示例：

```csharp
try
{
    // 调用异步方法 UploadPicturesAsync 上传图片
    // 传递生成的测试图像、进度指示器和取消令牌
    // 并使用 await 等待异步方法完成并返回上传数量
    int uploads = await UploadPicturesAsync(GenerateTestImages(), progressIndicator, _cts.Token);
}
catch (OperationCanceledException ex)
{
    // 如果是操作被取消异常，并且异常信息包含 "Interrupt:" 字符串
    if (ex.Message.Contains("Interrupt:"))
    {
        // 获取中断操作时携带的信息，判断是否需要进行清理操作等
        isNeedCleanup = (bool)ex.Data["IsNeedCleanup"];
        // 处理其他需要执行的操作
        ...
    }
    // 如果抛出的异常不是由任务取消引起的
    else 
    {
        // 处理其他异常
        ...
    }
}
```

以上代码使用 `await` 关键字调用异步方法 `UploadPicturesAsync`，上传生成的测试图像，并传递进度指示器和取消令牌。如果有中断操作发生，会抛出 `OperationCanceledException` 异常。在异常处理程序中，首先检查异常信息中是否包含 "Interrupt:" 字符串，如果包含，则获取异常对象的 `Data` 属性中携带的信息，并进行相应的处理；否则，处理其他异常。

需要注意的是，异步方法的返回值类型为 `Task<int>`，在使用 `await` 关键字时会被自动解包，返回的值为 `int` 类型的上传数量。如果异步方法抛出异常，则可以在 `catch` 块中捕获异常，并进行相应的处理。

运行以上代码，如果操作被取消，则会抛出 `OperationCanceledException` 异常，并根据异常处理程序中的逻辑进行处理。

##  还原任务

为了保证异步任务无论是正常执行完毕还是中断（或取消）后还原任务都能执行，我们需要将还原任务放在 finally 块内部。

以下是给以上代码添加注释的示例：

```csharp
try
{
    // 调用异步方法 UploadPicturesAsync 上传图片
    // 传递生成的测试图像、进度指示器和取消令牌
    // 并使用 await 等待异步方法完成并返回上传数量
    int uploads = await UploadPicturesAsync(GenerateTestImages(), progressIndicator, _cts.Token);
}
catch (OperationCanceledException ex)
{
    // 如果是操作被取消异常，并且异常信息包含 "Interrupt:" 字符串
    if (ex.Message.Contains("Interrupt:"))
    {
        // 获取中断操作时携带的信息，判断是否需要进行清理操作等
        isNeedCleanup = (bool)ex.Data["IsNeedCleanup"];
        // 处理其他需要执行的操作
        ...
    }
    // 如果抛出的异常不是由任务取消引起的
    else 
    {
        // 处理其他异常
        ...
    }
}
finally
{
    // 在任务完成或被中断后，根据情况执行清理操作
    if (isNeedCleanup)
    {
        await CleanupAsync();
    }
}
```

以上代码使用 `try-catch-finally` 块结构来处理异步方法抛出的异常。在 `finally` 块中，根据标志位 `isNeedCleanup` 判断是否需要执行清理操作，如果需要，则调用异步方法 `CleanupAsync` 来进行清理操作。

需要注意的是，`finally` 块中的代码会在 `try` 块和 `catch` 块中的代码之后执行，无论任务是否成功完成或被中断都会执行。因此，可以使用 `finally` 块中的代码来进行资源的释放和清理操作，确保程序能够安全地退出。

运行以上代码，无论异步方法是否成功完成或被中断，`finally` 块中的代码都会执行。如果标志位 `isNeedCleanup` 为真，则会调用异步方法 `CleanupAsync` 来进行清理操作。


