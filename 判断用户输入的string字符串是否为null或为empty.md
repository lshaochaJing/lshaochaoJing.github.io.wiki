在C#编程中，判断用户输入的string字符串是否为null或为empty时，常用的方法有以下几种：

1. string.IsNullOrEmpty()方法

该方法在.NET Framework的String类中定义，用于判断一个字符串是否为null或为空字符串。示例代码如下：

```csharp
string str = Console.ReadLine();

if (string.IsNullOrEmpty(str))
{
    Console.WriteLine("输入字符串为空");
}
else
{
    Console.WriteLine("输入字符串为" + str);
}
```

2. string.IsNullOrWhiteSpace()方法

该方法也在.NET Framework的String类中定义，用于判断一个字符串是否为null、空格或者为空字符串。示例代码如下：

```csharp
string str = Console.ReadLine();

if (string.IsNullOrWhiteSpace(str))
{
    Console.WriteLine("输入字符串为空");
}
else
{
    Console.WriteLine("输入字符串为" + str);
}
```

3. 直接判断null或空字符串

直接使用if语句判断字符串是否为null或空字符串，示例代码如下：

```csharp
string str = Console.ReadLine();

if (str == null || str == "")
{
    Console.WriteLine("输入字符串为空");
}
else
{
    Console.WriteLine("输入字符串为" + str);
}
```

需要注意的是，在使用string.IsNullOrEmpty()方法或string.IsNullOrWhiteSpace()方法时，需要导入System命名空间。总的来说，以上三种方法都可以有效地判断用户输入的字符串是否为null或者为空字符串，选择何种方法根据自己的需求进行。