# 数组

参考：
[C# 数组](https://blog.csdn.net/csdnsixsixsix/article/details/131185084)

[C#中的数组](https://blog.csdn.net/H_JH123/article/details/121006496)


在C#中，一维数组和二维数组是两种常见的数组类型。它们的基本语法和使用方式如下：

一维数组：
```csharp
// 定义一个包含5个整数的一维数组
int[] arr1 = new int[5];

// 定义并初始化一个包含5个整数的一维数组
int[] arr2 = new int[] { 1, 2, 3, 4, 5 };

// 定义并初始化一个包含5个整数的一维数组，简化写法
int[] arr3 = { 1, 2, 3, 4, 5 };

// 遍历一维数组
for (int i = 0; i < arr3.Length; i++)
{
    Console.WriteLine(arr3[i]);
}
```

二维数组：
```csharp
// 定义一个包含3行4列的二维数组
int[,] arr1 = new int[3, 4];

// 定义并初始化一个包含3行4列的二维数组
int[,] arr2 = { { 1, 2, 3, 4 }, { 5, 6, 7, 8 }, { 9, 10, 11, 12 } };

// 遍历二维数组
for (int i = 0; i < arr2.GetLength(0); i++)
{
    for (int j = 0; j < arr2.GetLength(1); j++)
    {
        Console.WriteLine(arr2[i, j]);
    }
}
```

一维数组是一个线性的数组，它包含一组相同类型的元素，并通过一个整数索引来访问每个元素。二维数组是一个表格形式的数组，它包含一组相同类型的元素，并通过两个整数索引来访问每个元素。相比于一维数组，二维数组可以更方便地表示表格数据，如矩阵、二维图像等。

遍历一维数组可以使用for循环或foreach语句，也可以使用Array类的静态方法，如Array.ForEach()方法。遍历二维数组通常使用嵌套的for循环，也可以使用foreach语句和Array类的静态方法。除此之外，还可以使用LINQ语句来对数组进行查询和操作。

总之，一维数组和二维数组是C#中常用的数据结构，它们可以帮助我们更方便地存储和处理数据。在实际开发中，我们需要根据具体的需求选择合适的数组类型，并学会使用各种遍历方法和操作技巧，以提高代码的效率和可读性。

***
一维数组与二维数组是C#中常见的两种数组类型，它们的定义和使用稍有不同。

一维数组是一组具有相同类型的元素，它们按照一定的顺序排列。在C#中，定义一维数组的语法如下：

```
<类型>[] <数组名> = new <类型>[<数组长度>];
```

其中，`<类型>`指的是数组中元素的类型，如`int`、`float`、`string`等。

例如，定义一个长度为5的整型数组：

```
int[] myArray = new int[5];
```

这个数组会在内存中开辟5个整型变量的空间。

二维数组是由多个一维数组组成的矩阵，也就是说它是数组的数组。在C#中，定义二维数组的语法如下：

```
<类型>[,] <数组名> = new <类型>[<行数>,<列数>];
```

例如，定义一个3行4列的整型数组：

```
int[,] myArray = new int[3,4];
```

这个数组在内存中开辟了3*4=12个整型变量的空间。

一维数组和二维数组的主要不同就在于它们的维度不同，一维数组只有一个维度，而二维数组有两个维度。在使用时需要根据实际需要选择使用哪种数组。

遍历一维数组可以使用常见的for循环或foreach循环语句来实现，例如：

```
int[] myArray = {1, 2, 3, 4, 5};
// for循环遍历一维数组
for(int i = 0; i < myArray.Length; i++){
    Console.Write(myArray[i] + " ");
}
Console.WriteLine();
// foreach循环遍历一维数组
foreach(int i in myArray){
    Console.Write(i + " ");
}
```

遍历二维数组时，可以使用嵌套的for循环，或使用双重foreach循环。例如：

```
int[,] myArray = {{1,2}, {3,4}, {5,6}};

// for循环遍历二维数组
for(int i = 0; i < myArray.GetLength(0); i++){
    for(int j = 0; j < myArray.GetLength(1); j++){
        Console.Write(myArray[i,j] + " ");
    }
    Console.WriteLine();
}

// foreach循环遍历二维数组
foreach(int i in myArray){
    Console.Write(i + " ");
}
```

需要注意的是，使用foreach循环遍历二维数组时，循环变量的类型应该与数组中元素的类型一致，例如上例中使用`foreach(int i in myArray)`。

另外，C#中还有更高维度的数组类型，比如三维数组、四维数组等，它们的定义和使用方法与二维数组类似，只是需要在定义时指定更多的维度。

总之，数组是C#常用的数据结构之一，理解并掌握不同维度数组的使用方法对于编写高质量的C#程序非常重要。

***
当需要存储多个相同类型的元素时，C# 数组是一种非常常用的数据结构。数组是一种固定长度的数据结构，它由连续的内存单元组成，每个内存单元存储一个元素。

数组从字面上理解就是存放一组数，但在 C# 语言中数组存放的并不一定是数字，也可以是其他数据类型。

数组的特点：在一个数组中存放的值都是同一数据类型的。数组中某个指定的元素是通过索引来访问的。

所有的数组都是由连续的内存位置组成的。

***
数组从零开始建立索引，即数组索引从0开始是C#中的一项基本规定。实际上，很多编程语言都采用这种方式来定义数组索引，比如Java、C++等。

这种规定带来的影响是，数组中第一个元素的索引是0而不是1。这意味着，在访问数组元素时需要使用索引0来访问第一个元素，索引1来访问第二个元素，以此类推。

对于习惯了其他编程语言的开发者来说，可能会不太习惯这种索引规定，容易出现一些小错误。但是，对于C#开发者来说，这已经成为了一种约定俗成的规定，不需要花费太多的注意力。

另外，需要注意的是，由于数组索引从0开始，因此在定义数组时需要注意数组长度的计算，不能出现偏差。例如，如果要定义一个长度为5的数组，其索引范围应该是0-4，而不能是1-5。因此，定义数组长度时应该使用实际元素个数减1来计算。

总之，数组从零开始建立索引的约定是C#开发中的一个重要特点，需要开发者在使用中适应这种规则。

***
## 在数组的声明时

注意：在指定了数组的大小后，如果不复制数组中的所有元素，就不能重新设置数组的大小。如果事先不知道数组中包含多少个元素，就可以使用集合。

代码1：声明了一个整型数组myArray，数组长度为4，其中没有赋初值，因此数组中的元素默认值为0。

```csharp
int[] myArray = new int[4];
```

代码2：声明了一个整型数组myArray，数组长度为4，并使用数组初始化器为数组赋初值4,5,6,7，此时数组中的元素分别为4,5,6,7。

```csharp
int[] myArray = new int[4] {4, 5, 6, 7};
```

代码3：声明了一个整型数组myArray，使用数组初始化器为数组赋初值4,5,6,7并指定数组长度，此时数组中的元素分别为4,5,6,7。

```csharp
int[] myArray = new int[] {4, 5, 6, 7};
```

代码4：更简便的数组声明方式，编译器会自动推断数组长度，此时数组长度为4，数组中的元素分别为4,5,6,7。

```csharp
int[] myArray = {4, 5, 6, 7};
```

***
### 遍历数组

```csharp
for (int i = 0; i < arrayName.Length; i++)
{
    // 访问 arrayName[i] 进行操作
}

foreach (elementType element in arrayName)
{
    // 对 element 进行操作
}

```
### 使用引用类型
```csharp
public class Person 
{
    // 定义了一个Person类
    // Person类有两个只读属性：FirstName和LastName，分别存储名和姓
    // Person类有一个构造函数，用于初始化FirstName和LastName
    public Person(string firstName, string lastName) 
    {
        FirstName = firstName;
        LastName = lastName;
    }

    // FirstName和LastName属性分别返回名和姓
    public string FirstName { get; }
    public string LastName { get; }

    // 重写ToString方法，用于将Person对象的属性转换为字符串输出
    public override string ToString() => $"{FirstName} {LastName}";
}

// 测试代码
Person person = new Person("Tom", "Jerry");
Console.WriteLine(person.ToString());
```

这段代码定义了一个Person类，该类包含了两个只读属性FirstName和LastName，一个构造函数用于初始化属性值，以及重写的ToString方法用于将属性转换为字符串输出。

在测试代码中，实例化了一个Person对象并为其属性赋值，然后调用ToString方法将其转换为字符串并输出。输出结果为：

```
Tom Jerry
```

表示该Person对象的FirstName为Tom，LastName为Jerry。

```csharp
Person[] myPersons = new Person[2];

```
但是必须注意，如果数组中的元素是引用类型，就必须为每个数组元素分配内存。如果使用了数组中未分配内存的元素，则会抛出 NullReferenceException 类型的异常。

## 数组方法和属性

数组类提供了一些有用的方法和属性，例如：

* Array.Sort(arrayName): 对数组进行排序。

* Array.Reverse(arrayName): 反转数组元素的顺序。

* Array.IndexOf(arrayName, value): 返回指定值在数组中的索引。

* Array.Copy(sourceArray, destinationArray, length): 将一个数组的元素复制到另一个数组中。

* Array.Length: 获取数组的长度。

* Array.Rank: 获取数组的维度数。

### 多维数组
```csharp
int[,] twoDim = new int[3, 3]; // 二维数组
twoDim[0, 0] = 1;
twoDim[0, 1] = 2;
twoDim[0, 2] = 3;
twoDim[1, 0] = 4;
twoDim[1, 1] = 5;
twoDim[1, 2] = 6;
twoDim[2, 0] = 7;
twoDim[2, 1] = 8;
twoDim[2, 2] = 9;
```
注意：[声明数组](https://so.csdn.net/so/search?q=%E5%A3%B0%E6%98%8E%E6%95%B0%E7%BB%84&spm=1001.2101.3001.7020)后，就不能修改其阶数了。
```csharp
int[,] twoDim = { { 1, 2, 3 }, { 4, 5, 6 }, { 7, 8, 9 } }; // 如果事先知道元素的值，就可以使用数组索引器来初始化多维数组。
```
注意：使用[数组初始化](https://so.csdn.net/so/search?q=%E6%95%B0%E7%BB%84%E5%88%9D%E5%A7%8B%E5%8C%96&spm=1001.2101.3001.7020)器时，必须初始化数组的每个元素，不能把某些值的初始化放在以后完成。

### 锯齿数组

```csharp
int[][] jagged = new int[3][];
// 创建一个二维数组jagged，长度为3，每个元素都是一个一维数组
// 暂时这三个一维数组都还没有被初始化

jagged[0] = new int[2] { 1, 2 };
// 初始化jagged数组中的第一个一维数组，长度为2，元素为1和2

jagged[1] = new int[6] { 1, 2, 3, 4, 5, 6 };
// 初始化jagged数组中的第二个一维数组，长度为6，元素为1、2、3、4、5和6

jagged[2] = new int[3] { 1, 2, 3 };
// 初始化jagged数组中的第三个一维数组，长度为3，元素为1、2和3

for (int row = 0; row < jagged.Length; row++)
{
    // 外层循环遍历jagged数组的每一行
    for (int element = 0; element < jagged[row].Length; element++)
    {
        // 内层循环遍历当前行的每个元素
        Console.WriteLine($"row: {row}, element: {element}, value: {jagged[row][element]}");
        // 输出当前行、当前元素的位置以及对应的值
    }
}
```

这段代码定义了一个二维数组`jagged`，它由三个一维数组组成。然后对其中的每个一维数组进行初始化赋值。

在循环部分，外层循环遍历`jagged`数组的每一行，内层循环遍历当前行的每个元素。通过`Console.WriteLine`语句输出当前行、当前元素的位置以及对应的值。

运行结果为：

```
row: 0, element: 0, value: 1
row: 0, element: 1, value: 2
row: 1, element: 0, value: 1
row: 1, element: 1, value: 2
row: 1, element: 2, value: 3
row: 1, element: 3, value: 4
row: 1, element: 4, value: 5
row: 1, element: 5, value: 6
row: 2, element: 0, value: 1
row: 2, element: 1, value: 2
row: 2, element: 2, value: 3
```

表示每个元素的位置和值。

## Array 类

### [Array 类](https://learn.microsoft.com/zh-cn/dotnet/api/system.array?view=net-7.0)

用方括号声明数组是 C# 中使用 Array 类的表示法。在后台使用 C# 语法，会创建一个派生自抽象基类 Array 的新类。这样，就可以使用 Array 类为每个 C# 数组定义的方法和属性了。

### 创建数组

```csharp
Array intArray1 = Array.CreateInstance(typeof(int), 5);
// 使用Array.CreateInstance方法创建一个长度为5的int型一维数组intArray1，数组中的元素默认值为0

for (int i = 0; i < 5; i++)
{
    intArray1.SetValue(33, i);
    // 使用SetValue方法将int值33设置到intArray1数组的第i个元素中
}

for (int i = 0; i < 5; i++)
{
    Console.WriteLine(intArray1.GetValue(i));
    // 使用GetValue方法获取intArray1数组的第i个元素并输出
}

int[] intArray2 = (int[])intArray1;
// 将intArray1数组转换为int型一维数组intArray2

// 输出转换后的intArray2数组中的元素
foreach (int i in intArray2)
{
    Console.Write("{0} ", i);
}
```

这段代码使用`Array.CreateInstance`方法创建了一个长度为5的整型一维数组`intArray1`，使用`SetValue`方法把每个元素的值设置为33。

在第二个循环中，使用`GetValue`方法获取`intArray1`数组的每个元素并输出。

最后，将`intArray1`数组转换为整型一维数组`intArray2`，并使用`foreach`循环输出`intArray2`数组中的每个元素。

输出结果为：

```
33
33
33
33
33
33 33 33 33 33
```

表示`intArray1`数组和`intArray2`数组的元素都被赋予了值33，而且`intArray1`数组的元素和`intArray2`数组的元素都被输出了。

### 复制数组

因为数组是引用类型，所以将一个数组变量赋予另一个数组变量，就会得到两个引用同一数组的变量。而复制数组，会使数组实现 ICloneable 接口。这个接口定义的 Clone() 方法会创建数组的浅表副本。

如果数组的元素是值类型，以下代码段就会复制所有值。

```csharp
int[] intArray1 = { 1, 2 };
// 创建一个整型一维数组intArray1，包含两个元素1和2

int[] intArray2 = (int[])intArray1.Clone();
// 使用Clone方法克隆intArray1数组，返回一个新的、具有相同元素的整型一维数组intArray2

/* 输出intArray1数组和intArray2数组的元素 */
Console.Write("intArray1: ");
foreach (var i in intArray1)
{
    Console.Write("{0} ", i);
}

Console.Write("\nintArray2: ");
foreach (var i in intArray2)
{
    Console.Write("{0} ", i);
}
```

这段代码创建一个整型一维数组`intArray1`，包含两个元素1和2。使用`Clone`方法克隆`intArray1`数组并将结果赋值给`intArray2`，`intArray2`数组和`intArray1`数组的元素相同。

在最后输出部分，`foreach`循环迭代输出`intArray1`数组和`intArray2`数组中的所有元素。

输出结果为：

```
intArray1: 1 2
intArray2: 1 2
```

表示`intArray1`数组和`intArray2`数组的元素相同，克隆操作成功。

如果数组包含引用类型，则不复制元素，而只复制引用。

除了使用 Clone() 方法之外，还可以使用 Array.Copy() 方法创建浅表副本。但 Clone() 方法和 Copy() 方法有一个重要区别：Clone() 方法会创建一个新数组，而 Copy() 方法必须传递阶数相同且有足够元素的已有数组。

注意：如果需要包含引用类型的数组的深层副本，就必须迭代数组并创建新对象。

### Array.Clone() 和 Array.Copy()的区别

Array.Clone() 方法和 Array.Copy() 方法都是用于在 C# 中复制数组的方法，但它们之间有一些区别。

### Array.Clone() 方法：

* Array.Clone() 方法是 System.Array 类的一个实例方法。
* 它用于创建当前数组的浅拷贝，即创建一个新数组，其中包含与原始数组相同的元素。
* 返回的新数组对象是一个独立的实例，对新数组的修改不会影响原始数组，反之亦然。
* 如果原始数组是多维数组，则返回的也是多维数组，维度和长度与原始数组相同。

示例：

```csharp
int[] originalArray = { 1, 2, 3, 4, 5 };
// 创建一个初始数组originalArray，包含5个元素

int[] clonedArray = (int[])originalArray.Clone();
// 克隆originalArray数组，返回一个新的、具有相同元素的整型一维数组clonedArray

// 输出两个数组的元素
Console.Write("originalArray: ");
foreach (var i in originalArray)
{
    Console.Write("{0} ", i);
}

Console.Write("\nclonedArray: ");
foreach (var i in clonedArray)
{
    Console.Write("{0} ", i);
}
```

这段代码创建一个初始数组`originalArray`，包含5个元素1、2、3、4和5。然后使用`Clone`方法克隆`originalArray`数组，返回一个新的、具有相同元素的整型一维数组`clonedArray`。在最后的输出部分，`foreach`循环迭代输出`originalArray`数组和`clonedArray`数组中的所有元素。

`Array.Clone()`方法和`Array.Copy()`方法都可以用于数组的克隆或者复制。二者之间的主要区别在于：

- `Array.Clone()`方法克隆一个数组，返回一个新的、具有相同元素的数组。
- `Array.Copy()`方法在两个数组之间复制元素。源数组必须是`System.Array`的派生类，目标数组可以是任何类型的数组，并且它们的类型不需要匹配。

具体来说，`Array.Clone()`方法将元素从原始数组复制到新数组，两个数组的数据类型必须相同。如果源数组是多维数组，那么返回的克隆数组也是多维数组且深度复制。如果源数组是`System.Array`的派生类，则返回的克隆数组的类型与源数组的类型相同。

而`Array.Copy()`方法可用于任何类型的数组，并允许您指定要复制的元素数和目标数组的起始位置。需要注意的是，`Array.Copy()`方法将源数组的元素复制到目标数组的相应位置。如果源数组是多维数组，而目标数组是一维数组，则会引发`ArrayTypeMismatchException`异常。如果源数组是`System.Array`的派生类，则返回的克隆数组的类型与源数组的类型不同。

因此，在使用`Clone()`方法和`Copy()`方法时，需要根据具体情况选择不同的方法。

> ### # Array.Copy() 方法：
> * Array.Copy() 方法是 System.Array 类的一个静态方法。
> * 它用于将一个数组的元素复制到另一个数组中。
> * 可以选择性地指定源数组的起始索引和目标数组的起始索引以及要复制的元素数量。
> * 返回的是 void，即没有返回值，它直接修改目标数组。
> * 如果目标数组长度不足以容纳要复制的元素数量，则会引发 ArgumentException。

示例：

```csharp
int[] sourceArray = { 1, 2, 3, 4, 5 };
// 创建一个源数组sourceArray，包含5个元素

int[] destinationArray = new int[5];
// 创建一个目标数组destinationArray，包含5个元素

Array.Copy(sourceArray, destinationArray, sourceArray.Length);
// 使用Array类的Copy方法将源数组sourceArray的内容复制到目标数组destinationArray中

// 输出源数组和目标数组的元素
Console.Write("sourceArray: ");
foreach (var i in sourceArray)
{
    Console.Write("{0} ", i);
}

Console.Write("\ndestinationArray: ");
foreach (var i in destinationArray)
{
    Console.Write("{0} ", i);
}
```

这段代码创建一个源数组`sourceArray`，包含5个元素1、2、3、4和5。同时创建一个目标数组`destinationArray`，包含5个元素。然后使用`Array.Copy`方法将源数组`sourceArray`的内容复制到目标数组`destinationArray`中。最后输出源数组和目标数组的元素。

应用场景：
- `Array.Clone()`方法通常用于在创建新数组时填充数据，但数据量较小的情况。由于`Clone()`方法只能复制和被克隆数组的类型一致的元素，所以它并不适用于类型不同的数组之间的复制。
- `Array.Copy()`方法适用于各种类型的数组之间的复制。另外，`Copy()`方法也允许我们选择要复制的元素，以及将复制的元素存储在目标数组的起始位置，因此在某些情况下比`Clone()`方法更加灵活。在基准测试中，`Array.Copy()`方法通常比`Clone()`方法更快，特别是对于大型数组的复制。更多逐位复制，对一个数组进行大量的插入和删除操作，以及执行排序和搜索等算法时可能会使用此方法。

总之，应该根据实际需要选择使用不同的复制方法。

需要注意的是，这两种方法都是浅拷贝，即只复制数组的元素，而不复制元素引用的对象。如果数组中的元素是引用类型（例如类对象），则原始数组和新数组将引用相同的对象。如果需要进行深拷贝，即复制对象的副本而不是引用，则需要手动处理每个元素的复制。

因此，Array.Clone() 方法适用于需要创建原始数组的副本且不希望修改原始数组的情况，而 Array.Copy() 方法适用于将元素从一个数组复制到另一个数组的情况。





