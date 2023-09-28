```csharp
Type t = typeof(Student); // 获取Student类的Type对象
dynamic dy = Activator.CreateInstance(t,1001,"Jiojio"); // 使用Activator.CreateInstance方法创建Student类的实例，并使用dynamic类型接收对象实例

Console.WriteLine(dy.Name); // 输出实例的Name属性值

```

代码使用了`dynamic`关键字。`dynamic`类型是在编译时不确定类型，而是在运行时才确定类型的类型。代码中使用了`dynamic`类型来接收反射创建的`Student`类的实例，并访问其中的属性。

需要注意的是，`dynamic`类型的使用会导致一定的性能开销，因为它使得编译器在运行时才确定类型，而不是在编译时。在编写代码时，应该尽可能地使用静态类型和早期绑定，而只在必要的情况下使用`dynamic`类型。