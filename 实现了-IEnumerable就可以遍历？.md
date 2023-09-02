这句话描述的是一种常见的情况，但并不完全准确。

实现了IEnumerable接口的类型确实可以进行遍历操作，但仅仅实现IEnumerable接口并不意味着一定可以进行遍历。

实际上，要能够遍历一个集合或容器，需要实现IEnumerable接口和IEnumerator接口。IEnumerable接口定义了GetEnumerator方法，该方法返回一个实现了IEnumerator接口的对象，IEnumerator接口定义了MoveNext、Current和Reset等方法，用于控制遍历的过程。

因此，可以遍历的类型实现了IEnumerable接口，并提供了GetEnumerator方法，该方法返回了一个实现了IEnumerator接口的迭代器对象。通过调用迭代器对象的MoveNext和Current方法，就可以实现遍历操作。

常见实现了IEnumerable接口的类型包括：

1. 数组（Array）：数组可以使用foreach循环进行遍历，因为数组实现了IEnumerable接口。

2. 集合类（如List、Queue、Stack）：这些集合类通常实现了IEnumerable接口，以支持遍历操作。

3. 字典类（如Dictionary）：字典类通常实现了IEnumerable接口，可以通过遍历键值对实现遍历操作。

4. 自定义类型：如果我们自定义的类实现了IEnumerable接口，并在GetEnumerator方法中返回了一个实现了IEnumerator接口的对象，那么就可以使用foreach循环来遍历该类型的实例。

需要注意的是，并非所有实现了IEnumerable接口的类型都是可遍历的，因为只有实现了IEnumerator接口的类型才能真正进行遍历操作。

因此，正确的说法是：实现了IEnumerable接口和IEnumerator接口的类型才是可以进行遍历的。

下面是一个实现了IEnumerable接口和IEnumerator接口的自定义类型的例子：

```csharp
public class MyList : IEnumerable, IEnumerator
{
    private readonly int[] _numbers;
    private int _position = -1;

    public MyList(int[] numbers)
    {
        _numbers = numbers;
    }

    public IEnumerator GetEnumerator()
    {
        return this;
    }

    public object Current
    {
        get { return _numbers[_position]; }
    }

    public bool MoveNext()
    {
        _position++;
        return _position < _numbers.Length;
    }

    public void Reset()
    {
        _position = -1;
    }

    public void Dispose()
    {
        // empty implementation
    }
}
```

在上述代码中，MyList类实现了IEnumerable和IEnumerator接口，以支持遍历操作。GetEnumerator方法以MyList对象为返回值，而MyList类本身也实现了IEnumerator接口，因此在遍历时返回的就是MyList对象本身，而非其他的迭代器。通过实现MoveNext、Current和Reset方法，可以在遍历时控制游标的移动、元素的访问以及遍历过程的重置。

使用该类进行遍历的代码如下所示：

```csharp
int[] numbers = new int[] { 1, 2, 3 };
MyList myList = new MyList(numbers);
foreach (int number in myList)
{
    Console.WriteLine(number);
}
```

上述代码会依次输出1、2和3，因为MyList类实现了GetEnumerator方法和IEnumerator接口，使得该类型的实例可以进行遍历操作。