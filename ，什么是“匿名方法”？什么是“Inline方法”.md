在C#编程中，匿名方法和Lambda表达式都属于可选的内联方法的形式。它们都用于在不定义具体方法的情况下，直接将代码块传递给委托或作为参数传递给其他方法。

1. 匿名方法：
   匿名方法是指没有明确定义方法名称的代码块，通过委托来引用和调用。
   匿名方法的语法格式为：
   ```
   delegate (参数列表)
   {
       // 方法逻辑代码
   };
   ```

   例子：
   ```csharp
   Action<string> greet = delegate (string name)
   {
       Console.WriteLine("Hello, " + name);
   };
   greet("Alice"); // 输出结果为：Hello, Alice
   ```
   
2. Lambda表达式：
   Lambda表达式是一种简洁的语法形式，用于定义匿名方法。它采用箭头(=>)符号来表示方法的输入和输出，可以省略参数类型，使用更少的代码来实现相同的功能。
   Lambda表达式的语法格式为：
   ```
   (参数列表) => 表达式或语句块
   ```

   例子：
   ```csharp
   Action<string> greet = (name) =>
   {
       Console.WriteLine("Hello, " + name);
   };
   greet("Bob"); // 输出结果为：Hello, Bob
   ```
   
这两种方法都可以用于委托类型的实例化、线程启动、LINQ查询等场景。它们的出现不仅简化了代码，还提高了可读性和可维护性。

接下来，我们将分别使用匿名方法和Lambda表达式实现委托类型的实例化、线程启动和LINQ查询的代码示例。

1. 使用匿名方法进行委托类型的实例化：
```csharp
// 定义一个委托类型
delegate void GreetingDelegate(string name);

// 使用匿名方法实例化委托
GreetingDelegate greet = delegate (string name)
{
    Console.WriteLine("Hello, " + name);
};

// 调用委托
greet("Alice"); // 输出结果为：Hello, Alice
```

2. 使用匿名方法进行线程启动：
```csharp
Thread thread = new Thread(delegate ()
{
    Console.WriteLine("This is running on a separate thread!");
});
thread.Start();
```

3. 使用Lambda表达式进行委托类型的实例化：
```csharp
// 定义一个委托类型
delegate void GreetingDelegate(string name);

// 使用Lambda表达式实例化委托
GreetingDelegate greet = (name) =>
{
    Console.WriteLine("Hello, " + name);
};

// 调用委托
greet("Bob"); // 输出结果为：Hello, Bob
```

4. 使用Lambda表达式进行LINQ查询：
```csharp
List<int> numbers = new List<int> { 1, 2, 3, 4, 5 };

var evenNumbers = numbers.Where(x => x % 2 == 0);

foreach (var number in evenNumbers)
{
    Console.WriteLine(number);
}
```

