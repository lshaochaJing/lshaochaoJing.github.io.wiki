在C#编程中，`params`关键字用于指定一个参数数组，允许方法接受可变数量的参数。以下是`params`的使用方法和常见使用场景的示例：

使用方法：
1. 在方法的参数列表中使用`params`关键字，并将参数声明为数组类型。
2. 调用方法时，可以传递多个参数，也可以直接传递一个数组。

常见使用场景：
1. 方法接受可变数量的参数。
2. 方法需要方便地对传入的参数进行操作或处理。

示例代码：
```csharp
public int SumNumbers(params int[] numbers)
{
    int sum = 0;
    foreach (int num in numbers)
    {
        sum += num;
    }
    return sum;
}

int result1 = SumNumbers(1, 2, 3, 4, 5);
Console.WriteLine(result1); // 输出结果：15

int[] array = { 1, 2, 3, 4, 5 };
int result2 = SumNumbers(array);
Console.WriteLine(result2); // 输出结果：15
```

在上述示例中，我们定义了一个名为`SumNumbers`的方法，使用了`params`关键字，接受一个可变数量的整数参数。方法内部使用循环计算参数的和，最后返回和的结果。

我们可以通过直接传递多个整数参数来调用`SumNumbers`方法（如`SumNumbers(1, 2, 3, 4, 5)`），也可以传递一个整数数组来调用该方法（如`SumNumbers(array)`）。无论是直接传递多个参数还是传递一个数组，`params`关键字都会将这些参数自动组合成一个数组，在方法内部进行处理。

通过使用`params`关键字，我们可以方便地定义和调用接受可变数量参数的方法，减少了方法的重载和参数的繁琐处理。