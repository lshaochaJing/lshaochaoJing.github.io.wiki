当我们将 `String.Format` 方法和 `params` 关键字与 `String.Split` 方法结合使用时，可以更方便地格式化字符串，并且接受不定数量的参数。以下是一个示例代码：

```csharp
string input = "John,Smith,28,New York";

// 使用 String.Split 将输入字符串分割成多个部分
string[] parts = input.Split(',');

// 使用 String.Format 将获得的分割部分格式化成新的字符串
string formatted = String.Format("Name: {0}, Last Name: {1}, Age: {2}, City: {3}", parts);

Console.WriteLine(formatted);
// 输出："Name: John, Last Name: Smith, Age: 28, City: New York"
```

在这个示例中，我们首先定义了一个包含多个部分的输入字符串 `input`。然后，我们使用 `String.Split` 方法将输入字符串按照逗号分割成多个部分，生成了一个 `string` 类型的数组 `parts`。接下来，我们使用 `String.Format` 方法来格式化字符串，其中使用了 `params` 关键字，可以直接将 `parts` 数组作为参数传入，而无需逐个传入每个元素。最后，我们将格式化后的字符串打印到控制台上。

通过结合 `String.Format` 方法和 `params` 关键字与 `String.Split` 方法，我们可以更灵活地处理分割后的字符串，并且不受限于固定参数个数的限制。这在处理不确定数量的字符串时非常实用。