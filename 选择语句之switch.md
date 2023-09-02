# switch语句

![switch语句](https://cdn.nlark.com/yuque/0/2021/png/101969/1624929037735-72b62b95-5ae7-4aa7-944b-bc77c03db7d6.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

注：从 C# 7.0 开始 switch 表达式已[支持任何非 null 表达式](https://docs.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/switch#the-match-expression)。

以下是针对给定代码的注释：

```csharp
int score = 101; // 初始化score变量为101
switch (score/10) // 取score除以10的商值作为switch语句的控制表达式
{
    case 10: // 如果score的值为100，则跳转到case 8语句块执行
        if (score==100)
        {
            goto case 8;
        }
        else // 否则，跳转到default语句块执行
        {
            goto default;
        }
    // 省略了一个语句，其值为9
    case 8:
    case 9: // 如果score的值是80~89或90~99之间的数字
        Console.WriteLine("A"); // 输出“A”表示这个数字所对应的等级
        break; // 跳出switch语句的执行
    ... // 省略其他case语句块的处理
    default: // 如果score的值不在上述范围内
        break; // 退出switch语句
}
```

上面的代码中可能出现以下错误情况：

1. 在case语句块中没有break语句，这可能导致程序继续执行下一个case语句块而引发错误。解决方法是，在每个具体的section处理完后使用break语句跳出switch语句块。

2. 在case 10分支中使用了goto语句，这可能使程序的结构变得不清晰，并增加程序的维护难度。应使用if语句或其他方式代替goto语句。例如：

```csharp
if (score == 100)
{
    goto case 8; // 直接跳转到下一个case 8分支处理
}
else
{
    goto default; // 跳转到default处理
}
```

3. 在switch语句的case语句块中，省略具体的语句，这可能会让程序的语义变得模糊。应在每个连续的case语句块中明确列出具体的语句。

4. 在score的值为其他数字时，未给出处理方法。应该使用default分支处理这种情况。

**Code Snippet**
高效工作——快捷键 Ctrl + L 剪切一整行

![剪切一整行代码](https://cdn.nlark.com/yuque/0/2018/png/101969/1542074715550-e282f1f0-fc25-4729-9d7b-9a9772270934.png?x-oss-process=image%2Fresize%2Cw_412%2Climit_0)

