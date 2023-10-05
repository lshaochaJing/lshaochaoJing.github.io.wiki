一个合格的程序员需要做到：会看书/文档；练习敲代码；学会使用搜索引擎解答疑惑。

["箭头代码"的解决方案](https://mp.weixin.qq.com/s/rRlV_sresmxGDFt8RMFraQ)

我并非第一个提到这种现象的人。实际上，这种深层次嵌套的代码甚至有一个名称。几十年前，Jeff Atwood 就为这种代码风格创造了 ([[箭头代码]](https://blog.codinghorror.com/flattening-arrow-code/)) 这个术语。

* [静态构造器](https://www.bilibili.com/video/BV13b411b7Ht?t=2505.3&p=23)，静态构造器可以用来初始化/声明静态属性
* F12可以访问类的源代码，“Ctrl + -”可以从源代码处返回
* 全局变量叫字段，是放在类体里边的；局部变量是放在方法体里边的。
* "Ctrl + L"剪切一整行 或“Ctrl + X/x”
* 完整声明完整属性：propfull + (double)Tab；简略声明属性：prop + (double)Tab
* 快速生成索引器：ind + (double)Tab
* 快速生成构造器：“ctor +(double)Tab”
* 使用圆括号()，可以增加代码的可读性
* 如何将代码对齐？**Ctrl+K+D（三个键同时按下）**
* 把光标放置在花括号附近，按住 "Ctrl + }", 就可以实现在对应的花括号之间来回跳转  
* Ctrl + D/d :赋值并另起一行粘贴；
* 快速生成for循环语句：for + (double)Tab，如果你继续按Tab键，光标就会在循环变量以及控制循环次数变量这两处来回跳转。

***
* 以后请注意，我们在使用委托时，都是使用委托类型的变量像一个方法一样去调用。


一个类只能**继承于/自**一个基类，而一个类可以**实现**多个基接口。

![各类操作符](https://cdn.nlark.com/yuque/0/2018/png/101969/1542070850082-08fb9a53-a161-47f5-a4de-d91117fc4b3a.png?x-oss-process=image%2Fresize%2Cw_750%2Climit_0)

### 基本命名规范

>  变量名都用驼峰法 Camel
> 1.    首字母小写，后续单词首字母大写
> 1.    例：apple smallApple

>  方法、类、名称空间都用帕斯卡 Pascal
> 1.    每个单词的首字母都大写
> 1.    例：Apple SmallApple

方法名应该是动词或动词短语，例如 Today 错，GetToday 对。


### 静态成员与实例成员

> *  静态（Static）成员在语义上表示它是“类的成员”
>   *   物体固有的性质，隶属于某个类

> *  实例（非静态）成员在语义表示它是“对象的成员”
>   *   实例成员是属于对象的，而非类

> *  绑定（Binding）指的是编译器如何把一个成员与类或对象关联起来
>   *   不可小觑的 . 操作符 —— 成员访问操作符

![哦豁](https://cdn.nlark.com/yuque/0/2018/png/101969/1541984647225-de93cc58-a356-4b21-a107-f8b62bb5c8cc.png?x-oss-process=image%2Fresize%2Cw_709%2Climit_0)

![我会等](https://cdn.nlark.com/yuque/0/2018/png/101969/1541984661077-f704e705-1d17-409d-b681-06e68db33c44.png?x-oss-process=image%2Fresize%2Cw_538%2Climit_0)

### 绑定分为“早绑定”和“晚绑定”

1.  早绑定 编译器在编译时就知道成员是隶属于类还是隶属于类的对象
1. >  晚绑定 编译器不管，由程序员决定程序运行起来后一个成员（方法或属性）是隶属于类还是某个对象
1. >    有晚绑定的语言一般叫做动态语言，例如 JavaScript

## 循环与递归

```csharp


using System;

class Program
{
    static void Main(string[] args)
    {
        //调用方法循环输出1-10
        Text text01 = new Text();
        text01.ForPrint(1, 10);
        Console.WriteLine();
        text01.DiGuiPrint(1, 22);

        //new other
        Text text002 = new Text();
        text002.FangPrint(68, 77);
        Console.WriteLine();

        //new new other
        Text text003 = new Text();
        text003.DiaoYonMyself(13, 23);
        Console.WriteLine();
    }
}

class Text
{
    // 使用for循环打印指定范围的数字
    public void ForPrint(int begNum, int endNum)
    {
        for (int i = begNum; i <= endNum; i++)
        {
            Console.Write(i + "\t");
        }
        Console.WriteLine();
    }

    // 使用for循环倒序打印指定范围的数字
    public void FangPrint(int begNum, int endNum)
    {
        for (int i = endNum; i >= begNum; i--)
        {
            Console.Write(i + "\t");
        }
        Console.WriteLine();
    }

    // 使用递归方式累加输出指定范围的数字
    public void DiGuiPrint(int begNum, int endNum)
    {
        int res = 0; // 用于存放累加结果的变量
        for (int i = begNum; i <= endNum; i++)
        {
            res = Add(res, i); // 调用Add方法累加
        }
        Console.WriteLine(res);
    }

    // 将两个数相加的方法
    public int Add(int num1, int num2)
    {
        return num1 + num2;
    }

    // 使用递归方式从大到小打印指定范围的数字
    public void DiaoYonMyself(int begNum, int endNum)
    {
        if (endNum == begNum)
        {
            Console.Write(endNum + "\t");
        }
        else
        {
            Console.Write(endNum + "\t");
            DiaoYonMyself(begNum, endNum - 1); // 递归调用自己，传入新的endNum值

        }
        Console.WriteLine();
    }
}
```

在 `Add` 方法中，我将参数名 `num` 修改为 `num1`，并加入了另一个参数 `num2`，用于存放要累加的数字。此外，在 `DiGuiPrint` 方法中，我修正了递归调用的方式，传入了正确的 `endNum-1`。整个代码逻辑更加清晰和易读。
