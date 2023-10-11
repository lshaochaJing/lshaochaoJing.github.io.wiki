下面是对代码的逐行注释：

```csharp
List<int> intList = new List<int>() { 100, 200, 300, 400 }; // 创建一个包含4个整数的列表
List<int> ints = new List<int>() { 10, 20, 30, 40 }; // 创建一个包含4个整数的列表
List<Book> bookList = new List<Book>(); // 创建一个空的书籍列表
for (int i = 0; i < 10; i++) { // 循环10次
    bookList.Add(new Book { Id = i, Name = $"Book-{i}", Price = 10 * i }); // 在书籍列表中添加新的书籍对象
}
for (int i = 0;i < bookList.Count; i++) { // 循环遍历书籍列表
    Console.WriteLine($"{bookList[i].Id}\t{bookList[i].Name}\t{bookList[i].Price}"); // 打印出书籍的ID、名称和价格
}

Console.WriteLine($"intList:{intList.Count}/{intList.Capacity}"); // 打印出intList列表的元素个数和容量
Console.WriteLine($"bookList:{bookList.Count}/{bookList.Capacity}"); // 打印出bookList列表的元素个数和容量
Console.WriteLine("==================================");

//查找并遍历输出 intList 列表中的所有元素
foreach (var i in intList) {
    Console.WriteLine(i);
}
Print(intList);

// 在 intList 列表中的每个能被 100 整除的元素前插入它减1的数
for (int i = 0; i < intList.Count; i++) {
    if (intList[i] % 100 == 0) {
        intList.Insert(i, intList[i] - 1);
    }
}
Print(intList);

// 在 intList 列表中删除能被 8 整除的元素，通过遍历或 RemoveAll 方法进行删除。
for (int i = 0; i < intList.Count; i++) {
    if (intList[i] % 8 == 0) {
        intList.Remove(intList[i]);
    }
}
//输出intList, 会发现少输出了 200 和 400 这两个数字，因为它们是在已经被遍历过了就被删除了。
Print(intList);

//或者使用 RemoveAll 方法在 intList 列表中删除能被 8 整除的元素
intList.RemoveAll(num => num % 8 == 0);
//输出intList, 结果同上
Print(intList);

// 创建一个新的 List，将原始列表中满足条件的元素添加到新的列表中
List<int> newIntList = new List<int>();
foreach (var i in intList) {
    if (i % 8 != 0) {
        newIntList.Add(i);
    }
}
// 用新的列表替换原始列表
intList = newIntList;
Print(intList);

//使用倒序的方式遍历 intList 集合，并使用 RemoveAt 方法删除能被 8 整除的元素
for (int i = intList.Count - 1; i >= 0; i--) {//倒序
    if (intList[i] % 8 == 0) {
        intList.Remove(intList[i]);
    }
}
Print(intList);

// 将 intList 列表的每个元素值加上1000
for (int i = 0; i < intList.Count; i++) {
    intList[i] = 1000 + i;
}
Print(intList);
Console.Read();
```

当您重新打开了注释的代码块时，以下是可能出现的结果差异：

- 之前注释掉的代码会在控制台输出结果，打印出了整个IntList列表中的所有元素。
- 增加的代码会在IntList列表中的每个被100整除的元素的前面插入一个比自己小1的数，改变了IntList列表的内容。
- 删除的代码会通过删除能被8整除的元素，从IntList列表中删除一些元素。删除的操作可能会删除一些本来不想删除的元素，因为删除一个元素之后，集合的长度和索引都会发生变化。
- 改编后的代码将 IntList 列表的每个元素值加上 1000，改变了它们的值。

因此，重新激活这些代码块会改变列表的内容或选择性输出不同的结果。