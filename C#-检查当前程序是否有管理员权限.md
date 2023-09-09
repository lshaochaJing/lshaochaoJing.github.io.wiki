# C# 检查当前程序是否有管理员权限

注释已添加在代码中：
```
using System.Security.Principal;

bool isElevated;
using (WindowsIdentity identity = WindowsIdentity.GetCurrent()) // 获取当前用户的身份
{
    WindowsPrincipal principal = new WindowsPrincipal(identity); // 使用身份创建 WindowsPrincipal 对象
    isElevated = principal.IsInRole(WindowsBuiltInRole.Administrator); // 检查当前用户是否是管理员角色
}

// 简短版
static bool IsElevated => new WindowsPrincipal(WindowsIdentity.GetCurrent()).IsInRole(WindowsBuiltInRole.Administrator);
```

以上代码用于检查当前用户是否具有管理员权限。

实现的过程如下：
1. 通过 `WindowsIdentity.GetCurrent()` 获取当前用户的身份；
2. 使用 `WindowsIdentity` 创建 `WindowsPrincipal` 对象，用于进行角色检查；
3. 使用 `WindowsBuiltInRole.Administrator` 角色来检查当前用户是否是管理员；
4. 将结果存储在 `isElevated` 变量中。

测试代码运行结果：由于权限相关的验证需要在适当的环境中运行，所以无法提供具体运行结果。你可以在适当的环境中运行这段代码来检查当前用户是否具有管理员权限。


