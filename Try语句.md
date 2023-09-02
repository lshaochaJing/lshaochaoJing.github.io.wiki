# try语句

![try语句](https://cdn.nlark.com/yuque/0/2018/png/101969/1542074740882-67d4ef6b-0ae7-4c45-ba98-893e7894eb37.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

在C#编程中，try语句可能出现的异常情况包括但不限于以下几种：

1. DivideByZeroException：在运行时除以零会导致此异常。

解决方法：在除法操作前应判断除数的值，确保不会为零。

2. IndexOutOfRangeException：在数组下标越界时会抛出此异常。

解决方法：在访问数组元素前应检查数组下标，确保它在合法范围内。

3. ArgumentNullException：在将null作为参数传递给方法时，会导致此异常。

解决方法：在方法参数中，合理地限制参数的取值范围，避免出现null的情况。

4. OverflowException：在将数值类型转换为另一种数值类型时，如果产生了溢出，就会导致此异常。

解决方法：在进行类型转换时，应当先确保源类型的值在目标类型的可接受范围内，如果超出了范围，可以通过一些算法或方法进行精度约束、缩放等操作，或者尝试使用更大的数据类型。

5. FileNotFoundException：在尝试打开一个不存在的文件时，会抛出此异常。

解决方法：在访问文件前应先检查文件是否存在，并进行预防性错误处理。

try结合throw关键字可以在出现异常的情况下抛出自定义的异常信息。例如：

```csharp
try
{
    // 执行一些可能抛出异常的操作
}
catch (Exception ex) // 捕获任何异常
{
    // 抛出自定义的异常信息
    throw new Exception("在执行操作时出现了错误，请联系管理员处理。", ex);
}
```

上述代码中，在try语句块中可能会抛出多种异常。如果抛出了异常，就会被catch块捕获，并抛出一个自定义的异常信息。注意，在抛出异常的时候，应该将原始异常对象一并传递给新的异常对象，这样可以帮助定位异常的来源和原因。

总而言之，在C#编程中，使用try-catch语句可以帮助我们更好地处理异常情况，并在异常情况下抛出自定义的异常信息，从而提高程序的可靠性和健壮性。

### Int32.Parse 方法 (String)异常

Int32.Parse方法(string)会出现以下异常：

1. ArgumentNullException：当输入的字符串为null时会抛出该异常。

2. FormatException：当输入的字符串不是int32值时会抛出该异常。

3. OverflowException：当输入的字符串对于Int32类型来说太大或者太小时，会抛出该异常。

解决上述异常，可以通过以下措施：

1. 针对ArgumentNullException，可以通过在解析前进行非空判断来解决：

```csharp
string input = "123";
int result;
if (string.IsNullOrEmpty(input))
{
    // throw ...
}
else
{
    result = int.Parse(input);
}
```

或者使用TryParse方法来避免出现ArgumentNullException异常：

```csharp
string input = "123";
int result;
if (int.TryParse(input, out result))
{
    // ...
}
else
{
    // ...
}
```

2. 针对FormatException，可以通过TryParse方法来避免出现异常，TryParse会返回一个布尔值，表示解析是否成功，同时输出解析结果：

```csharp
string input = "123";
int result;
if (int.TryParse(input, out result))
{
    // 解析成功
}
else
{
    // 解析失败
}
```

3. 针对OverflowException，也可以通过TryParse方法来避免出现异常：

```csharp
string input = "4000000000";
int result;
if (int.TryParse(input, out result))
{
    // 转换成功
}
else
{
    // 数字太大，转换失败
}
```

除了使用TryParse方法外，我们还可以通过Int32.Parse的另一种重载方式Int32.Parse(String, NumberStyles)方法，该方法可以指定解析方式以及使用的CultureInfo对象，从而提高程序的健壮性：

```csharp
string input = "123,456";
int result;
if (int.TryParse(input, NumberStyles.AllowThousands, CultureInfo.InvariantCulture, out result))
{
    // 解析成功
}
else
{
    // 解析失败
}
```

总之，使用Int32.Parse方法时，应该注意对可能出现的异常进行处理，避免程序出现异常，提高程序的健壮性和可靠性。

### throw关键字

throw关键字的基本语法是：throw [exceptionObject];

使用throw语句可以在代码执行的任何位置抛出一个Exception或其派生异常信息对象（即exceptionObject），从而使得程序能够更友好地处理异常情况，向上层传递异常信息，直到被捕捉或结束。

常见的使用场景包括：

1. 在捕捉到异常后，抛出自定义异常信息，以便向上层传递包含有价值的信息，更好地帮助处理异常情况。

2. 发生系统不可恢复的错误，比如连接错误或state corruption等，抛出异常信息，结束程序运行。

使用throw语句时，有可能会出现以下异常情况：

1. 常规情况下会抛出System.Exception类型的异常信息，而不是详细描述的原始异常信息。

2. 如果在某个区块没有处理异常情况，那么抛出异常信息时，异常会一直向上传递，因此程序最终可能会崩溃。

针对不同的异常情况，可以采取以下解决方法：

1. 对于第一个异常情况，应将throw语句和catch语句结合使用，这样程序在抛出异常信息时，就能够同时获得原始异常信息和自定义异常信息。例如：

```csharp
try
{
    // ...
}
catch (Exception ex)
{
    throw new Exception("自定义异常信息", ex);
}
```

2. 对于第二个异常情况，应该在代码所在的最外层加上异常处理，抓住所有的异常信息，以便在出现异常时能够更加友好地结束程序运行：

```csharp
try
{
    // ...
}
catch (Exception ex)
{
    throw; // 重新抛出异常
}
finally
{
    // 进行一些清理操作
}
```

上述代码中，如果try块中的语句抛出了异常，catch块会抓住这个异常，然后重新抛出，从而使得程序执行到finally块的代码。在执行finally块之后，程序会结束运行。

总之，throw关键字是一个非常有用的工具，可以让我们更好地处理异常情况，使程序的可靠性和健壮性更高。
