```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace OverrideFirstOne {
    internal class Program {
        static void Main(string[] args) {
            // 创建一个整数数组，包含从0到9的数字
            var values = Enumerable.Range(0, 10).ToArray();

            // 调用GetTree方法以创建一棵平衡二叉树
            var bst = GetTree(values, 0, values.Length - 1);

            // 使用深度优先遍历（DFS）打印二叉树节点的值
            DFS(bst);

            // 打印分隔符
            Console.WriteLine("==================");

            // 使用广度优先遍历（BFS）打印二叉树节点的值
            BFS(bst);
        }

        static Node GetTree(int[] values,int li, int hi) {
            // 如果左索引大于右索引，则返回空节点
            if(li > hi) {  return null; }

            // 计算中间索引
            var mi  = li + (hi - li)/2;

            // 创建一个新的节点，并将该节点的值设置为中间索引对应的数组元素值
            var node = new Node(values[mi]);

            // 递归调用GetTree方法构建左子树和右子树
            node.Left = GetTree(values, li, mi - 1);
            node.Right = GetTree(values, mi + 1, hi);

            // 返回根节点
            return node;
        }

        static void DFS(Node node) {
            // 如果节点为空，返回
            if (node == null) {
                return;
            }

            // 先遍历左子树
            DFS(node.Left);

            // 打印节点值
            Console.WriteLine(node.Value);

            // 再遍历右子树
            DFS(node.Right);
        }

        static void BFS(Node root) {
            // 创建一个队列，用来存储遍历节点
            var q = new Queue<Node>();

            // 将根节点入队列
            q.Enqueue(root);
            while (q.Count > 0) {
                // 从队列中取出一个节点
                var node = q.Dequeue();

                // 打印节点值
                Console.WriteLine(node.Value);

                // 如果节点有左子节点，将左子节点入队列
                if (node.Left != null) {
                    q.Enqueue((Node)node.Left);
                }

                // 如果节点有右子节点，将右子节点入队列
                if (node.Right != null) {
                    q.Enqueue(node.Right);
                }
            }
        }
    }

    class Node {
        // 节点值
        public int Value { get; set; }

        // 左子节点
        public Node Left { get; set; }

        // 右子节点
        public Node Right { get; set; }

        // 构造函数，用于初始化节点
        public Node(int value) {
            this.Value = value;
        }
    }
}
```

以上代码实现了以下功能：
1. 创建一个整数数组并赋值；
2. 调用GetTree方法创建一棵平衡二叉树；
3. 使用深度优先遍历（DFS）打印二叉树节点的值；
4. 使用广度优先遍历（BFS）打印二叉树节点的值。

