## [NuGet](https://www.nuget.org/) 简介

引用 DLL 时，你没有源代码，几乎可以说是“蒙着眼睛引用类库”。这是很危险的！特别是对于大型的项目。
 
有了 NuGet 后，你只需选择要引用的包，NuGet 会自动帮你对 DLL 引用进行管理。

注：不要忽视 NuGet 的重要性，以后每当你需要找工具库时，第一要做的就是来 NuGet 搜索一下（第二当然就是去 GitHub 搜啦）。


## 复习笔记

C# 程序员找类库的最好方法是根据关键字去 [NuGet](https://www.nuget.org/) 搜索。

## 项目引用（白盒引用，有源代码）

一个项目隶属于不同的 Solution，称为 Project 重用。

**Debug 时一定要找到 Root cause！不要找到了表象就在那打补丁，要深入到问题的底层**