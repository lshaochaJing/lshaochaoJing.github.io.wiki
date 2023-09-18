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