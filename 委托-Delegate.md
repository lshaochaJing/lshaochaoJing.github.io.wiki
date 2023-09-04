# 委托 Delegate

在 C# 中，**委托（Delegate）**实际上是一种类型，它可以代表方法。委托可以看作是一个特定参数和返回类型的方法的引用，它可以简单地理解为“方法的代表”。

### 委托的声明语法如下，可以使用 **`delegate` 关键字**创建一个委托类型：

```csharp
delegate 返回类型 委托类型名称(参数列表);
```

其中，`返回类型` 表示委托方法所返回的值类型；`委托类型名称` 是委托的名称，它可以自定义；`参数列表` 指定委托方法的参数列表。

例如，声明一个 void 类型的委托，它的方法签名为 `void DelegateMethod(string message)`，可以使用以下代码：

```csharp
delegate void DelegateName(string message);
```

委托使用范例：

使用自定义委托类型可以将委托实例绑定到具有相同签名的方法。例如，对于委托类型 `DelegateName(string message)`，可以使用以下方式创建委托实例并绑定到方法 `MethodA`：

```csharp
DelegateName handler = new DelegateName(MethodA);
```

该代码将实例化委托对象，将其绑定到方法 `MethodA`，并将其保存在 `handler` 委托变量中。可以使用 `+=` 运算符将多个委托绑定到同一个实例中。

在方法 `MethodA` 完成操作后，可以通过调用 `handler` 委托，通过委托来调用 `MethodA` 方法：

```csharp
handler("Hello World");
```

委托还有许多高级用法，例如多播委托、`Action`、`Func` 等。

通常情况下，委托用于处理回调、事件处理、异步编程等场景。

***
以下是几种常见的委托类型及其示例：

### 1. 多播委托：
```csharp
// 声明一个委托类型
delegate void MultiDelegate();

class Program
{
    static void MethodA()
    {
        Console.WriteLine("Method A!");
    }

    static void MethodB()
    {
        Console.WriteLine("Method B!");
    }

    static void Main(string[] args)
    {
        MultiDelegate handler = MethodA;
        // 使用加法运算符将多个委托组合在一起
        handler += MethodB;

        // 依次执行绑定的多个委托
        handler();
    }
}
```
以上代码演示了创建了一个多播委托，将 `MethodA` 和 `MethodB` 绑定到同一个委托实例中，通过调用委托实例，会依次执行两个方法。

### 2. Action 委托：
```csharp
// 声明一个无返回值有一个 int 类型参数的委托类型
Action<int> action = Console.WriteLine;

// 同步调用委托实例
action(42);
```

以上代码演示了使用 `Action` 委托， `Action` 代表没有返回值的委托。在这里声明了一个无返回值、且只有一个 int 类型参数的 `Action` 委托，而 `Console.WriteLine` 方法正是满足这个委托的要求的方法。

### 3. Func 委托：
```csharp
// 使用 Func 委托类型创建委托实例
Func<int, int, int> add = (a, b) => a + b;

// 异步调用委托实例
IAsyncResult result = add.BeginInvoke(1, 2, null, null);

// 获取方法调用的结果
int sum = add.EndInvoke(result);
Console.WriteLine($"Sum: {sum}");
```

以上代码演示了使用 `Func` 委托类型，`Func` 委托是带有返回值且有一个或多个参数的泛型委托。示例中声明了一个有两个 int 类型参数并返回一个 int 类型值的 `Func` 委托。使用 `BeginInvoke` 异步调用该委托，并通过 `EndInvoke` 方法获取异步调用结果。

***
 
### 1. 回调场景下的委托使用

在回调场景下，委托可以接受其它方法、服务或组件中的委托并执行。具体来说，当需要异步处理比较耗时的任务时，通常会定义一个回调方法，任务完成后会调用该方法，委托就可以用于调用回调方法。

```csharp
public class FooService
{
     public delegate void Callback(string message);
     
     public void DoSomeWork(Callback callback)
     {
         // 长时间处理某些任务 (例如, 发送电子邮件)
         string result = LongRunningTask();
         
         // 触发回调方法:
         callback(result);
     }
     
     // 长时间的"耗时"任务
     private string LongRunningTask()
     {
         Thread.Sleep(5000); // 模拟一个长时间处理的任务
         return "Job done.";
     }
 }
 
 public static void Main(string[] args)
 {
     FooService foo = new FooService();
     
     // 声明委托实例并实现回调行为
     FooService.Callback callback = delegate (string message)
     {
         Console.WriteLine($”Responder 发现一个新的消息：{message}”);
     };
     
     foo.DoSomeWork(callback);
 }
```

### 2. 事件处理场景下的委托使用

委托的另一个常见用途是处理事件。事件是类的成员，其中包含一组委托，委托用于处理该事件。当事件被触发时，通常会调用其中的委托。

```csharp
public class Button
 {
     public delegate void ClickEventHandler(object sender, EventArgs e);
     
     // 定义一个事件
     public event ClickEventHandler Click;
     
     // 触发事件
     protected void OnClick(EventArgs e)
     {
        Click(this, e);  // 调用该事件的所有委托
     }
     
     // 被调用的原因：有人单击这个按钮了
     public void OnButtonClick()
     {
         EventArgs e = new EventArgs();
         OnClick(e);  // 触发该事件
     } 
 }
 
 public static void Main(string[] args)
 {
     Button button = new Button();
     // 订阅事件
     button.Click += button_click;
     // 触发该事件
     button.OnButtonClick();
 }
 
 private static void button_click(object sender, EventArgs e)
 {
     Console.WriteLine("Button clicked");
 }
```

### 3. 异步编程场景下的委托使用

委托还经常用于异步编程。当您需要在后台执行某些操作时，您通常会定义一个方法，该方法会在后台线程上完成，并且委托可以用于启动该后台操作。

```csharp
public class CalculationService
{
    // 定义一个 Func 委托类型
    public delegate int CalculationCallback(int x, int y);
    
    // 定义一个需要长时间计算的方法
    public int Add(int x, int y)
    {
        Thread.Sleep(5000); // 模拟长时间处理的任务
        return x + y;
    }
}

public static void Main()
{
    CalculationService calcService = new CalculationService();
    
    // 声明委托实例并绑定到异步操作上
    Func<int> addFunction = delegate
    {
        // 异步执行计算任务
        int result = calcService.Add(5, 10);
        return result;
    };
    
    // 使用委托实例进行异步调用
    IAsyncResult result = addFunction.BeginInvoke(null, null);
    
    // 等待异步处理完成
    int sum = addFunction.EndInvoke(result);
    Console.WriteLine($"Sum: {sum}");
}
``` 

在异步编程场景下，委托通常使用 `BeginInvoke` 方法在后台线程上启动操作，并通过 `EndInvoke` 方法获取结果，从而实现非阻塞调用。



