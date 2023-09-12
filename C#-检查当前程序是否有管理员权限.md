# C# 检查当前程序是否有管理员权限

在 C# 中，许多操作需要管理员权限才能正常运行，例如修改系统设置、操作敏感文件等。在这些情况下，如果当前程序没有管理员权限，就会出现权限不足错误。因此，我们需要检查当前程序是否有管理员权限。

在 C# 中，可以通过以下方式检查当前程序是否有管理员权限：

```csharp
public static bool IsRunAsAdministrator()
{
    var identity = WindowsIdentity.GetCurrent();
    var principal = new WindowsPrincipal(identity);
    return principal.IsInRole(WindowsBuiltInRole.Administrator);
}
```

上述代码从当前线程获取 WindowsIdentity 对象，并将其传递给 WindowsPrincipal 对象，通过检查当前用户是否属于“管理员”用户组来判断当前程序是否有管理员权限。如果用户属于“管理员”用户组，则返回 true；否则返回 false。

在 Windows 操作系统中，不同用户登录时可能拥有不同的权限，因此为了确保程序正确运行，我们需要以管理员权限运行程序。可以在 Visual Studio 中设置“以管理员权限运行”以测试程序在管理员权限下运行时的行为。

在 Visual Studio 中，可以按照以下步骤设置程序以管理员权限运行：

1. 右键点击项目并选择“属性”。

2. 在“常规”选项卡下，单击“启动对象”下拉列表并选择“可执行文件”。

3. 在“启动对象”下方，单击“以管理员身份运行”复选框，然后单击“确定”按钮。

4. 点击“调试”菜单并选择“以管理员权限运行”，以以管理员权限启动程序进行测试。

通过这些方式，我们可以检查当前程序是否有管理员权限，并以管理员权限运行程序以确保程序正常运行。

***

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


