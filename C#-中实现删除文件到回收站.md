# C# 中实现删除文件到回收站

常用的 [File.Delete](https://docs.microsoft.com/en-us/dotnet/api/system.io.file.delete?view=net-5.0#examples) 是直接将文件彻底删除。

在网上找了一阵后，找到了下面这个借助 VB 的解决方法。

1、在项目里面引用 Microsoft.VisualBasic：

![ Microsoft.VisualBasic](https://cdn.nlark.com/yuque/0/2020/png/101969/1608269442534-c17eaaf3-029d-4049-90e3-2c64570981b8.png)

2、using Microsoft.VisualBasic.FileIO;

3、使用 [FileSystem.DeleteFile](https://docs.microsoft.com/en-us/dotnet/api/microsoft.visualbasic.fileio.filesystem.deletefile?view=net-5.0#Microsoft_VisualBasic_FileIO_FileSystem_DeleteFile_System_String_Microsoft_VisualBasic_FileIO_UIOption_Microsoft_VisualBasic_FileIO_RecycleOption_)

注释已添加在代码中：
```
FileSystem.DeleteFile(filePath, UIOption.OnlyErrorDialogs, RecycleOption.SendToRecycleBin);
```

以上代码用于删除指定的文件，并将文件发送到回收站。

实现的过程如下：
1. `FileSystem.DeleteFile()` 方法用于删除指定的文件；
2. `filePath` 参数是要删除的文件的路径；
3. `UIOption.OnlyErrorDialogs` 参数指定只显示错误对话框，而不显示其他对话框；
4. `RecycleOption.SendToRecycleBin` 参数指定要将删除的文件发送到回收站。

测试代码运行结果：该部分代码无法直接运行和测试，需要在适当的环境中使用该方法删除指定的文件，并根据操作结果进行判断。

***

在 C# 中，可以通过使用 Shell32 COM 组件来实现将文件移动到回收站的操作。以下是实现该操作的示例代码：

```csharp
using System;
using System.IO;
using Shell32;

class Program
{
    static void Main()
    {
        string filePath = "C:\\path\\to\\file.txt"; // 要删除的文件路径

        MoveToRecycleBin(filePath);

        Console.ReadLine();
    }

    static void MoveToRecycleBin(string filePath)
    {
        // 验证文件是否存在
        if (!File.Exists(filePath))
        {
            Console.WriteLine("文件不存在");
            return;
        }

        // 使用 Shell COM 组件进行操作
        Shell shell = new Shell();
        Folder recycleBin = shell.NameSpace(10);

        FolderItem file = recycleBin.ParseName(filePath);
        if (file != null)
        {
            recycleBin.MoveHere(file, 0x1); // 0x1 表示直接删除到回收站，而不是提示确认
            Console.WriteLine("文件已成功移动到回收站");
        }
        else
        {
            Console.WriteLine("无法将文件移动到回收站");
        }
    }
}
```

在上述代码中，我们首先通过检查文件是否存在来确保要删除的文件存在。然后，使用 Shell32 COM 组件进行操作。我们创建了一个 Shell 对象，然后通过 NameSpace(10) 方法获取回收站的文件夹对象。接下来，使用回收站的 ParseName 方法获取要删除的文件的 FolderItem 对象。最后，使用 MoveHere 方法将文件移动到回收站。

需要注意的是，移动文件到回收站时可能会出现一些特殊情况，如文件正在被其他进程占用或是访问权限受限。在这种情况下，可能无法成功将文件移动到回收站。因此，在实际使用时，建议在操作前进行适当的错误处理和异常捕获。

运行示例代码后，如果文件存在且成功移动到回收站，控制台将会输出"文件已成功移动到回收站"。