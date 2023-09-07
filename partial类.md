#  partial 类的三大用途

## 减少派生类

学习类的继承时就提到过一个概念，“把不变的内容写在基类里，在子类里写经常改变的内容”。这就导致一个类中只要有经常改变的内容，我们就要为它声明一个派生类，如果改变的部分比较多，还得声明多个或多层派生类，导致派生结构非常复杂。

有 partial 类后，我们按照逻辑将类切分成几块，每块作为一个逻辑单元单独更新迭代，这些分块合并起来还是一个类。

## partial 类与 EF

使用 EF 时，EF 会自动创建映射 Book 的实体类。如果你在自动生成的 Book 实体类中声明方法，一会刷新 EF 实体时，你手写的代码将会被覆盖。

同时我们注意到 EF 创建的 Book 实体类是 partial 类，于是我们可以在别的位置声明 partial 类，添加方法。

***
```csharp
public partial class Book
{
    // 声明类 Book
    // partial 关键字表示该类可以分布在多个文件中定义

    public string Report()
    {
        // 定义方法 Report，返回类型为 string
        // 方法实现了一个将图书的 ID、名称和价格拼接成字符串的功能

        return $"#{ID} Name:{Name} Price:{Price}";
        // 返回拼接好的字符串，包含了图书的 ID、名称和价格
    }
}
```

以上代码定义了一个名为 Book 的 partial class，其中包含一个名为 Report 的方法。Report 方法将图书的 ID、名称和价格拼接成字符串，并返回该字符串。

输出结果将根据具体的实例化对象而变化。例如，假设有以下代码：

```csharp
Book book = new Book();
book.ID = 1;
book.Name = "Harry Potter";
book.Price = 29.99;

string report = book.Report();
Console.WriteLine(report);
```

输出结果将是：

```
#1 Name:Harry Potter Price:29.99
```

该结果是根据 Book 对象的属性值拼接而成的字符串。其中，ID 为 1，名称为 "Harry Potter"，价格为 29.99。


调用 Report()：

***
```csharp
static void Main(string[] args)
{
    // 创建一个名为 dbContext 的 BookstoreEntities 对象
    var dbContext = new BookstoreEntities();

    // 从 dbContext 中获取所有的图书信息
    var books = dbContext.Books;

    // 使用 foreach 循环遍历 books
    foreach (var book in books)
    {
        // 调用 Book 类的 Report 方法，返回当前图书的信息
        // 通过 Console.WriteLine 方法将图书信息输出到控制台
        Console.WriteLine(book.Report());
    }
}
```

以上代码使用 Entity Framework 框架获取图书店数据库中的所有图书信息。具体而言，程序通过 BookstoreEntities 对象的 Books 属性获取所有图书，并使用 foreach 循环遍历 books 集合。在循环中，调用 Book 类的 Report 方法，返回当前图书的信息，并将该信息通过 Console.WriteLine 方法输出到控制台。

输出结果将根据具体的数据库内容而变化。假设图书店中有三条记录，它们的 ID 分别为 1、2 和 3，名称分别为 "Book1"、"Book2" 和 "Book3"，价格分别为 10、20 和 30。则输出结果将类似于以下内容：

```
#1 Name:Book1 Price:10
#2 Name:Book2 Price:20
#3 Name:Book3 Price:30
```

该结果是将每条记录的 ID、名称和价格拼接而成的字符串，每条记录之间使用换行符分隔。


## partial 类与 WinForm、WPF、ASP.NET Core

partial 类还允许一个类的不同部分，使用不同的编程语言来编写。

**WinForm** 的 Designer 部分和后台代码部分都是用 C# 编写的：
![不同语言编写同一个类](https://cdn.nlark.com/yuque/0/2019/png/101969/1546825575265-268abc2c-5fb4-4ff2-9452-f79c97557e4f.png)

![未来趋势](https://cdn.nlark.com/yuque/0/2019/png/101969/1546825603098-7a11c971-3a28-4ef7-883a-7ea0b5e5af31.png)

WPF 的界面使用 XAML（最终会被编译成 C#），后台依然是 C#：
![C#](https://cdn.nlark.com/yuque/0/2019/png/101969/1546825779342-b7fcd787-25a0-47dd-9270-65b5e6c907df.png)

![Main](https://cdn.nlark.com/yuque/0/2019/png/101969/1546825803163-594ecb7e-c171-489f-abe8-d6b6a8ce0b92.png)

新建 ASP.NET Core MVC 项目，找到 Views\Home\Index.cshtml。
cshtml 最终一部分也将被编译为 C# 代码。