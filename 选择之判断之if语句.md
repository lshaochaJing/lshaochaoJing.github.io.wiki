# if条件判断语句

### 选择语句

![选择语句](https://cdn.nlark.com/yuque/0/2018/png/101969/1542074500227-098e5cdc-eaad-4d10-98fa-d0e4b97b3916.png?x-oss-process=image%2Fresize%2Cw_741%2Climit_0)

### if语句

![if语句](https://cdn.nlark.com/yuque/0/2018/png/101969/1542074514803-0cf8bca8-eafb-498f-bfbb-a226cc3a7006.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

**编程规范推荐即使只有一条语句，也建议使用块语句。**

编程规范推荐即使只有一条语句，也建议使用块语句。

* **Code Snippet**

* ![Code Snippet](https://cdn.nlark.com/yuque/0/2018/png/101969/1542074542530-663130ab-a7d4-416f-9b84-7ed9fafdfc51.png?x-oss-process=image%2Fresize%2Cw_537%2Climit_0)

以下是一个简单的if条件判断语句的小程序，它判断一个整数是否是正数，运行程序后会在控制台输出相应的判断结果：

```csharp
using System;

namespace IfStatementExample
{
    class Program
    {
        static void Main(string[] args)
        {
            int num; // 定义一个整型变量num
            Console.Write("请输入一个整数：");
            num = Convert.ToInt32(Console.ReadLine()); // 读取用户输入的整数

            // 使用if语句判断num是否大于0
            if (num > 0)
            {
                Console.WriteLine("该数字为正数。");
            }
            else if (num == 0) // 如果num等于0，则输出该数为0
            {
                Console.WriteLine("该数字为0。");
            }
            else // 如果num小于0，则输出该数为负数
            {
                Console.WriteLine("该数字为负数。");
            }

            Console.ReadKey(); // 暂停程序，等待用户按下任意键结束
        }
    }
}
```

在这个程序中，我们使用了if语句对输入的整数进行了判断。如果输入的整数大于0，就表示它是一个正数，输出一条信息；如果输入的整数等于0，就输出这个数是0；如果输入的整数小于0，就表示它是一个负数，输出另一条信息。