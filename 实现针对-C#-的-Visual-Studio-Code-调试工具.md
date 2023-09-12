# [实现针对 C# 的 Visual Studio Code 调试工具](https://learn.microsoft.com/zh-cn/training/modules/implement-visual-studio-code-debugging-tools/)

## 学习目标

在本模块中，你将学习以下内容：

  * 为 C# 程序配置 Visual Studio Code 调试器。
  * 创建断点并单步调试代码以隔离问题。
  * 检查任何执行步骤中的程序状态。
  * 使用调用堆栈以查找异常的来源。

 最终，你将能够使用调试器工具有效地隔离代码 bug，并且不再需要依赖于 Console.WriteLine。

[检查 Visual Studio Code 调试器接口](https://learn.microsoft.com/zh-cn/training/modules/implement-visual-studio-code-debugging-tools/2-examine-visual-studio-code-debugger)

### 应谨记以下几个重要事项：

* Visual Studio Code 用户界面可用于配置、启动和管理调试会话。 launch.json 文件包含应用程序的启动配置。
* 使用“运行”菜单，可以轻松地访问分为六个部分的常见运行和调试命令。
* 使用“运行和调试”视图，可访问运行时工具，包括“运行和调试”控制面板。 “运行和调试”视图的各个部分是“变量”、“监视”、“调用堆栈”和“断点”。
* “调试”工具栏在应用程序运行时提供执行控件，例如暂停/继续、单步跳过、单步执行、单步跳出、重启和停止。
* 调试控制台用于显示来自调试器的消息。 调试控制台还可以显示应用程序的控制台输出。

## 调试器和应用程序交互

代码调试器可用于暂停和恢复代码执行、检查变量状态，甚至更改在运行时分配给变量的值。调试器有权访问应用程序的运行时环境和可执行代码。

