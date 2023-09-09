# C#集合

## Standard Collection（标准集合）

下表列出了 System.Collections 命名空间中最重要的集合类：

在 `System.Collections` 命名空间中，有许多重要的集合类可以用于数据存储和操作。以下是其中一些常用的集合类及其描述：

1. `ArrayList`：动态大小的数组，可用于存储和操作任意类型的对象。

2. `List<T>`：强类型的动态数组，用于存储和操作指定类型 `T` 的对象。

3. `Hashtable`：键值对存储的哈希表，提供了通过键进行快速查找和访问的功能。

4. `Dictionary<TKey, TValue>`：键值对存储的字典，用于存储和操作具有唯一键的对象。

5. `Queue`：先进先出（FIFO）的队列，用于存储和操作对象的集合。

6. `Stack`：后进先出（LIFO）的堆栈，用于存储和操作对象的集合。

7. `SortedDictionary<TKey, TValue>`：按键进行排序的字典，适用于需要有序存储和访问键值对的场景。

8. `HashSet<T>`：不允许重复元素的集合，用于存储和操作唯一的对象。

9. `LinkedList<T>`：双向链表，用于存储和操作具有顺序关系的对象。

10. `BitArray`：以位为单位存储和操作布尔值的集合，可以有效地压缩和操作大量布尔值。

这些集合类提供了不同的功能和特点，可以根据需求选择合适的集合类来存储和操作数据。


### Choosing Collections（选择集合）

> 选择集合类时考虑以下几个问题：
> *  是否需要对集合排序？
> *  集合大概多大？
> *  使用 index 序号还是用 key 去检索集合内的元素？
> *  集合是否仅由字符串组成？

## Specialized Collections（专有集合）

System.Collections.Specialized 命名空间内包含一批用于特定用途的集合类：

`System.Collections.Specialized` 命名空间提供了一些用于特定用途的集合类，以下是其中一些常用的集合类及其描述：

1. `NameValueCollection`：键值对集合，支持多个相同键的值，常用于操作 HTTP 请求和响应中的头部信息。

2. `StringCollection`：字符串集合，用于存储和操作字符串类型的元素。

3. `StringDictionary`：键值对集合，使用字符串类型的键和值，用于快速访问和操作需要键值对存储的数据。

4. `HybridDictionary`：根据数据数量和方便性自动选择 Hashtable 或 ListDictionary 实现的字典，适用于存储和操作大量数据量的情况。

5. `ListDictionary`：使用链表实现的字典，适用于存储和操作较小的键值对集合。

6. `OrderedDictionary`：使用数组和链表组合实现的有序字典，支持按照插入顺序或者键的排序顺序遍历。

这些集合类提供了针对特定需求的实现，可以根据需要选择最适合的类型来存储并操作数据。

`BitVector32` 不是 `System.Collections.Specialized` 命名空间下的集合类，而是 `System.Collections.Specialized` 命名空间中的一个结构体。它用于管理一个 32 位二进制数，并提供了掩码和位段的机制，以便于读取和写入位的值。

`BitVector32` 结构体提供了以下方法和属性来管理位向量：

1. `CreateMask()`：创建一个新的掩码，可用于标识一组位。

2. `CreateSection(Int32)`：创建一个新的位段，用于标识位向量中的连续位。

3. `Data` 属性：获取或设置整个 32 位的二进制数值。

4. `this[Int32]` 属性：获取或设置位向量中指定位置的位值。

使用 `BitVector32` 可以方便地对一个整数类型的数据进行位操作，实现按位存储和访问等功能。它可以代替数组或标志枚举类型，在一些需要进行位操作的场景中大大简化代码的编写。


