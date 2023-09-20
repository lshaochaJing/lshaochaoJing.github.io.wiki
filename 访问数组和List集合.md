当访问数组和List集合时，我们可以使用try..catch..语句来捕捉可能引发的异常，并提供相应的解决方法。以下是对数组和List集合可能出现的异常情况的解决方法的示例说明：

1. 数组操作的异常处理示例：

```csharp
try
{
    int[] numbers = new int[5];
    int num = numbers[10]; // 超出数组范围
}
catch (IndexOutOfRangeException ex)
{
    // 处理数组索引超出范围的异常
    Console.WriteLine("数组访问超出范围：" + ex.Message);
    // 其他处理代码...
}
catch (NullReferenceException ex)
{
    // 处理空引用数组异常
    Console.WriteLine("空引用数组：" + ex.Message);
    // 其他处理代码...
}
```

2. List集合操作的异常处理示例：

```csharp
try
{
    List<int> numbers = new List<int> { 1, 2, 3 };
    int num = numbers[10]; // 超出集合范围
}
catch (ArgumentOutOfRangeException ex)
{
    // 处理集合索引超出范围的异常
    Console.WriteLine("集合访问超出范围：" + ex.Message);
    // 其他处理代码...
}
catch (InvalidOperationException ex)
{
    // 处理元素查找异常
    Console.WriteLine("元素查找异常：" + ex.Message);
    // 其他处理代码...
}

// 使用List.Contains()方法进行安全的元素查找
int number = 10;
bool exists = numbers.Contains(number);
if (exists)
{
    // 找到了元素
    Console.WriteLine("集合中包含指定元素：" + number);
}
else
{
    // 未找到元素
    Console.WriteLine("集合中不包含指定元素：" + number);
}
```

通过使用try..catch..语句和相应的异常处理块，我们可以捕捉并处理可能出现的异常情况，以维护程序的稳定性和正确性。同时，也可以使用一些安全的方法（如List.Contains()）来避免特定的异常情况。