在 C# 中，选择语句（Selection Statements）用于根据条件执行不同的代码块。选择语句根据给定的条件判断执行哪个代码块，并按照不同的条件分支执行相应的代码。

以下是几种常见的选择语句：

1. if语句：根据一个布尔表达式的结果来选择是否执行某个代码块。

```csharp
int num = 10;
if (num > 0)
{
    Console.WriteLine("num 大于 0");
}
else
{
    Console.WriteLine("num 小于等于 0");
}
```

在上述示例中，根据变量 `num` 是否大于 0 来选择执行不同的代码块。

2. switch语句：根据一个表达式的值来选择执行符合条件的代码块。

```csharp
int dayOfWeek = 3;
switch (dayOfWeek)
{
    case 1:
        Console.WriteLine("星期一");
        break;
    case 2:
        Console.WriteLine("星期二");
        break;
    case 3:
        Console.WriteLine("星期三");
        break;
    default:
        Console.WriteLine("其他");
        break;
}
```

在上述示例中，根据变量 `dayOfWeek` 的值来选择执行与之匹配的代码块。根据不同的情况，输出相应的结果。

3. ?: 运算符（条件运算符）：根据条件选择执行不同的表达式。

```csharp
int num = 5;
string result = (num > 0) ? "大于0" : "小于等于0";
Console.WriteLine(result);
```

在上述示例中，根据变量 `num` 是否大于 0 来选择返回不同的结果。

选择语句对于根据不同条件来执行不同的代码块非常有用。通过条件判断，我们可以根据不同的情况执行相应的代码，从而实现不同的逻辑分支和控制流。