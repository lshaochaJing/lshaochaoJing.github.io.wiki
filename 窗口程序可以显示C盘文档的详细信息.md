要实现你的需求，你可以按照以下方式修改/修补你的代码：

1. 在 `LoadDir` 方法中，你需要将目录内容添加到 `listView1` 控件中。在遍历子目录和子文件的循环中，调用 `AddListItem` 方法来添加列表项。

```csharp
private void LoadDir(DirectoryInfo dir)
{
    listView1.BeginUpdate();

    // 子目录
    DirectoryInfo[] subDirs = dir.GetDirectories();
    foreach (DirectoryInfo subDir in subDirs)
    {
        if ((subDir.Attributes & FileAttributes.Hidden) > 0)
        {
            continue; // 跳过隐藏目录
        }
        AddListItem(subDir.Name, subDir.LastAccessTime, "文件夹", -1);
    }

    // 子文件
    FileInfo[] subFiles = dir.GetFiles();
    foreach (FileInfo f in subFiles)
    {
        if ((f.Attributes & FileAttributes.Hidden) > 0)
        {
            continue; // 跳过隐藏文件
        }
        string ext = f.Extension.ToUpper(); // 后缀
        AddListItem(f.Name, f.LastAccessTime, ext, f.Length);
    }

    listView1.EndUpdate();
}
```

2. 在 `AddListItem` 方法中，你需要将详细信息添加到列表项的子项中。

```csharp
private void AddListItem(string label, DateTime time, string type, long size)
{
    // 判断是文件还是文件夹，使用不同的图标
    int imageIndex = 0;
    if (!type.Equals("文件夹"))
    {
        imageIndex = 1;
    }
    ListViewItem item = new ListViewItem(label, imageIndex);

    // 时间
    item.SubItems.Add(time.ToString("yyyy-MM-dd HH:mm"));

    // 类型
    item.SubItems.Add(type);

    // 文件大小
    string sizeStr = "";
    if (size < 0)
    {
        sizeStr = ""; // 不显示大小
    }
    else if (size < 1000)
    {
        sizeStr = $"{size} B";
    }
    else if (size < 1000000)
    {
        sizeStr = $"{size / 1000} KB";
    }
    else if (size < 1000000000)
    {
        sizeStr = $"{size / 1000000} MB";
    }
    item.SubItems.Add(sizeStr);

    listView1.Items.Add(item);
}
```

请记得在窗口的构造方法中，调用 `LoadDir` 方法来显示C盘文档的详细信息：

```csharp
public Form1()
{
    InitializeComponent();

    InitListView();

    // 列出C盘下的所有项
    LoadDir(new DirectoryInfo("c:\\"));
}
```

通过以上修改和修补，你的窗口程序应该可以显示C盘文档的详细信息了。