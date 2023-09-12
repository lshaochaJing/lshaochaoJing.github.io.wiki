# LINQ 使用 let 进行中间计算

使用 LINQ 很长时间了，最近才发现之前不太重视的 [let 子句](https://docs.microsoft.com/zh-cn/dotnet/csharp/language-reference/keywords/let-clause) 在有些情况下蛮好用的。

## 什么是 let 子句

let 子句用于在 LINQ 查询中引入一个中间变量，它的值基于查询中的其它变量。

_语法：let 标识符 = 表达式_

### let 子句示例

下面以按用户名长度排序，输出数据集中用户名及其长度为例。

先看看不用 let 子句的情况下：

以下是给以上代码添加注释的示例：

```csharp
// 从 SampleData.AllUsers 集合中查询用户名称并按长度排序
var query = from user in SampleData.AllUsers
            orderby user.Name.Length
            select user.Name;

// 循环遍历查询结果并输出每个名称及其长度
foreach (var name in query)
{
    Console.WriteLine("{0}: {1}", name.Length, name);
}
```

以上代码首先构建了一个 LINQ 查询，语句中使用了 `from` 子句、`orderby` 子句和 `select` 子句，用于查询 SampleData.AllUsers 集合中的用户名称并按长度排序。最终的查询结果是一个字符串序列。

然后，使用 `foreach` 循环遍历查询结果，并使用 `Console.WriteLine` 方法将每个名称及其长度输出到控制台。其中，使用了字符串插值的方式在输出时拼接字符串，格式化为“名称长度：名称”的形式。

运行以上代码，输出结果类似于以下内容：

```
3: Tom
4: Mary
5: David
6: Alice
``` 

结果显示了每个名称及其长度，按名称长度升序排序。

可以看到排序时和输出时都调用了 Length 属性，造成了冗余的计算。

使用 let 子句后：

以下是给以上代码添加注释的示例：

```csharp
// 从 SampleData.AllUsers 集合中查询用户名称及其长度
// 使用 let 子句将名称长度存储为 length 变量
// 使用匿名类型作为查询结果，包含名称和长度两个属性
var query = from user in SampleData.AllUsers
            let length = user.Name.Length
            orderby length
            select new { Name = user.Name, Length = length };

// 循环遍历查询结果并输出每个名称及其长度
foreach (var entry in query)
{
    Console.WriteLine("{0}: {1}", entry.Length, entry.Name);
}
```

以上代码同样使用了 LINQ 查询，不同之处是在查询中使用 `let` 子句创建了变量 `length` 存储了每个名称的长度。查询的结果是一个匿名类型的对象，包含名称和长度两个属性。

然后，使用 `foreach` 循环遍历查询结果，并使用 `Console.WriteLine` 方法输出每个名称及其长度。其中，使用了字符串插值的方式在输出时拼接字符串，格式化为“名称长度：名称”的形式。

运行以上代码，输出结果类似于以下内容：

```
3: Tom
4: Mary
5: David
6: Alice
``` 

结果同样显示了每个名称及其长度，按名称长度升序排序。可以看到，使用 `let` 子句可以方便地在 LINQ 查询中创建中间变量，并使用匿名类型在查询结果中返回多个属性。

由于中间变量 length 的存在，Length 属性只需调用一次。