# C# 取消 Task

取消一个 Task 的步骤：

* 1. 创建 CancellationToken（下文中以 token 表示），并将其传入 Task
* 2. Task 内时刻监视 token 的取消请求（CancellationRequested）
* > 3. Task 检测到取消请求就做出响应
* >   a. 在响应的最后 token.ThrowIfCancellationRequested() 抛出 OperationCanceledException

* > 4. 调用线程对任务取消进行响应
* >   a. 使用 try catch 捕获 OperationCanceledException

> .NET 给我们提供了两个类用于取消 Task：
> *  CancellationTokenSource：负责创建 token 实例和发送取消请求给从它创建的所有 token 实例
> *  CancellationToken：传播取消请求

# 如何传递 token

下面先展示最简单（也是最没用）的方法。

以下是给以上代码添加注释的示例：

```csharp
// 创建 CancellationTokenSource 对象用于生成取消令牌
CancellationTokenSource tokenSource = new CancellationTokenSource();

// 从 CancellationTokenSource 中获取取消令牌
CancellationToken token = tokenSource.Token;

// 取消令牌，将会触发与之相关联的任务的取消
tokenSource.Cancel();

// 使用 Task.Run 创建一个任务，并在任务执行时输出 "Hello from Task" 到控制台
// 传递取消令牌，任务执行过程中会检查取消令牌的状态来判断是否取消任务执行
Task.Run(() => Console.WriteLine("Hello from Task"), token);
```

以上代码首先创建了一个 `CancellationTokenSource` 对象 `tokenSource`，用于生成取消令牌。然后，从 `tokenSource` 中获取取消令牌 `token`。接着，调用 `Cancel` 方法取消令牌，将会触发与之相关联的任务的取消。

使用 `Task.Run` 方法创建了一个任务，并在任务执行时输出 "Hello from Task" 到控制台。通过传递取消令牌 `token` 给任务，任务会在执行过程中检查取消令牌的状态来判断是否取消任务执行。

这种方法在需要取消异步操作的场景中非常实用。通过使用取消令牌，可以请求异步操作停止，并在合适的时机进行清理和处理取消逻辑。例如，在用户请求取消操作或超时等情况下，可以使用取消令牌来中止正在执行的异步任务。这有助于提高程序的可靠性和可控性。

***

这种情况 Task.Run 只会在开始任务前检查一下 token。

如果希望在 Task 执行过程中取消它，我们需要将 token 彻底传入 Task。

两种方法：

### 1. 使用全局变量或变量获取，使得 token 在 Task 内也可见

以下是给以上代码添加注释的示例：

```csharp
// 从 CancellationTokenSource 中获取取消令牌
var token = tokenSource.Token;

// 使用 Task.Run 创建一个任务，并在任务执行时进行具体操作
// 将取消令牌作为参数传递给任务，以便任务能够响应取消请求
Task.Run(() =>
{
    // 在任务中捕获取消令牌
    // 可以通过使用一个新的变量来捕获取消令牌，以避免在任务执行过程中被取消
    var capturedToken = token;
    // 执行其他具体操作
    ...
}, token);
```

以上代码在创建任务时，使用 `Task.Run` 方法传递了取消令牌 `token` 给任务，以便任务能够响应取消请求。在任务中通过捕获取消令牌并使用新的变量 `capturedToken` 来避免在任务执行过程中被取消。

使用取消令牌可以在异步操作中实现取消功能，提供了一种有效的方式来管理和控制任务的执行。通过传递取消令牌给任务，可以在需要时请求任务的取消，并进行相应的清理操作。这种方法在处理异步操作时非常常用，特别是在涉及到耗时的操作或需要响应用户请求取消的场景下更为实用。它提供了一种可靠的方式来中断异步操作，使程序能够在取消请求到达时及时做出响应。

### 2. 将 token 作为状态对象传递，并在 Task 内再转换为 token

以下是给以上代码添加注释的示例：

```csharp
// 从 CancellationTokenSource 中获取取消令牌
var token = tokenSource.Token;

// 使用 Task.Factory.StartNew 方法创建一个任务，并在任务执行时进行具体操作
// 将取消令牌作为参数传递给任务，以便任务能够响应取消请求
// 同时将取消令牌作为状态对象传递给任务，以便在任务中进行操作时使用
Task.Factory.StartNew(stateObject =>
{
    // 将状态对象转换为 CancellationToken 类型
    var castedToken = (CancellationToken) stateObject;
    // 执行其他具体操作
    ...
}, token, token);
```

以上代码使用 `Task.Factory.StartNew` 方法创建了一个任务，并在任务执行时进行具体操作。通过传递取消令牌 `token` 给任务，使任务能够响应取消请求。同时，通过将取消令牌作为状态对象传递给任务，可以在任务中进行操作时使用。

使用 `Task.Factory.StartNew` 方法创建异步任务是一种用于启动带有状态的异步操作的方法。尽管它是.NET Framework中较早的一种创建任务的方式，但它仍然具有一定的实用性。这种方法在处理异步操作时可以灵活地传递状态和参数，并响应取消请求。

然而，需要注意的是，使用 `Task.Factory.StartNew` 方法时需要小心，特别是在使用取消令牌时，需要确保在任务中正确地处理取消请求以及相应的清理操作。同时，推荐优先考虑使用 `async/await` 模式来创建任务，因为它提供了更直观和可读性更好的异步代码编写方式。


# 如何监控 token

现在我们在任务内部可以读取 token 了，接下来要关心的就是如何监控 token 的状态。

三种方式：

### 1. By polling：轮询 token.IsCancellationRequested

以下是给以上代码添加注释的示例：

```csharp
Task.Run(() =>
{
    // 使用轮询方式监测布尔属性
    // 当取消令牌未请求取消时，循环执行某些操作
    while (!token.IsCancellationRequested) {
        // 执行一些工作
        // 具体操作的代码应在此处提供
    }
    // 释放资源并退出任务
    // 可以在此处进行一些清理操作
}, token);
```

以上代码使用 `Task.Run` 方法创建了一个任务，并在任务执行时使用轮询方式监测布尔属性。在循环内部，当取消令牌 `token` 未请求取消时，会执行某些操作。

这种方法是一种简单的在异步任务中实现轮询的方式。使用取消令牌的属性 `IsCancellationRequested` 来判断是否需要取消任务。只要取消令牌未请求取消，循环内部的代码就会持续执行。

然而，需要注意的是，使用轮询方式来检查取消令牌的状态可能会导致一定的性能损失。因为在循环过程中，会频繁地检查取消令牌的状态，这可能会导致一些额外的开销。因此，在实际应用中，如果可能的话，推荐使用更加高效和友好的异步编程模型，例如使用 `async/await` 模式，或者使用支持回调的异步操作来实现任务。这样可以更好地处理取消操作，并提高代码的性能和可读性。

### Callback registration：注册一旦取消请求被发出就执行的回调方法

以下是给以上代码添加注释的示例：

```csharp
Task.Run(async () =>
{
    // 创建 WebClient 实例
    var webClient = newWebClient();
    
    // 注册回调函数以在取消令牌被请求取消时取消下载操作
    token.Register(() => webClient.CancelAsync());
    
    // 使用 WebClient 异步下载数据
    var data = await webClient.DownloadDataTaskAsync("http://www.google.com/");
}, token);
```

以上代码使用 `Task.Run` 方法创建了一个异步任务，并在任务执行时进行以下操作：
- 创建 `WebClient` 实例用于下载数据；
- 注册一个回调函数，当取消令牌被请求取消时取消下载操作；
- 使用 `WebClient` 的 `DownloadDataTaskAsync` 方法异步下载数据。

这种方法是一种常见的使用异步操作处理网络请求的方式。通过将取消令牌与异步操作相关联，可以在需要时请求取消操作，并使用回调函数来取消下载操作。这种方法在需要处理网络请求的异步场景中非常实用，特别是在需要响应取消请求或需要及时释放资源的情况下。

需要注意的是，对于异步操作，推荐使用 `async/await` 模式来编写代码，因为它提供了更直观和易于阅读的方式来处理异步操作。另外，确保在取消操作中适当地处理异常情况，并在需要时进行适当的清理操作。这样可以确保代码的可靠性和可维护性。

### 3. 等待 token.WaitHandle
  * a. [WaitHandle](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken.waithandle?redirectedfrom=MSDN&view=netframework-4.7.2#System_Threading_CancellationToken_WaitHandle) 将在 token 取消时发出信号
  * b. [WaitHandle.WaitAny](https://docs.microsoft.com/en-us/dotnet/api/system.threading.waithandle.waitany?view=netframework-4.7.2#System_Threading_WaitHandle_WaitAny_System_Threading_WaitHandle___) 可以等待并接收它发出的信号

以下是给以上代码添加注释的示例：

```csharp
// 创建 AutoResetEvent 实例
var autoResetEvent = new AutoResetEvent(false);

// 进行一些其他操作

// 使用 Task.Run 创建一个任务，并在任务执行时进行以下操作：
Task.Run(() =>
{
    // 创建等待句柄数组，其中包括 AutoResetEvent 和 token 的 WaitHandle
    var handleArray = new[] {autoResetEvent, token.WaitHandle};

    // 等待在等待句柄上的信号，返回第一个信号的索引
    var finishedId = WaitHandle.WaitAny(handleArray);

    // 如果第一个完成的信号是 token 的 WaitHandle，则返回（退出任务）
    if (finishedId == Array.IndexOf(handleArray, token.WaitHandle)){
        return;
    }

    // 继续进行其他操作...
}, token);
```

以上代码创建了一个 AutoResetEvent 实例，并使用 Task.Run 方法创建一个任务。在任务执行时，创建了一个等待句柄数组，其中包括 AutoResetEvent 和 token 的 WaitHandle。然后等待在等待句柄上的信号，返回第一个信号的索引。如果第一个完成的信号是 token 的 WaitHandle，则返回（退出任务）。否则，继续进行其他操作。

这种方法在需要等待多个信号中的一个完成的场景中很有用。通过使用 WaitHandle.WaitAny 方法，可以等待多个等待句柄中的任何一个信号。在此示例中，我们等待了 AutoResetEvent 和 token 的 WaitHandle 的信号。如果其中一个信号首先被触发（即有一个信号完成），则返回并执行相应的操作。

需要注意的是，WaitHandle.WaitAny 返回的是第一个完成的信号的索引，因此我们使用 Array.IndexOf 方法来确定是哪个信号完成。然后根据需要进行相应的操作。

这种方法在某些需要等待多个异步操作完成的场景中非常实用，例如等待其中一个任务完成或取消任务的场景。

_注：可以通过创建 LinkedTokenSource 同时监控多个 token。_

以下是给以上代码添加注释的示例：

```csharp
// 创建两个 CancellationToken 实例
var firstToken = new CancellationToken();
var secondToken = new CancellationToken();

// 创建一个 CancellationTokenSource 实例，并将两个 CancellationToken 实例链接在一起
var linkedTokenSource = CancellationTokenSource.CreateLinkedTokenSource(firstToken, secondToken);

// 获取链接后的 CancellationToken 实例
var linkedToken = linkedTokenSource.Token;
```

以上代码创建了两个 CancellationToken 实例 `firstToken` 和 `secondToken`。然后，通过 `CancellationTokenSource.CreateLinkedTokenSource` 方法将这两个 CancellationToken 实例链接在一起，并创建了一个新的 CancellationTokenSource 实例 `linkedTokenSource`。最后，通过 `linkedTokenSource.Token` 属性获取链接后的 CancellationToken 实例 `linkedToken`。

这种方法可以同时监听多个 CancellationToken 实例的取消请求，并在其中的任何一个 CancellationToken 请求取消时，将链接后的 CancellationToken 实例标记为已取消。例如，在链接多个 Task 的 CancellationToken 时可以使用此方法，以便可以通过任何一个 Task 的 CancellationToken 请求取消时，同时关闭其它所有任务。

需要注意的是，当需要同时监视多个 CancellationToken 时，推荐使用 `CreateLinkedTokenSource` 方法，以确保在任意一个 CancellationToken 请求取消时，可以同时取消其他相关的 CancellationToken。这样可以确保代码的一致性和可靠性。

# 如何取消 Task

知道如何传递和监控 token 后，剩下的就是如何发送取消请求彻底取消 Task 了。

几种发送 cancellation 请求的方法：

以下是给以上代码添加注释的示例：

```csharp
// #1 在一定时间后发送取消请求
tokenSource = new CancellationTokenSource(TimeSpan.FromSeconds(2));

// #2 在一定时间后发送取消请求
tokenSource.CancelAfter(TimeSpan.FromSeconds(2));

// #3 直接发送取消请求
tokenSource.Cancel();

// 或者
tokenSource.Cancel(true);
```

以上代码展示了不同的方式来发送取消请求：

- #1：使用 `CancellationTokenSource` 的构造函数，传入一个 `TimeSpan` 参数，表示在一定的时间后发送取消请求。在此示例中，取消请求将在 2 秒后发送。

- #2：使用 `CancellationTokenSource` 的 `CancelAfter` 方法，传入一个 `TimeSpan` 参数，表示在一定的时间后发送取消请求。在此示例中，取消请求将在 2 秒后发送。

- #3：直接调用 `Cancel` 方法，可以立即发送取消请求。在此示例中，使用了默认参数 `false`，表示不等待挂起的操作完成。如果需要等待操作完成再发送取消请求，可以传入 `true`。

这些方法都是发送取消请求的不同方式。可以根据具体情况选择适合的方法。使用取消请求可以有效地终止正在执行的任务或操作，以便及时释放资源或停止不必要的计算。

当我们取消任务时，它会隐式调用当前线程所有注册了的回调函数。如果回调函数抛出了异常，这些异常将被包装为一个 AggregateException（异常集合，里面有许多子异常）并将其抛给调用者。
 
> 因为回调函数是依次执行的，所以通过 Cancel 可选的 bool 参数，你可以指定这些回调函数遇到异常时的行为。
> *  true：异常马上抛出，后面的回调函数不再执行
> *  false：所有注册了的回调函数都执行，它们抛出的异常包装为一个AggregateException
 
当在 task 内检测到 cancellation request 后，通常的做法是抛出 OperationCanceledException，让 task 进入 canceled 状态。

以下是给以上代码添加注释的示例：

```csharp
Task.Run(() => 
{
  // 在任务执行期间进行以下操作：
  while (true) 
  { 
    // 进行一些其他的工作...
    
    // 在工作过程中监视取消令牌的状态
    if (token.IsCancellationRequested) 
    { 
      // 如果已请求取消，则抛出 OperationCanceledException 异常
      token.ThrowIfCancellationRequested(); 
    } 
  } 
}, token);
```

以上代码使用 Task.Run 方法创建一个任务。在任务执行期间，使用 while 循环执行某项工作。在工作过程中，通过监视取消令牌的状态，可以及时响应取消请求并终止任务。

该方法是在使用其它异步操作时常用的一种方式，如进行大量计算或需要长时间运行的操作等。通过在操作过程中监视取消令牌的状态，可以及时响应取消请求，以便及时释放资源或终止不必要的计算。

需要注意的是，在 `token.ThrowIfCancellationRequested()` 方法被调用时，会抛出 `OperationCanceledException` 异常。在处理异常时应该使用 `catch (OperationCanceledException)` 语句块来捕获该异常，并及时释放正在使用的资源。

这种方法在需要长时间运行的任务、或对多个异步操作进行监视并需要及时响应取消请求的场景下非常实用和常用。