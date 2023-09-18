在C#中，`Convert` 类提供了一些常用的方法，用于类型之间的转换和处理。以下是一些常用的 `Convert` 方法及其示例：

1. `Convert.ToInt32()`

该方法用于将其他数据类型转换为32位有符号整数。示例代码如下：

```csharp
string str = "123";
int num = Convert.ToInt32(str);
Console.WriteLine("转换后的整数为：" + num);
```

2. `Convert.ToDouble()`

该方法用于将其他数据类型转换为双精度浮点数。示例代码如下：

```csharp
string str = "3.14";
double num = Convert.ToDouble(str);
Console.WriteLine("转换后的浮点数为：" + num);
```

3. `Convert.ToString()`

该方法用于将其他数据类型转换为字符串。示例代码如下：

```csharp
int num = 123;
string str = Convert.ToString(num);
Console.WriteLine("转换后的字符串为：" + str);
```

4. `Convert.ToDateTime()`

该方法用于将其他数据类型转换为日期时间类型。示例代码如下：

```csharp
string str = "2021-01-01";
DateTime date = Convert.ToDateTime(str);
Console.WriteLine("转换后的日期时间为：" + date);
```

5. `Convert.ToBoolean()`

该方法用于将其他数据类型转换为布尔类型。示例代码如下：

```csharp
string str = "true";
bool flag = Convert.ToBoolean(str);
Console.WriteLine("转换后的布尔值为：" + flag);
```

这些是 `Convert` 类中的一些常用方法，可以进行不同类型之间的转换。需要注意的是，进行类型转换时，确保转换的数据类型是合法的，否则可能会引发异常。如果转换失败，可以使用 try-catch 块来捕获异常并进行相应的处理。

在 C# 中，当数据类型转换失败时，会抛出 `System.FormatException` 或者 `System.OverflowException` 异常，这可能会导致程序中断运行，因此需要使用 `try-catch` 块来捕获这些异常并进行相应的处理，以确保程序可以正常运行。

***

下面以将一个字符串转换为整数为例，演示如何使用 `try-catch` 块来处理转换异常，代码如下：

```csharp
string str = "abc";  // 字符串不是整数类型

try
{
    int num = Convert.ToInt32(str);
    Console.WriteLine("转换后的整数为：" + num);
}
catch (FormatException e)
{
    Console.WriteLine("转换失败，错误信息为：" + e.Message);
}
```

在上述代码中，由于字符串 `str` 不是整数类型，因此进行 `Convert.ToInt32()` 转换时会抛出 `System.FormatException` 异常，但是由于使用 `try-catch` 块，程序在抛出异常时会进入 `catch` 块中，并输出异常信息，从而确保了程序的正常运行。

需要注意的是，`try-catch` 块需要尽可能的具体，如果无法确定异常类型，可以使用 `System.Exception` 类型捕获所有的异常。此外，在捕获异常时，需要根据具体的业务需求进行异常处理，比如重新读取输入数据、向用户提示错误信息等操作，以确保程序能够正常运行。