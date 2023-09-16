除了在 C# 编程中作为实例化对象的操作符之外，`new` 关键字在其他场景下还有以下用法：

1. 使用 `new` 关键字定义构造函数：
   在类中，可以使用 `new` 关键字定义构造函数，用于初始化对象的状态。构造函数用于在对象创建时执行特定的初始化操作。

   示例：
   ```csharp
   public class Person {
       public string Name { get; set; }

       public Person() {
           Name = "Unknown";
       }

       public Person(string name) {
           Name = name;
       }
   }

   // 使用构造函数创建对象
   Person p1 = new Person();   // Name is "Unknown"
   Person p2 = new Person("Alice");   // Name is "Alice"
   ```

2. 在数组初始化时使用 `new` 关键字：
   在创建数组对象时，需要使用 `new` 关键字来指定数组的类型和长度。

   示例：
   ```csharp
   // 创建数组对象并初始化值
   int[] numbers = new int[] { 1, 2, 3, 4, 5 };

   // 创建空数组对象
   string[] names = new string[5];
   ```

3. 在委托中使用 `new` 关键字：
   在定义委托类型时，可以使用 `new` 关键字创建委托实例，并将其绑定到具体的方法。

   示例：
   ```csharp
   delegate void MyDelegate(string message);

   class Program {
       static void Main() {
           MyDelegate d = new MyDelegate(Console.WriteLine);
           d("Hello, world!");
       }
   }
   ```

   在这个示例中，通过使用 `new` 关键字创建了一个 `MyDelegate` 委托实例，并将其绑定到 `Console.WriteLine` 方法，当调用委托时，实际上是调用了绑定的方法。

总结一下，`new` 关键字在 C# 编程中除了用于实例化对象之外，还可用于定义构造函数、创建数组对象以及在委托中创建委托实例。
