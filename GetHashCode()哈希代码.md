**Object.GetHashCode() **方法，用于获取当前对象的哈希代码，每个对象的 Hash Code 都不一样。

通过 Hash Code 来区分两个 Name 相同的 stu 对象。

GetHashCode() 是 C# 中 Object 类型的一个方法，用于返回对象的哈希码（hash code）。

哈希码是根据对象的内容和特征生成的一个数字，可用于快速比较对象的相等性，通过对哈希码进行比较，程序可以快速判断两个对象是否相等，从而提高程序的效率。

### 在 C# 中，GetHashCode() 方法的基本语法为：

```csharp
public override int GetHashCode()
{
    // 根据对象的特征和内容生成哈希码
    // 返回哈希码
}
```

### 使用 GetHashCode() 方法的场景包括：

1. 在使用 Dictionary、HashSet 等集合类存储对象时，需要确保对象在集合中的唯一性。
2. 在使用自定义对象作为键值对存储到 Hashtable、ConcurrentDictionary 等复杂数据结构中，需要先实现 Equals() 和 GetHashCode() 方法。

### 在使用 GetHashCode() 方法时需要注意以下几点：

1. 相等的对象必须有相等的哈希码，但是哈希码相等的对象不一定相等。
2. 对于 ValueType 类型的对象（如 int、float 等），GetHashCode() 方法会直接返回它们的值，因为这些对象的值唯一地决定了它们的相等性。
3. 对于 ReferenceType 类型的对象（如字符串、数组、自定义类等），需要根据对象的特征和内容生成唯一的哈希码，可以使用特征值相加、位移、异或、乘以质数等方式生成哈希码。
4. 不能在程序运行期间改变对象的哈希码，否则可能导致 Hashtable、ConcurrentDictionary 等数据结构出错。
5.实现GetHashCode()方法时应遵循散列代码的最佳实践，以实现尽可能的唯一性，避免哈希冲突。
在使用 GetHashCode() 方法时，可能会出现以下错误情况：

1. 两个不相等的对象却返回相同的哈希码。

```csharp
class Student
{
    public int Id { get; set; }
    public string Name { get; set; }

    public override int GetHashCode()
    {
        return Id.GetHashCode();
    }
}

Student s1 = new Student{Id=1, Name="Alice"};
Student s2 = new Student{Id=2, Name="Bob"};

Dictionary<Student, string> dict = new Dictionary<Student, string>();
dict.Add(s1, "good");
dict.Add(s2, "better");

Console.WriteLine(dict[s2]);  // 正确输出 "better"
Console.WriteLine(dict[s1]);  // 错误，无输出，应该输出 "good"
```

解决方法：重新实现 GetHashCode() 方法，使用对象的所有特征值计算哈希码，确保哈希码的唯一性。

```csharp
public override int GetHashCode()
{
    return Id.GetHashCode() ^ Name.GetHashCode();
}
```

2. 在使用哈希表存储对象时，未正确重载 Equals() 方法会导致哈希表查找出错。

```csharp
class Car
{
    public int Id { get; set; }
    public string Name { get; set; }

    public override int GetHashCode()
    {
        return Id.GetHashCode();
    }
}

Car c1 = new Car{Id=1, Name="Benz"};
Car c2 = new Car{Id=1, Name="Toyota"};

Dictionary<Car, string> dict = new Dictionary<Car, string>();
dict.Add(c1, "good");
dict.Add(c2, "better");

Console.WriteLine(dict[c1]);  // 正确输出 "better"
Console.WriteLine(dict[c2]);  // 正确输出 "better"
```

解决方法：重载 Equals() 方法，实现对象的相等性判断，避免哈希表查找出错。

```csharp
public override bool Equals(object obj)
{
    if (obj == null || obj.GetType() != GetType())
    {
        return false;
    }
    Car c = (Car)obj;
    return Id == c.Id;
}
``` 

总之，GetHashCode() 方法是实现对象哈希码的一种方式，可以用于提高程序比较对象相等性的效率。在使用时应考虑对象的特征和内容，尽可能避免哈希冲突，并实现对象相等性判断。

