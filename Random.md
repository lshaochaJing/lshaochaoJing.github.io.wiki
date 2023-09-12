# Random

Random是C#中的一个标准类，用于生成伪随机数。它的基本语法如下：

```
var random = new Random();
int number = random.Next();
```

其中，`Random()` 是 Random 类的构造函数，`Next()` 是用于生成随机数的方法。

`Random()` 构造函数有多个重载版本，可以传递一个种子值作为参数，用于指定随机数的起点。如果没有指定种子值，则使用系统时钟作为种子值，以确保每次运行生成的随机数不同。

Random 类可以应用到很多场景，比如创建随机密码、随机生成测试数据、随机生成地图等等。一般来说，当需要生成一些受限制的数据，如在一定范围内生成随机数等，可以使用 Random 类。

需要注意的是，由于 Random 类生成的是伪随机数，它并不是真正的随机数，而是一组在计算机上看起来像随机的数字。如果使用 Random 类生成的随机数用于加密和安全性等方面的敏感性操作，可能会导致不安全的结果。因此，在使用 Random 类时需要注意安全性等问题。

可能出现的错误包括以下几种：

- **重复值问题**：由于 Random 类生成的是伪随机数，可能会存在生成的随机数出现重复的情况，特别是在生成大量随机数时。这会导致某些算法出现性能问题和不一致的结果，因此需要使用不同的技术来避免该问题，如使用 Guid 等。

- **预测性问题**：由于 Random 类使用伪随机数生成算法，可能会出现某些程序可以预测下一个随机数出现的情况。这可能导致某些安全性问题，如解密加密的消息，因此需要使用更安全的方法或类库。

- **线程安全问题**：由于 Random 类不是线程安全的，如果多个线程同时访问同一个 Random 实例，则可能会出现线程安全问题。这可以通过为每个线程创建独立的 Random 实例来避免。

解决以上问题的方法包括创建安全的伪随机数序列、避免使用 Random 类来处理具有高度敏感性的数据等。如果需要生成许多随机数或数据，最好使用计时器和加密服务等更安全和真随机的方法。

## 使用同一种子生成的随机数一样

以下是给以上代码添加注释的示例：

```csharp
// 创建两个 Random 实例并传递不同的种子值
Random r1 = new Random(1);
Random r2 = new Random(0);

// 分别使用 r1 和 r2 实例来生成随机数
Console.WriteLine(r1.Next(100) + ", " + r1.Next(100));      // 输出 24, 11
Console.WriteLine(r2.Next(100) + ", " + r2.Next(100));      // 输出 84, 75
```

以上代码创建了两个 Random 实例 `r1` 和 `r2` 并分别传递不同的种子值（1 和 0）。使用 `r1.Next(100)` 和 `r2.Next(100)` 来生成在 0 到 99 之间的随机数。

注意到在 `r1.Next(100)` 和 `r2.Next(100)` 方法调用的时候，虽然两次调用之间没有调用其他的方法，但是他们生成的随机数确是一式一样的。这是因为在创建 Random 实例的时候，两个种子值都是不同的，所以两个 Random 实例访问的是不同的随机数生成算法，也因此生成的随机数不会相互干扰。而在相同的 Random 实例中调用 Next 方法时，生成的随机数则是维持在同一个计算序列中，所以会出现两次调用之间生成相同的随机数的情况。

需要注意的是，在相同的种子值下，Random 实例生成的随机数序列将是相同的，因此如果需要创建多个独立且不相互干扰的随机数序列（例如多个独立的计算通道），则应该分别创建不同的 Random 实例。

## 默认使用系统时钟作为种子

这也导致下面代码中 r3 和 r4 的创建时间间隔过短，种子一样，生成的随机数也一样。

以下是给以上代码添加注释的示例：

```csharp
// 创建两个 Random 实例，使用系统时钟作为种子值
Random r3 = new Random();
Random r4 = new Random();

// 分别使用 r3 和 r4 实例来生成随机数
Console.WriteLine(r3.Next(100) + ", " + r3.Next(100));      // 输出两个 0-99 之间的随机数，例如 24, 11
Console.WriteLine(r4.Next(100) + ", " + r4.Next(100));      // 输出两个 0-99 之间的随机数，例如 53, 87
```

以上代码创建了两个 Random 实例 `r3` 和 `r4`，没有指定种子值，这时候系统时钟会被作为默认的种子值传入。接着，使用 `r3.Next(100)` 和 `r4.Next(100)` 方法来生成在 0 到 99 之间的随机数。

需要注意的是，如果创建了两个没有指定不同种子值的 Random 实例，则可能会出现由于种子值相同而导致生成的随机数也相同的问题。但是，由于此时种子值是系统时钟，因此生成的随机数通常是不相同的。虽然这种情况可能出现，但是在特定使用场景（如不需要精准控制的测试数据生成）中，也可以使用系统时钟作为默认的种子值。

在实际应用中，如果需要生成多个独立且不相互干扰的随机数序列，应该分别创建不同的 Random 实例并使用不同的种子值。

只要在 r3 和 r4 的创建过程中间隔一些耗时较长的操作就可以保证种子不一样，但这样做太麻烦了，我们用的更多的是下面的方案。

## 使用 Guid 作为种子

以下是给以上代码添加注释的示例：

```csharp
// 创建两个 Random 实例，使用不同的 Guid 哈希码作为种子值
Random r5 = new Random(Guid.NewGuid().GetHashCode());
Random r6 = new Random(Guid.NewGuid().GetHashCode());

// 分别使用 r5 和 r6 实例来生成随机数
Console.WriteLine(r5.Next(100) + ", " + r5.Next(100));      // 输出两个 0-99 之间的随机数，例如 24, 11
Console.WriteLine(r6.Next(100) + ", " + r6.Next(100));      // 输出两个 0-99 之间的随机数，例如 53, 87
```

以上代码创建了两个 Random 实例 `r5` 和 `r6`，通过调用 `Guid.NewGuid().GetHashCode()` 方法获取不同的 Guid 哈希码作为种子值。接着，使用 `r5.Next(100)` 和 `r6.Next(100)` 方法来生成在 0 到 99 之间的随机数。

这种方法可以确保每次运行生成的 Random 实例使用不同的种子值，从而生成独立的随机数序列。通过使用 Guid 哈希码作为种子值，可以在每次运行时都生成不同的种子值。

需要注意的是，虽然使用 Guid 的哈希码作为种子值可以确保生成的随机数序列是独立且不同的，但并不一定意味着生成的随机数是真正的随机数。因为 Random 类使用的是伪随机数生成算法。

最终的输出结果可能会因为不同运行环境和运行时条件的不同而产生变化，所以在你的运行结果中，a、b、c 和 d 的具体数值可能会与示例不同。


## 真随机数

Random 生成的随机数并不是真随机数，,NET 内置了 RandomNumberGenerator 用于生成真随机数。

以下是给以上代码添加注释的示例：

```csharp
// 创建一个随机数生成器实例
var rand = System.Security.Cryptography.RandomNumberGenerator.Create();

// 创建一个长度为 4 的字节数组
byte[] bytes = new byte[4];

// 用随机数生成器填充字节数组
rand.GetBytes(bytes);

// 将字节数组转换为整数，并输出结果
int randomInteger = BitConverter.ToInt32(bytes, 0);
Console.WriteLine("A cryptographically strong random integer: " + randomInteger);
```

以上代码使用 `System.Security.Cryptography.RandomNumberGenerator.Create()` 方法创建了一个随机数生成器实例 `rand`。接着，创建了一个长度为 4 的字节数组 `bytes`。然后，使用随机数生成器实例 `rand` 来填充字节数组 `bytes`。

最后，使用 `BitConverter.ToInt32(bytes, 0)` 方法将字节数组转换为一个整数，并将结果输出。

这段代码使用的是加密级别的随机数生成器 `System.Security.Cryptography.RandomNumberGenerator`，它提供了更强的随机性，适用于需要高度随机性和安全性的场景，例如密码学和安全敏感的应用程序。

输出结果将是一个由随机生成的整数组成的字符串，代表一个加密级别的随机数。由于生成的是真正的随机数，所以每次运行都会得到不同的结果。

PS：[RandomNumberGenerator vs RNGCryptoServiceProvider](https://stackoverflow.com/questions/12329760/randomnumbergenerator-vs-rngcryptoserviceprovider)
