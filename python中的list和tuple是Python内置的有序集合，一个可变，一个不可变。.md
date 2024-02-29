list和tuple是Python内置的有序集合，一个可变，一个不可变。根据需要来选择使用它们。

参考源码

[the_list.py](https://github.com/michaelliao/learn-python3/blob/master/samples/basic/the_list.py)

[the_tuple.py](https://github.com/michaelliao/learn-python3/blob/master/samples/basic/the_tuple.py)

当需要存储一组数据，并且希望能够修改其中的元素时，通常会选择使用列表（list）；而当希望确保数据不可变时，可以使用元组（tuple）。

以下是它们常见的使用场景的例子：

**列表（list）**：

***

```python
# 使用场景示例：存储购物车中的商品列表，可以随时添加、删除或修改商品
shopping_cart = ['apple', 'orange', 'banana', 'grape']
shopping_cart.append('melon')  # 添加新的商品
shopping_cart.remove('orange')  # 删除某个商品
shopping_cart[2] = 'pineapple'  # 修改商品信息
print(shopping_cart)  # 输出：['apple', 'banana', 'pineapple', 'grape', 'melon']
```

***

**元组（tuple）**：

***

```python
# 使用场景示例：存储一组固定的坐标信息，确保数据不会被意外修改
coordinate = (3, 5)
# coordinate[0] = 5  # 尝试修改元组中的元素会导致异常：TypeError: 'tuple' object does not support item assignment
```

***

总的来说，列表常用于存储数据集合，并且可以进行动态修改；而元组常用于需要确保数据不可变性的情况，如表达固定的结构或内容。


