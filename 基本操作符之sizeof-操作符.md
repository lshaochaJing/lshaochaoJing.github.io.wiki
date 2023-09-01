### sizeof 操作符
sizeof 用于获取对象在内存中所占字节数。 
注意：

1. 默认情况下 sizeof 只能获取结构体类型的实例在内存中的字节数
  ○ int、uint、double 可以
  ○ string、object 不行
2. 非默认情况下，可以使用 sizeof 获取自定义结构体类型的大小，但需要把它放在不安全的上下文中

需要在“项目属性”里面开启“允许不安全代码”。 

![unsafe](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071413076-c6f4f278-afd4-4794-a569-8466f63ed907.png?x-oss-process=image%2Fresize%2Cw_677%2Climit_0)

以下是给出的注释和代码的结果：

```csharp
class Program
{
    static void Main(string[] args)
    {
        var x = sizeof(int);  // 获取 int 类型的字节大小
        Console.WriteLine(x);  // 输出 x 的值为 4，即 int 类型的大小为 4 字节

        unsafe
        {
            int y = sizeof(Student);  // 获取 Student 结构体的字节大小
            Console.WriteLine(y);  // 输出 y 的值为 12，即 Student 结构体的大小为 12 字节
        }
    }
}

struct Student
{
    int ID;
    long Score;
}
```

代码的输出结果为：

```
4
12
```

其中，int 类型的大小为 4 字节，Student 结构体的大小为 12 字节。

**注：int 字节数为 4，long 字节数为 8。但 sizeof(Student) 结果是 16。**

sizeof 操作符在 C# 中的使用基本语法如下：

```csharp
sizeof(<类型>)
```

其中 `<类型>` 是指定的类型，可以是值类型、引用类型或者指针类型。

sizeof 操作符的使用场景如下：

1. 获取值类型的大小：可以通过 sizeof 操作符获取值类型（如 int、float、struct 等）的字节大小。
2. 用于指针类型：可以使用 sizeof 操作符获取指针类型的大小。

需要注意的问题如下：

1. sizeof 操作符只能用于值类型、引用类型或者指针类型，而不能用于表达式、方法或其他语言元素。
2. sizeof 操作符返回的是指定类型所占用的字节大小，而不是实际的变量的大小。
3. 使用 sizeof 操作符的代码需要在 unsafe 代码块中进行，在编译时需要启用 "不安全"（unsafe）选项。
4. sizeof 操作符无法获取引用类型占用的大小，因为引用类型的大小在不同的环境中可能不同。
5. sizeof 操作符的返回值是一个常量，因此在编译时就可以确定。