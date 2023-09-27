```csharp
namespace GenericActionDelegate {
    internal class Program {
        static void Main(string[] args) {
            Action<string> sayName = Say;
            sayName.Invoke("Jiojio");
            sayName("Jingjing");

            Action<int> oneHunder = Mul;
            oneHunder.Invoke(45);
            oneHunder(23);

            Func<double, double, double> numSub= Sub;
            double res01 = numSub(56.7, 376);
            Console.WriteLine("res01 = {0}", res01);
        }
        
        //static void Say(string name) {
        //    Console.WriteLine("Hello, {0}",name);
        //}
        static void Say<T>(T name) {
            Console.WriteLine("Hi, {0}", name);
        }

        //static void Mul(int x) {
        //    Console.WriteLine("{0}de100倍是 {1}",x,(x*100));
        //}
        //static void Mul(T x) {//系统：这个T是从哪来的？？？？？
        static void Mul<T>(T x) {
            dynamic res = (dynamic)x * (dynamic)100;
            Console.WriteLine("{0}de100倍 = {1}", x, res);
        }

        //static double Sub(double x, double y) {
        //    return x - y;
        //}
        static T Sub<T>(T x, T y) {
            dynamic res = (dynamic)x - (dynamic)y;
            return res;
        }
    }
}
```

这段代码中，我们使用了泛型`Action`委托和泛型`Func`委托，以及泛型方法。

首先，我们定义了两个泛型的 `Action` 委托，一个接收 `string` 类型的参数 `sayName`，另一个接收 `int` 类型的参数 `oneHunder`。同时，我们还定义了一个带有两个参数和返回值的 `Func` 委托，接收两个双精度型参数 `numSub`，并返回一个双精度型结果。

接着，我们定义三个方法：

1. `Say` 方法用来打印向其中传递的参数，我们定制化了它，让它可以接收泛型参数 T，而不只是 `string` 类型的参数。
2. `Mul` 方法用来将传递的参数乘以 100 并输出结果，同样也是泛型的，可以接收不同类型的参数 T。
3. `Sub` 方法用来实现两个双精度型参数相减并返回结果，也是泛型方法。

最后，我们演示了这三个方法的功能，分别用 `Action` 和 `Func` 委托来调用它们，传递不同的参数。输出结果分别为：

```
Hi, Jiojio
Hi, Jingjing
45 de 100倍 = 4500
23 de 100倍 = 2300
res01 = -319.3
```

通过使用泛型委托和泛型方法，我们可以创造性地使不同类型的方法统一起来，更灵活地传递不同类型的参数。