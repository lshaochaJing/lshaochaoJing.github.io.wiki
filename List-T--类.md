# List<T> 类

## 一、定义

程序集:System.Collections.dll

## 类型参数

**T**

列表中元素的类型。

### 继承
[Object](https://learn.microsoft.com/zh-cn/dotnet/api/system.object?view=net-7.0)(类) -> List<T>

### 派生(类)

[Microsoft.Extensions.Telemetry.Logging.LogMethodHelper](https://learn.microsoft.com/zh-cn/dotnet/api/microsoft.extensions.telemetry.logging.logmethodhelper?view=net-7.0)

[System.Data.Services.ExpandSegmentCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.data.services.expandsegmentcollection?view=net-7.0)

[System.Workflow.Activities.OperationParameterInfoCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.activities.operationparameterinfocollection?view=net-7.0)

[System.Workflow.Activities.WorkflowRoleCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.activities.workflowrolecollection?view=net-7.0)

[System.Workflow.ComponentModel.ActivityCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.componentmodel.activitycollection?view=net-7.0)

[System.Workflow.ComponentModel.Design.ActivityDesignerGlyphCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.componentmodel.design.activitydesignerglyphcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.ActivityTrackingLocationCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.activitytrackinglocationcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.ActivityTrackPointCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.activitytrackpointcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.ExtractCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.extractcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.TrackingAnnotationCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.trackingannotationcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.TrackingConditionCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.trackingconditioncollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.UserTrackingLocationCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.usertrackinglocationcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.UserTrackPointCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.usertrackpointcollection?view=net-7.0)

[System.Workflow.Runtime.Tracking.WorkflowTrackPointCollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.workflow.runtime.tracking.workflowtrackpointcollection?view=net-7.0)

### 实现(接口)

[ICollection<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.icollection-1?view=net-7.0)  

[IEnumerable<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.ienumerable-1?view=net-7.0)  

[IList<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.ilist-1?view=net-7.0)  

[IReadOnlyCollection<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.ireadonlycollection-1?view=net-7.0)  

[IReadOnlyList<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.ireadonlylist-1?view=net-7.0)  

[ICollection](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.icollection?view=net-7.0)  [IEnumerable](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.ienumerable?view=net-7.0)  [IList](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.ilist?view=net-7.0)


## 示例

以下示例演示如何在 [List<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0)中**添加**、**删除**和**插入**简单的业务对象。

***
```csharp
// Part 类是一个业务对象，包含了部件的名称和 ID，同时实现了 IEquatable<Part> 接口
public class Part : IEquatable<Part>
{
    public string PartName { get; set; } // 部件名称
    public int PartId { get; set; } // 部件 ID

    // ToString() 方法用于返回 Part 对象的字符串表示形式
    public override string ToString()
    {
        return "ID: " + PartId + "   Name: " + PartName;
    }

    // Equals() 方法，重写自 Object 类，用于判断对象是否相等
    public override bool Equals(object obj)
    {
        if (obj == null) return false;
        Part objAsPart = obj as Part;
        if (objAsPart == null) return false;
        else return Equals(objAsPart);
    }

    // GetHashCode() 方法，重写自 Object 类，用于获取对象的哈希码
    public override int GetHashCode()
    {
        return PartId;
    }

    // Equals() 方法，实现自 IEquatable<Part> 接口，用于判断 Part 对象是否相等
    public bool Equals(Part other)
    {
        if (other == null) return false;
        return (this.PartId.Equals(other.PartId));
    }
    
    // 应该还要重写 == 和 != 运算符的逻辑，但这里省略了
}

// 测试类 Example
public class Example
{
    public static void Main()
    {
        // 创建一个 Part 类型的 List 集合
        List<Part> parts = new List<Part>();

        // 向集合中添加 Part 对象
        parts.Add(new Part() { PartName = "crank arm", PartId = 1234 });
        parts.Add(new Part() { PartName = "chain ring", PartId = 1334 });
        parts.Add(new Part() { PartName = "regular seat", PartId = 1434 });
        parts.Add(new Part() { PartName = "banana seat", PartId = 1444 });
        parts.Add(new Part() { PartName = "cassette", PartId = 1534 });
        parts.Add(new Part() { PartName = "shift lever", PartId = 1634 });

        // 输出集合中的 Part 对象，将调用 Part 类中重写的 ToString() 方法
        Console.WriteLine();
        foreach (Part aPart in parts)
        {
            Console.WriteLine(aPart);
        }

        // 检查集合中是否包含 PartId 为 1734 的 Part 对象，将调用 Part 类中实现的 IEquatable.Equals 方法
        Console.WriteLine("\nContains(\"1734\"): {0}",
        parts.Contains(new Part { PartId = 1734, PartName = "" }));

        // 在索引为2的位置插入一个新的 Part 对象
        Console.WriteLine("\nInsert(2, \"1834\")");
        parts.Insert(2, new Part() { PartName = "brake lever", PartId = 1834 });

        // 输出集合中的所有 Part 对象
        foreach (Part aPart in parts)
        {
            Console.WriteLine(aPart);
        }

        // 通过索引访问集合中的 Part 对象
        Console.WriteLine("\nParts[3]: {0}", parts[3]);

        // 从集合中移除 PartId 为 1534 的 Part 对象，即使 PartName 不同，也将调用 Part 类中实现的 Equals 方法
        Console.WriteLine("\nRemove(\"1534\")");
        parts.Remove(new Part() { PartId = 1534, PartName = "cogs" });

        // 再次输出集合中的所有 Part 对象
        foreach (Part aPart in parts)
        {
            Console.WriteLine(aPart);
        }
        
        // 从集合中移除索引位置为3的对象
        Console.WriteLine("\nRemoveAt(3)");
        parts.RemoveAt(3);

        // 再次输出集合中的所有 Part 对象
        foreach (Part aPart in parts)
        {
            Console.WriteLine(aPart);
        }

        /*

        输出如下：

        ID: 1234   Name: crank arm
        ID: 1334   Name: chain ring
        ID: 1434   Name: regular seat
        ID: 1444   Name: banana seat
        ID: 1534   Name: cassette
        ID: 1634   Name: shift lever

        Contains("1734"): False

        Insert(2, "1834")
        ID: 1234   Name: crank arm
        ID: 1334   Name: chain ring
        ID: 1834   Name: brake lever
        ID: 1434   Name: regular seat
        ID: 1444   Name: banana seat
        ID: 1534   Name: cassette
        ID: 1634   Name: shift lever

        Parts[3]: ID: 1434   Name: regular seat

        Remove("1534")
        ID: 1234   Name: crank arm
        ID: 1334   Name: chain ring
        ID: 1834   Name: brake lever
        ID: 1434   Name: regular seat
        ID: 1444   Name: banana seat
        ID: 1634   Name: shift lever

        RemoveAt(3)
        ID: 1234   Name: crank arm
        ID: 1334   Name: chain ring
        ID: 1834   Name: brake lever
        ID: 1444   Name: banana seat
        ID: 1634   Name: shift lever

        */
    }
}
```

***
下面的示例演示字符串类型的泛型类的 [List<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0) 多个属性和方法。 (有关复杂类型的 的示例 [List<T>](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0) ，请参阅 [Contains](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.contains?view=net-7.0) method.)

无参数构造函数用于创建具有默认容量的字符串列表。 显示 [Capacity](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.capacity?view=net-7.0) 属性， [Add](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.add?view=net-7.0) 然后使用 方法添加多个项。 将列出项，并 [Capacity](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.capacity?view=net-7.0) 再次显示 属性以及 [Count](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.count?view=net-7.0) 属性，以显示容量已根据需要增加。

方法 [Contains](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.contains?view=net-7.0) 用于测试列表中是否存在某个项， [Insert](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.insert?view=net-7.0) 该方法用于在列表中间插入新项，并再次显示列表的内容。

[Item[]](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.item?view=net-7.0)默认属性 (C#) 中的索引器用于检索项，[Remove](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.remove?view=net-7.0)方法用于删除前面添加的重复项的第一个实例，并再次显示内容。 方法 [Remove](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.remove?view=net-7.0) 始终删除它遇到的第一个实例。

方法 [TrimExcess](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.trimexcess?view=net-7.0) 用于减少容量以匹配计数，并 [Capacity](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.capacity?view=net-7.0) 显示 和 [Count](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.count?view=net-7.0) 属性。 如果未使用的容量小于总容量的 10%，则不会调整列表的大小。

最后， [Clear](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.clear?view=net-7.0) 方法用于从列表中删除所有项，并 [Capacity](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.capacity?view=net-7.0) 显示 和 [Count](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1.count?view=net-7.0) 属性。
***
```csharp
// 创建一个空的 string 类型的 List 集合
List<string> dinosaurs = new List<string>();

// 输出这个集合的容量，因为刚创建，容量为0
Console.WriteLine("\nCapacity: {0}", dinosaurs.Capacity);

// 依次向集合中添加元素
dinosaurs.Add("Tyrannosaurus");
dinosaurs.Add("Amargasaurus");
dinosaurs.Add("Mamenchisaurus");
dinosaurs.Add("Deinonychus");
dinosaurs.Add("Compsognathus");

// 输出集合中的元素
Console.WriteLine();
foreach(string dinosaur in dinosaurs)
{
    Console.WriteLine(dinosaur);
}

// 输出集合的容量和元素数量
Console.WriteLine("\nCapacity: {0}", dinosaurs.Capacity);
Console.WriteLine("Count: {0}", dinosaurs.Count);

// 判断集合是否包含 "Deinonychus"
Console.WriteLine("\nContains(\"Deinonychus\"): {0}",
    dinosaurs.Contains("Deinonychus"));

// 在索引为2的位置插入 "Compsognathus"
Console.WriteLine("\nInsert(2, \"Compsognathus\")");
dinosaurs.Insert(2, "Compsognathus");

// 再次输出集合中的元素
Console.WriteLine();
foreach(string dinosaur in dinosaurs)
{
    Console.WriteLine(dinosaur);
}

// 通过索引访问集合中的元素，输出四号位置的元素
Console.WriteLine("\ndinosaurs[3]: {0}", dinosaurs[3]);

// 移除集合中的一个元素 "Compsognathus"
Console.WriteLine("\nRemove(\"Compsognathus\")");
dinosaurs.Remove("Compsognathus");

// 再次输出集合中的元素
Console.WriteLine();
foreach(string dinosaur in dinosaurs)
{
    Console.WriteLine(dinosaur);
}

// 通过 TrimExcess() 方法调整 List 的容量，使它等于集合中元素的数量
dinosaurs.TrimExcess();
Console.WriteLine("\nTrimExcess()");
Console.WriteLine("Capacity: {0}", dinosaurs.Capacity);
Console.WriteLine("Count: {0}", dinosaurs.Count);

// 利用 Clear() 方法清空集合
dinosaurs.Clear();
Console.WriteLine("\nClear()");
Console.WriteLine("Capacity: {0}", dinosaurs.Capacity);
Console.WriteLine("Count: {0}", dinosaurs.Count);
```
***

[构造方法](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0#constructors)

[属性](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0#properties)

[方法](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0#methods)

[显示接口实现](https://learn.microsoft.com/zh-cn/dotnet/api/system.collections.generic.list-1?view=net-7.0#explicit-interface-implementations)





