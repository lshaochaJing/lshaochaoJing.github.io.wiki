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