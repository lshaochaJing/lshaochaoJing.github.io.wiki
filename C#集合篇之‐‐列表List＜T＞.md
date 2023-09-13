[C#集合篇之--列表List＜T＞](https://blog.csdn.net/weixin_44741471/article/details/118309020)

## 实例应用


### 1、创建列表

调用默认的构造函数就可以创建列表对象：
```csharp
var int intList=new List<int>();
```
 这是一个int 类型的List 泛型类。

使用默认的构造函数创建一个空列表。当我们将元素添加到列表中后，列表的容量将会扩大为可接纳4个元素。如果添加了第5个元素，列表的大小就重新设置为8个元素。如果8个元素还不够，列表的大小就会重新设置为包含16个元素。也就是每当列表容量不够时，列表就会将容量设置为原来的2倍。

Q:那列表扩大容量之后，是在原内存上扩大，还是重新分配一个新的内存块呢？

A:当列表的容量改变了。整个集合就要重新分配到一个新的内存块中。

在List<T> 泛型类的实现代码中，使用了一个T 类型的数组。通过重新分配内存，创建一个新数组，Array.Copy() 方法将旧数组中的元素复制到新数组中。 显然，在这个过程中，是需要消耗性能的。所以，为节省时间，若事先知道列表中元素的个数。就可以用构造函数定义其容量，如，创建一个容量为10个元素的集合。

```csharp
List<int> intList = new List<int>(10); 
```

***

根据您提供的代码：`var int intList=new List<int>();`，有以下错误和问题：

1. 错误的 `var int` 声明：`var` 关键字是用于自动推断变量类型的。在这里，您用 `var` 声明 `int` 类型的变量，是不正确的。正确的声明方式应该是直接使用 `var` 来推断变量类型，例如 `var intList = new List<int>();`。

2. 类型推断不一致：尽管已经修正了 `var int` 的问题，但 `intList` 变量被推断为 `List<int>` 类型，但是声明的类型却是 `var`，这意味着无法将 `List<int>` 类型的实例赋值给 `var` 类型的变量。应将变量的类型声明为 `List<int>`，而不是使用 `var`。

修正后的代码应如下所示：
```csharp
List<int> intList = new List<int>();
```

这样就能正确地声明一个名为 `intList` 的变量，其类型为 `List<int>`，并且创建一个 `int` 类型的列表实例。

***



使用capcity 属性可以获取和设置集合的容量。

```csharp
intList.Capcity = 20 ;
```

注意
集合的容量和元素的个数不同。集合中的元素的个数可以用Count属性读取。容量总是>=元素个数。

如果已经将元素添加到集合中。且不希望添加更多的元素，就可以调用TrimExcess()方法，去除不需要的容量，但是，因为重新定位需要时间，所以如果元素个数超过容量的90%，TrimExcess() 方法就什么也不做。
```csharp
intList.TrimExcess();
```

### 2、添加元素

Add()方法可以给列表添加元素。
```csharp
var intList= new List<int>();
intList.Add(1);
intList.Add(2);
var stringList= new List<string>();
stringList.Add("白衣");
stringList.Add("胜雪");
```

使用List<T>类的AddRange() 方法，可以一次给集合添加多个元素。因为AddRange()方法的参数是IEnumerable<T>类型的对象，所以也可以传递一个数组。

### 3、插入元素

使用Insert() 方法可以在指定的位置插入元素。
```csharp
 racers.Insert(3, new Racer(6, "Phil", "Hill", "USA", 3));
```

***
根据您提供的代码：`stringList.Insert(3,new (6,"LSC","CKQ","ZWJ",3));`，有以下错误和问题：

1. `new (6,"LSC","CKQ","ZWJ",3)` 的使用：在代码中，您使用了 `new` 关键字后面带上 `(6,"LSC","CKQ","ZWJ",3)`，这种写法是不正确的。我们通常使用 `new` 关键字来实例化对象，后面需要跟上类的构造函数或匿名类型的初始化器。

2. 类型的错误或不匹配：根据代码中的 `stringList`，我们可以猜测 `stringList` 是一个 `List<string>` 类型的集合。然而，您试图在 `stringList` 的第三个位置（索引值为3）插入一个对象，并且这个对象的类型并不是 `string`。这将导致类型不匹配的错误。

修正后的代码将根据您的意图来修改，确保插入的对象类型与集合类型一致：
```csharp
stringList.Insert(3, "LSC"); // 以字符串 "LSC" 插入到 stringList 的第三个位置
```

上述代码将在 `stringList` 的第三个位置（索引值为3）插入字符串 "LSC"。

***

方法InsertRange() 提供了插入大量元素的功能，类似于AddRange() 方法。如果索引集大于集合中的元素个数。就抛出ArrumentOutOfRangeException 异常。

### 4、访问元素

实现了IList 和IList<T> 接口的所有类都提供了一个索引器。所以可以使用索引器，通过传递元素号来访问元素。第一个元素可以用索引值0来访问。指定 students[3],可以访问列表中的第四个元素。
```csharp
Student stu=students[3];
```

可以使用Count 属性确定元素个数，再使用for 循环遍历集合中的每个元素，并使用索引器访问每一项，
```csharp
for(int i=0;i<students.Count;i++)
{
   Console.WriteLine(students[i]);
}
```
因为IList<T> 集合实现了[IEnumerable](https://so.csdn.net/so/search?q=IEnumerable&spm=1001.2101.3001.7020)接口。所以也可以使用foreach 语句遍历集合中的元素
```csharp
foreach(var student in students)
{
  Console.WriteLine(student);
}
```

### 5、删除元素
```csharp
students.Remove(2)
```

RemoveRange()方法可以从集合中删除许多元素，它的第一个参数指定了开始删除的索引，第二个参数指定开始删除的元素个数
```csharp
int index = 2; //开始删除的索引
int count = 5; //删除的元素个数
students.RemoveRange(index,count);
```
* 要从集合中删除有指定特性的所有元素，可以使用RemoveAll().
* 要删除集合中的所有元素。可以使用Clear() 方法。

以下是C#中使用RemoveAll()和Clear()方法的代码示例：

1. 使用RemoveAll()方法以删除具有指定特性的所有元素：
```csharp
// 创建一个名为list的List<int>集合
List<int> list = new List<int>() { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };

// 使用RemoveAll()方法删除集合中所有偶数元素
list.RemoveAll(item => item % 2 == 0);
```

2. 使用Clear()方法清除集合中的所有元素：
```csharp
// 创建一个名为list的List<string>集合
List<string> list = new List<string>() { "apple", "banana", "orange" };

// 使用Clear()方法清除集合中的所有元素
list.Clear();
```

请注意，RemoveAll()方法接受一个谓词（Predicate）作为参数，它用于判断一个元素是否具有指定的特性。在示例中，使用Lambda表达式来定义了这个谓词，即判断元素是否为偶数。

Clear()方法非常简单，它会直接清除集合中的所有元素。

### 6、搜索

可以使用的方法有：IndexOf()、LastIndexOf()、FindIndex()、FindLastIndex()、Find() 和FindLast()
检查元素是否存在Exists()方法。

以下是C#中6个搜索方法的代码示例：

1. IndexOf()：返回列表中指定元素第一次出现的索引
```csharp
// 创建一个名为list的List<string>集合
List<string> list = new List<string>() { "apple", "banana", "orange" };

// 使用IndexOf()方法查找元素在列表中的索引
int index = list.IndexOf("banana");
```

2. LastIndexOf()：返回列表中指定元素最后一次出现的索引
```csharp
// 创建一个名为list的List<int>集合
List<int> list = new List<int>() { 1, 2, 3, 4, 1, 5, 6, 1 };

// 使用LastIndexOf()方法查找元素在列表中的最后一个索引
int index = list.LastIndexOf(1);
```

3. FindIndex()：查找符合条件的第一个元素的索引
```csharp
// 创建一个名为list的List<int>集合
List<int> list = new List<int>() { 1, 3, 5, 7, 9, 11 };

// 使用FindIndex()方法查找第一个大于5的元素索引
int index = list.FindIndex(item => item > 5);
```

4. FindLastIndex()：查找符合条件的最后一个元素的索引
```csharp
// 创建一个名为list的List<int>集合
List<int> list = new List<int>() { 1, 3, 5, 7, 9, 11, 13, 15 };

// 使用FindLastIndex()方法查找最后一个大于10的元素索引
int index = list.FindLastIndex(item => item > 10);
```

5. Find()：查找符合条件的第一个元素并返回该元素
```csharp
// 创建一个名为list的List<string>集合
List<string> list = new List<string>() { "apple", "banana", "orange" };

// 使用Find()方法查找第一个长度大于5的元素
string result = list.Find(item => item.Length > 5);
```

6. FindLast()：查找符合条件的最后一个元素并返回该元素
```csharp
// 创建一个名为list的List<int>集合
List<int> list = new List<int>() { 1, 3, 5, 7, 9, 11, 13, 15 };

// 使用FindLast()方法查找最后一个大于10的元素
int result = list.FindLast(item => item > 10);
```

7. Exists()：检查列表中是否存在符合条件的元素
```csharp
// 创建一个名为list的List<int>集合
List<int> list = new List<int>() { 1, 2, 3, 4, 5 };

// 使用Exists()方法检查列表中是否存在元素大于3的元素
bool result = list.Exists(item => item > 3);
```


