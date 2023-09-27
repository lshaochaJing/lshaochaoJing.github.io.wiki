```csharp
namespace GenericDelegateMethods {
    internal class Program {
        static void Main(string[] args) {
            // Func<int, int, int> fAddInt = Add;
            // int reInt = fAddInt.Invoke(34,56);
            // Console.WriteLine("reInt = {0}",reInt);

            // Func<double, double, double> fDouble = Add;
            // double reDou = fDouble(3.4, 56.7);
            // Console.WriteLine("reDou = {0}",reDou);

            // 什么是Lambda表达式？就是对于一些逻辑简单的方法不想去声明它，而是
            // 是在调用的地方，谁调用谁声明，并且是匿名的声明方法
            // Func<int, int, int> fuInt = (int a, int b) => { return a + b; };
            Func<int,int,int> fuInt = (a,b) => { return a + b; };
            int r01 = fuInt(23,67);
            Console.WriteLine("r01 = {0}", r01);
            
            // Func<double, double, double> fuDou = (double a, double b) => { return a - b; };
            Func<double,double,double> fuDou = (a, b) => {  return a - b; };
            double r02 = fuDou(23.6,678);
            Console.WriteLine("r02 = {0}", r02);

            /*Func<T, T, T> funcT = (a, b) => { return a * b; };
            var re001 = funcT(34,567);
            Console.WriteLine(re001);*/
            
            /*Func<T, T, T> funcT = (a, b) => { return (dynamic)(a * b); };
            T r001 = funcT(45,47);
            Console.WriteLine(r001);*/

            /*Func<T, T, T> funcT = (a, b) => { return (dynamic)a * b; };
            T re001 = funcT(34, 567);
            Console.WriteLine(re001);*/
            
            Func<int, int, int> funcT = (a, b) => { return a * b; };
            int re001 = funcT(34, 567);
            Console.WriteLine(re001);
        }
        // static int Add(int a, int b) {
        //     return a + b;
        // }

        // static double Add(double a, double b) {
        //     return a + b;
        // }
    }
}
```

在这段代码中，我们使用了泛型委托和Lambda表达式。

首先，我们注释掉了 `Add` 方法的调用，然后使用 `Func<>` 委托定义了两个匿名方法 `fuInt` 和 `fuDou`。这两个方法分别使用 lambda 表达式来实现整数相加和浮点数相减的功能。

接着，我们调用 `fuInt` 和 `fuDou` 方法来演示其功能，并将结果分别输出到控制台。

如果我们取消注释掉的部分代码，将会出现以下不同的情况：

1. 当使用 `Func<int, int, int> fAddInt = Add;` 和 `int reInt = fAddInt.Invoke(34,56);` 时，会调用 `Add` 方法实现整数相加的功能，并将结果赋值给 `reInt`，输出结果为 `reInt = 90`。
2. 当使用 `Func<double, double, double> fDouble = Add;` 和 `double reDou = fDouble(3.4, 56.7);` 时，会调用 `Add` 方法实现浮点数相加的功能，并将结果赋值给 `reDou`，输出结果为 `reDou = 60.1`。

通过注释的不同组合，我们可以观察到委托的灵活性。使用泛型委托可以使我们在不同类型的方法之间切换，根据需要传递不同类型的参数，并且可以方便地通过委托实现匿名方法。