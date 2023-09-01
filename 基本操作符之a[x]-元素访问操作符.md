### 1、访问数组元素

***
int[] myIntArray = new int[] { 1, 2, 3, 4, 5 };  // 定义一个整型数组myIntArray，包含5个元素
Console.WriteLine(myIntArray[0]);  // 输出myIntArray数组中下标为0的元素，即1
Console.WriteLine(myIntArray[myIntArray.Length - 1]);  // 输出myIntArray数组中下标为4的元素，即5
***
结果为：
1
5


在C#中，要访问数组的元素，可以使用数组的索引。具体访问数组元素的语法如下：

***

```csharp
array[index]
```

***

其中，`array`是数组的名称，`index`是数组元素的索引，从0开始。

注意事项如下：

1. 数组索引从0开始，最大索引为数组长度减1。
2. 访问数组元素时，确保使用有效的索引。如果使用超出数组范围的索引，将引发`System.IndexOutOfRangeException`异常。
3. 数组的长度可以通过`Length`属性获得，例如`array.Length`。
4. 如果数组是多维数组或交错数组，可以使用多个索引访问相应维度的元素。

以下是一个简单示例，演示如何访问数组元素：

***

```csharp
int[] myArray = new int[] { 10, 20, 30, 40, 50 };
Console.WriteLine(myArray[0]);  // 访问索引为0的元素，输出10
Console.WriteLine(myArray[3]);  // 访问索引为3的元素，输出40
```

***

请注意，在访问数组元素时，应注意不要越界，并要确保使用正确的索引值。否则，可能会导致程序异常或不可预测的行为。

### 2、索引字典中的元素
***
class Program
{
    static void Main(string[] args)
    {
        Dictionary<string, Student> stuDic = new Dictionary<string, Student>();  // 创建一个Dictionary类型的对象stuDic

        for (int i = 0; i < 100; i++)
        {
            var stu = new Student()  // 创建一个Student类型的对象stu
            {
                Name = "s_" + i.ToString(),
                Score = 100 - i
            };
            stuDic.Add(stu.Name, stu);  // 将stu对象添加到stuDic字典中，使用stu.Name作为字典中的键
        }

        Console.WriteLine(stuDic["s_6"].Score);  // 输出键为"s_6"的字典项中的Score属性，即94
    }
}

class Student
{
    public string Name;  // 学生姓名
    public int Score;  // 学生成绩
}
***
结果为：
94

在C#中，要索引字典中的元素，可以使用字典的键来进行访问。具体索引字典元素的语法如下：

***

```csharp
dictionary[key]
```

***

其中，`dictionary`是字典的名称，`key`是用于标识字典中元素的键。

注意事项如下：

1. 字典的键必须是唯一的，否则会引发`System.ArgumentException`异常。如果尝试使用相同的键向字典中添加元素，则后面的值会覆盖前面的值。
2. 在尝试通过键索引字典元素时，应确保键存在于字典中。否则，尝试索引不存在的键将引发`System.Collections.Generic.KeyNotFoundException`异常。

以下是一个简单示例，演示如何索引字典元素：

***

```csharp
Dictionary<string, int> myDictionary = new Dictionary<string, int>();
myDictionary.Add("apple", 10);
myDictionary.Add("banana", 20);
myDictionary.Add("orange", 30);

Console.WriteLine(myDictionary["apple"]);   // 使用键"apple"访问字典中对应的值，输出10
Console.WriteLine(myDictionary["banana"]);  // 使用键"banana"访问字典中对应的值，输出20
```

***

请注意，在尝试索引字典元素时，应确保使用存在于字典中的键。否则，会引发异常或导致不可预测的行为。