## Mock

现在的一个问题就是：为了进行测试，我们要不断的创建实现了接口的测试类，造成这些看上去很丑的类越来越多。
可以通过 Mock（模拟） Framework 来解决。

打开测试项目的 NuGet，搜索并安装 Moq（发音就是 Mock）。

```csharp
using Xunit;
using Moq;

namespace InterfaceExample.Tests
{
    // 定义 DeskFanTest 类，用于对 DeskFan 类进行单元测试
    public class DeskFanTest
    {
        // 定义一个 PowerLowerThanZero_OK 方法，用于对 DeskFan 类的 Work 方法进行单元测试（当电源输出小于等于0时）
        [Fact]
        public void PowerLowerThanZero_OK()
        {
            var mock = new Mock<IPowerSupply>();  // 创建一个 IPowerSupply 的模拟对象
            // 设置该模拟对象的 GetPower 方法返回值为 0
            mock.Setup(ps => ps.GetPower()).Returns(() => 0);
            var fan = new DeskFan(mock.Object);  // 将模拟对象传递给 DeskFan 的构造函数
            var expected = "Won't work.";  // 期望输出的结果
            var actual = fan.Work();  // 实际输出的结果
            Assert.Equal(expected, actual);  // 判断期望和实际输出的结果是否相等
        }

        // 定义一个 PowerHigherThan200_Warning 方法，用于对 DeskFan 类的 Work 方法进行单元测试（当电源输出大于200时）
        [Fact]
        public void PowerHigherThan200_Warning()
        {
            var mock = new Mock<IPowerSupply>();  // 创建一个 IPowerSupply 的模拟对象
            // 设置该模拟对象的 GetPower 方法返回值为 220
            mock.Setup(ps => ps.GetPower()).Returns(() => 220);
            var fan = new DeskFan(mock.Object);  // 将模拟对象传递给 DeskFan 的构造函数
            var expected = "Warning";  // 期望输出的结果
            var actual = fan.Work();  // 实际输出的结果
            Assert.Equal(expected, actual);  // 判断期望和实际输出的结果是否相等
        }
    }
}
```

以上代码为使用 Moq 框架进行单元测试的代码。Mock 类为我们创建了一个 IPowerSupply 接口的模拟对象，用于模拟电源的输出值。

在单元测试中，我们分别创建了一个模拟对象，并使用 mock.Setup() 方法来设置模拟对象的 GetPower 方法的返回值为0 和 220。然后，我们将模拟对象传递给 DeskFan 对象的构造函数，执行其 Work 方法，并通过 Assert.Equal() 方法检查 Work 方法实际输出的结果与期望输出的结果是否一致。

如果单元测试通过，会输出“测试通过”，否则输出错误信息。使用 Moq 框架进行单元测试可以更方便地对接口进行模拟，使得测试更加灵活和可控。