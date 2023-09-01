检测类型元数据（Metadata）。

***
// Metadata
var t = typeof(int);
Console.WriteLine(t.Namespace);
Console.WriteLine(t.FullName);
Console.WriteLine(t.Name);

int c = t.GetMethods().Length;
Console.WriteLine(c);
foreach (var m in t.GetMethods())
{
    Console.WriteLine(m.Name);
}
***

![typeof](https://cdn.nlark.com/yuque/0/2018/png/101969/1542071068098-859ffb89-89cc-4ee4-ba4e-f2e8f8d3ba9b.png?x-oss-process=image%2Fresize%2Cw_186%2Climit_0)

在C#中，`typeof` 是一个操作符，用于返回指定类型的 `System.Type` 对象。

使用 `typeof` 操作符的语法如下：

***

```csharp
typeof(TypeName)
```

***

其中，`TypeName` 是要获取类型的名称，可以是任何有效的类型，例如类、接口、结构体等。

注意事项和使用场景如下：

1. `typeof` 操作符返回的是 `System.Type` 类型的对象，它表示了指定类型的元数据。可以使用 `Type` 对象进行许多操作和查询，比如获取类型的名称、成员、属性等信息。
2. `typeof` 操作符是在编译时确定类型，所以不能使用变量或表达式作为参数。
3. `typeof` 操作符适用于静态类型，即在编译时已知的类型。如果需要获取实例对象的类型，可以使用对象的 `GetType()` 方法。
4. `typeof` 操作符通常用于反射、泛型编程和获取类型信息的场景。

以下是一些使用 `typeof` 操作符的示例：

***

```csharp
// 获取类型的元数据
Type intType = typeof(int);
Type stringType = typeof(string);

// 反射操作
MethodInfo methodInfo = typeof(MyClass).GetMethod("MethodName");

// 泛型编程
List<int> list = new List<int>();
Type listType = list.GetType().GetGenericTypeDefinition();

// 获取类型的名称
Console.WriteLine(intType.Name);  // 输出：Int32
Console.WriteLine(stringType.Name);  // 输出：String
```

***

需要注意的是，`typeof` 操作符用于获取类型信息，而不是类型的实例。如果需要操作或查询实例的类型信息，应使用对象的 `GetType()` 方法。