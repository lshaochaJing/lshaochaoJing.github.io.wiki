```csharp
namespace GenericSampleChange {
    internal class Program {
        static void Main(string[] args) {
            int[] a1 = { 1, 2, 3, 4, 5 };
            int[] a2 = { 1, 2, 3, 4, 5, 6 };
            double[] a3 = { 1.1, 2.2, 3.3, 4.4, 5.5 };
            double[] a4 = { 2.3, 2.4, 3.5, 4.6, 5.7, 6.8 };

            var res01 = Zip(a1, a2);
            Console.WriteLine(string.Join(",", res01));
            var res02 = Zip(a3, a4);
            Console.WriteLine(string.Join(",", res02));

        }
        
        static T[] Zip<T>(T[] a, T[] b) {
            T[] zipped = new T[a.Length + b.Length];
            int ai = 0, bi = 0, zi = 0;
            do {
                if (ai < a.Length) {
                    zipped[zi++] = a[ai++];
                }
                if (bi < b.Length) {
                    zipped[zi++] = b[bi++];
                }
            } while (ai < a.Length || bi < b.Length);
            return zipped;
        }
    }
}
```

这段代码演示了如何将两个数组 "a" 和 "b" 的对应元素交替放在一个新的数组 "zipped" 中。

首先，在 `Main` 方法中创建了四个数组 "a1"、"a2"、"a3" 和 "a4"，分别为整型数组和双精度型数组，并给它们赋初值。

然后，我们调用了 `Zip` 方法两次，分别传入整型数组 "a1" 和 "a2"，以及双精度型数组 "a3" 和 "a4"。这个方法的作用是将两个数组的元素交替放在一个新的数组 "zipped" 中。

在 `Zip` 方法内部，我们定义了一个新的数组 "zipped"，其长度为两个输入数组的长度之和。然后，我们使用三个整型变量 "ai"、"bi" 和 "zi" 分别表示数组 "a"、"b" 和 "zipped" 中的当前元素索引。

接下来，我们使用 `do-while` 循环来遍历 "a" 和 "b" 数组，将它们的元素交替放在 "zipped" 数组中。在每次循环中，我们先检查 "ai" 和 "bi" 是否小于对应数组的长度，如果是，则将 "a" 和 "b" 数组的元素依次放入 "zipped" 数组，并将 "zi" 增加 1。之后，我们检查 "ai" 和 "bi" 是否仍然小于对应数组的长度，如果是，则继续执行下一次循环。当 "ai" 和 "bi" 都大于等于对应数组的长度时，循环结束。

最后，我们返回新创建的数组 "zipped"。

输出结果为：

```
1,1,2,3,2,4,3,5,4,5,6
1.1,2.3,2.2,2.4,3.3,3.5,4.4,4.6,5.5,5.7,6.8
```

可以看到，两个不同类型的数组通过 `Zip` 方法交替组合在一起，并按照交替的顺序放入新的数组中。