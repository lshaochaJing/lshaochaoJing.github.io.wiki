# continue 语句

continue 语句启动最接近的封闭continue（即 for、foreach、while 或 do 循环）的新迭代，如以下示例所示：

```csharp
for (int i = 0; i < 5; i++)
{
    Console.Write($"Iteration {i}: ");

    // 如果 i 小于 3，则跳过当前循环迭代
    if (i < 3)
    {
        Console.WriteLine("skip");
        continue;
    }

    // 如果 i 大于等于 3，则执行下面的代码
    Console.WriteLine("done");
}

// Output:
// Iteration 0: skip
// Iteration 1: skip
// Iteration 2: skip
// Iteration 3: done
// Iteration 4: done
```

在这段代码中，使用`for`循环迭代5次，变量`i`的值从0开始递增。在每次迭代中，打印当前迭代次数。

如果`i`小于3，则输出"skip"，并且通过`continue`语句跳过当前迭代，直接进行下一次迭代。

如果`i`大于等于3，则输出"done"，并继续执行下面的代码。

最终的输出结果是根据迭代次数决定的，前3次迭代输出"skip"，后面2次迭代输出"done"。

这是因为在第3次迭代之前，`i`的值小于3，所以连续执行了3次跳过操作。从第3次迭代开始，`i`的值大于等于3，所以执行了两次"done"输出。

注释已添加在代码中。

在C#中，我们使用continue语句来跳过一个循环的当前迭代。当我们的程序遇到continue语句时，程序会移动到循环的末尾并执行测试条件（在for循环的情况是update语句）。

continue的语法是：

```csharp
continue;
```

在我们学习continue前，请先确保已学习过：

for循环

while循环

if...else

### 示例1：for循环中使用continue

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Drawing;
using System.Windows.Forms;

namespace continue_with_for_Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 使用 for 循环迭代 5 次
            for (int i = 1; i <= 5; i++)
            {
                // 如果 i 等于 3，则跳过当前循环迭代
                if (i == 3)
                {
                    continue;
                }
                
                // 如果 i 不等于 3，则输出 i 的值
                Console.WriteLine(i);
            }
        }
    }
}
```

这段代码定义了一个名为`Program`的类，其中定义了一个名为`Main`的静态方法。

在`Main`方法中，使用`for`循环迭代5次，变量`i`的值从1开始递增。

在每次迭代时，如果`i`等于3，则通过`continue`语句跳过当前迭代，直接进行下一次迭代；否则，输出`i`的值。

由于判断条件`i==3`只在循环迭代时成立1次，所以输出结果为：1、2、4、5。即输出结果不包含3这个数。

需要先导入`System`、`System.Collections.Generic`、`System.Linq`、`System.Text`等命名空间。

在上面的示例中，我们使用for循环来打印1至5的数字；

然而，数字3没有打印；

这是因为当数值是3的时候，continue语句会被执行。

```csharp
// 如果 i 等于 3，则跳过当前循环迭代
if (i == 3)
{
   continue;
}
```
这会略过当前的循环迭代，移动程序的控制权至update语句。因此，数值3没有打印出来。

**注：continue语句一般用于if...else语句中；**

### 示例：while循环中使用continue

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Drawing;
using System.Windows.Forms;

namespace continue_with_while_Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 初始化变量 i 为 0
            int i = 0;
            
            // 使用 while 循环迭代
            while (i < 5)
            {
                // 将 i 的值增加 1
                i++;
                
                // 如果 i 等于 3，则跳过当前循环迭代
                if (i == 3)
                {
                    continue;
                }
                
                // 如果 i 不等于 3，则输出 i 的值
                Console.WriteLine(i);
            }
        }
    }
}
```

这段代码定义了一个名为`Program`的类，其中定义了一个名为`Main`的静态方法。

在`Main`方法中，首先将变量`i`初始化为0。

然后使用`while`循环迭代，条件为`i`小于5。在每次迭代中，将变量`i`的值增加1。

如果`i`的值等于3，则通过`continue`语句跳过当前循环迭代，直接进行下一次迭代。

如果`i`的值不等于3，则输出`i`的值。

最终的输出结果为：1、2、4、5。即输出结果不包含3这个数。

 这里，我们在while循环里面使用了continue语句。类似于先前的示例，当数值i是3时，continue语句被执行了。

因此，3没有打印在屏幕上。

[while..continue](https://img2022.cnblogs.com/blog/1005952/202207/1005952-20220726224537571-1184142787.png)

**嵌套循环中使用continue**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Drawing;
using System.Windows.Forms;

namespace Nested_with_continue_Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 初始化变量 sum 的值为 0
            int sum = 0;

            //外部循环, i 变量从 1 开始，并且每次递增 1，当 i 大于 3 时退出循环。
            for (int i = 1; i <= 3; i++)
            {
                //内部循环, j 变量从 1 开始，并且每次递增 1，当 j 大于 3 时退出循环。
                for (int j = 1; j <= 3; j++)
                {
                    // 如果 j 的值等于 2，则跳过当前循环迭代
                    if (j == 2)
                    {
                        continue;
                    }

                    // 如果 j 的值不等于 2，则输出 i 和 j 的值
                    Console.WriteLine("i = {0},j = {1}", i, j);
                }
            }
        }
    }
}
```

这段代码定义了一个名为`Program`的类，其中定义了一个名为`Main`的静态方法。

在`Main`方法中，首先定义了一个名为`sum`的变量，并将其值初始化为0。

然后，使用嵌套的`for`循环迭代。外部循环的变量`i`从1开始递增，当`i`大于3时退出循环，内部循环的变量`j`从1开始递增，当`j`大于3时退出循环。

在内部循环中，如果`j`的值等于2，则通过`continue`语句跳过当前迭代，直接进行下一次迭代。

如果`j`的值不等于2，则输出当前迭代的`i`和`j`的值。

最终输出结果为：

```
i = 1, j = 1
i = 1, j = 3
i = 2, j = 1
i = 2, j = 3
i = 3, j = 1
i = 3, j = 3
```

即输出结果不包含内部循环中`j`等于2时的情况。

 在上面的示例中，我们在内部循环的for语句中使用了continue；

这时，当j == 2时，continue语句会被执行。

因此，j = 2的值会被忽略。

**foreach循环中使用continue**

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Drawing;
using System.Windows.Forms;

namespace Foreach_continue_Demo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 定义一个名为 num 的整型数组，并赋值为 {1, 2, 3, 4, 5}
            int[] num = { 1, 2, 3, 4, 5 };

            // 使用 foreach 循环遍历数组 num
            foreach (int number in num)
            {
                // 如果当前遍历到的数字等于 3，则跳过当前迭代
                if (number == 3)
                {
                    continue;
                }

                // 输出当前遍历到的数字
                Console.WriteLine(number);
            }
        }
    }
}
```

这段代码定义了一个名为`Program`的类，其中定义了一个名为`Main`的静态方法。

在`Main`方法中，定义了一个名为`num`的整型数组，并赋值为`{1, 2, 3, 4, 5}`。

使用`foreach`循环遍历数组`num`，在每次迭代中，如果当前遍历到的数字等于3，则通过`continue`语句跳过当前迭代。

否则，输出当前遍历到的数字。

最终的输出结果为：

```
1
2
4
5
```

即输出结果不包含数组中的数字3。

在上面的示例中，我们创建了一个数组：1，2，3，4，5.在这里，我们用foreach循环打印数组中的每个元素。

然而，这个循环没有打印数值3.这是因为当数值等于3的时候，会执行continue语句。
```csharp
if (number == 3) {
  continue;
}
```
因此，迭代的打印语句会跳过。










