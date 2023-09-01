default 操作符

```plaintext
namespace OperatorsExample
{
    class Program
    {
        static void Main(string[] args)
        {
            // 值类型内存块都刷成 0，值就是 0。
            int x = default(int);
            Console.WriteLine(x);

            // 引用类型内存块刷成 0，没有引用，default 是 null。
            Form myForm = default(Form);
            Console.WriteLine(myForm == null);

            // 枚举类型映射到整型上，默认枚举值是对应值为 0 的那个，可能是你手动指定的，也可能是系统默认赋值的。
            // 这就牵扯到我们使用枚举时，要注意枚举中是否有对应 0 的；创建枚举类型时，最好有一个对应 0 的，以免他人查找我们枚举的 default 值时报错。
            Level level = default(Level);
            Console.WriteLine(level);
        }
    }

    enum Level
    {
        Low = 1,
        Mid = 2,
        High = 0
    }
}
```
这段代码的结果是：

```plaintext
0
True
High
```

解释如下：

- 对于值类型 `int`，`default(int)` 的默认值是 0，所以输出为 `0`。
- 对于引用类型 `Form`，`default(Form)` 的默认值是 `null`，所以输出为 `True`。
- 对于枚举类型 `Level`，默认值是对应值为 0 的那个。在这个例子中，`High` 对应值为 0，所以输出为 `High`。

需要注意的是，在使用枚举类型时，最好定义一个对应值为 0 的成员，以免引起混淆。


在C#中，`default` 是一个关键字，也是一个操作符。它用于返回给定类型的默认值。默认值是类型的初始状态或未赋值时的值。

`default` 操作符可以用于任何类型，包括值类型和引用类型。以下是一些使用 `default` 操作符的示例和使用场景：

1. 初始化变量：

```csharp
int number = default;  // 默认值为0
bool flag = default;  // 默认值为false
string text = default;  // 默认值为null
```

2. 初始化数组和集合：

```csharp
int[] numbers = new int[5];
for (int i = 0; i < numbers.Length; i++)
{
    numbers[i] = default;  // 默认值为0
}

List<string> strings = new List<string>();
strings.Add(default);  // 默认值为null
```

3. 检查对象是否为默认值：

```csharp
int number = 0;
if (number == default)  // 检查number是否为0
{
    // 执行代码
}

string text = null;
if (text == default)  // 检查text是否为null
{
    // 执行代码
}
```

需要注意以下事项：

1. `default` 是用于获取类型的默认值，而不一定是值类型或引用类型的实际默认值。例如，`default(int)` 的默认值是 0，而不是 `int` 类型的默认值。
2. 在泛型类型的上下文中，可以使用 `default(T)` 来获取类型 `T` 的默认值。
3. 对于值类型，`default` 操作符将会返回零填充后的默认值。对于引用类型，`default` 操作符将返回 `null`。
4. `default` 关键字可以和 `switch` 语句一起使用，帮助处理默认情况。

总结来说，`default` 操作符用于获取给定类型的默认值，用途包括变量初始化、数组和集合初始化，以及检查对象是否为默认值等场景。在使用时，需要明确默认值的具体意义和编程上的需求。