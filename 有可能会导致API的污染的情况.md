API污染指的是当定义的API被其他代码或开发人员滥用、误用或不完整使用时，会导致API的不良影响和错误结果的发生。以下是可能导致API污染的情况：

1. API的设计不合理：API的设计不合理往往是由接口定义不准确、参数列表不严谨、返回结果不符合预期等问题导致。这些问题可能会导致API在实际使用中出现意外的行为或出错，影响代码的健康。

2. 多人协同开发：多人协同开发环境下，开发人员可能会定义不符合规范的API，或者在使用API时不遵循规范，这些问题都可能导致API被污染。

3. API的错误使用：当开发人员使用API时，如果参数传递错误或者对API返回结果处理不当，都会导致API的污染。例如，如果一个API的参数要求为数字类型，但是实际传递了字符串类型，就会导致API出现异常。

4. 过度使用全局变量：当API依赖于全局变量时，任何对全局变量的修改都可能导致API的污染，因为API结果的正常返回可能已经被修改或影响。

下面是一个使用不规范API造成的污染的示例：

```csharp
class Calculator 
{
    public int Add(int a, int b) // 计算两个数字的总和
    {
        return a + b;
    }
}

class Program 
{
    static void Main() 
    {
        Calculator calc = new Calculator();

        // 传递错误类型的参数
        int result = calc.Add("1", "2");
        Console.WriteLine(result); // 将会抛出异常

        // 计算结果的处理不当
        int x = 1, y = 2;
        int sum = calc.Add(x, y);
        Console.WriteLine(sum.ToString()); // 输出"3"

        // 对全局变量进行修改，影响API结果
        int z = 0;
        sum = calc.Add(x, z);
        z = 3;
        Console.WriteLine(sum.ToString()); // 输出"3"，而不是预期的"1"
    }
}
```

在上述代码示例中，`Calculator`类的方法`Add`用于计算两个数字的总和，但开发人员在使用该方法时没有严格遵循使用规范。输入了错误类型的参数、处理了计算结果的方式不当、对全局变量进行了修改，导致API的结果不符合预期，结果出现了不良影响和错误结果。