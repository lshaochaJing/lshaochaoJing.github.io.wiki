```
using System;
using System.Collections.Generic;
using System.Threading;

namespace WeiLINQDelegateTest002 {
    internal class Program {
        static void Main(string[] args) {
            List<int> intList = new List<int> { 100,200,300,400};  // 创建一个包含4个整数的List<int>
            List<Book> bookList = new List<Book>();  // 创建一个空的List<Book>

            // 向bookList中添加10个Book对象
            for (int i = 1; i < 10; i++) {
                bookList.Add(new Book { Id = i, Name = $"Book-{i}", Price = 10 * i });
            }

            Console.WriteLine($"intList:{intList.Count}/{intList.Capacity}");  // 输出intList的元素个数和容量
            Console.WriteLine($"bookList:{bookList.Count}/{bookList.Capacity}");  // 输出bookList的元素个数和容量
            Console.WriteLine("=============================");

            // 可以通过索引访问List中的元素，并进行读取操作
            //Console.WriteLine(intList[0]);
            //Console.WriteLine(intList[intList.Count-1]);

            //Console.WriteLine(bookList[0]);
            //Console.WriteLine(bookList[bookList.Count-1]);

            // 修改List中的值
            // intList[0] = 10000;
            // Console.WriteLine(intList[0]);

            // 查找和输出List中的元素
            // for(int i = 0;i < intList.Count; i++) {
            //     Console.WriteLine(intList[i]);
            // }

            // 在intList中的每个元素后面插入一个新元素（值-1）
            /* for (int i = 0; i < intList.Count; i++) {
                if (intList[i] % 100 == 0) {//打上断点
                    intList.Insert(i, intList[i] - 1);
                }
            }
            Console.WriteLine(String.Join(",",intList)); */

            // 在intList中的每个能被100整除的元素后面插入一个新元素（值-1）
            /* for (int i = 0; i < intList.Count; i++) {
                if (intList[i] % 100 == 0) {
                    intList.Insert(i, intList[i] - 1);
                    i++;
                }
            }
            Console.WriteLine(String.Join(",",intList)); */

            // 迭代并删除intList中能被100整除的元素
            /* for (int i = 0; i < intList.Count; i++) {
                if (intList[i] % 100 == 0) {
                    intList.RemoveAt(i);
                    i--;
                }
            }
            Console.WriteLine(String.Join(",",intList)); */

            // 将intList中的每个元素加1
            /* for (int i = 0; i < intList.Count; i++) {
                intList[i]++;
            }
            Console.WriteLine(String.Join(",",intList)); */

            // 截取intList的一段子列表，对子列表中的元素加1
            Console.WriteLine("=======intList篇===============");
            //intList.GetRange(1, 2);//1
            //List<int> seg = intList.GetRange(1, 2);//2
            //var seg = intList.GetRange(1, 2);//3
            //for (int i = 0; i < seg.Count; i++) {
            //    seg[i]++;
            //}
            //Console.WriteLine(String.Join(",", seg));//边
            //Console.WriteLine(String.Join(",", intList));//不变
            //Console.WriteLine("===========bookList篇===========");
            //var getBook = bookList.GetRange(1, 2);
            //for (int i = 0; i < getBook.Count; i++) {
            //    getBook[i].Price++;
            //}
            //Console.WriteLine(String.Join(",",getBook));//bian
            //Console.WriteLine(String.Join(",",bookList));//跟着变

            // 使用迭代器遍历intList
            // List<int>.Enumerator e = intList.GetEnumerator();
            // var e = intList.GetEnumerator();//0
            // Console.WriteLine(e.Current);//查看,不能盲目相信;Current:获取枚举数当前位置的元素
            // while (e.MoveNext()) {//MoveNext()往后移动一位，如果成功返回True,如果本身是最后一位，则返回False
            //     Console.WriteLine(e.Current);
            // }
            // Console.WriteLine(e.Current);//0
            //// 迭代器的默认行为是什么？
            // var ee = bookList.GetEnumerator();
            // Console.WriteLine(ee.Current);//null->空行
            // while (ee.MoveNext()) {
            //     Console.WriteLine(ee.Current);
            // }
            // Console.WriteLine(ee.Current);//null->空行

            //// 使用foreach遍历intList和bookList
            // foreach (var val in intList) {
            //     Console.WriteLine(val);
            // }

            // foreach (var vvaa in bookList) {
            //     Console.WriteLine(vvaa);
            // }

            // 使用foreach遍历intList和bookList时无法进行添加或删除操作
            // foreach (var ii in intList) {
            //     Console.WriteLine(ii);
            //     intList.Add(1000);//未经处理的异常:  System.InvalidOperationException: 集合已修改；可能无法执行枚举操作。
            // }
            // foreach (var item in bookList) {
            //     Console.WriteLine(item);
            //     intList.RemoveAt(1);//未经处理的异常:  System.InvalidOperationException: 集合已修改；可能无法执行枚举操作。
            // }//并且两次报错都在foreach()这行

            // 修改intList中的元素
            // foreach (var item in intList) {
            //     item++;//只读
            // }
            // foreach (var item in bookList) {//可以
            //     item.Price++;
            //     Console.WriteLine(item);//值类型和引用类型的区别
            // }

            // 求和
            int sum = 0;
            foreach (var item in intList) {
                sum += item;
            }
            Console.WriteLine(sum);
            sum = 0;
            // 使用ForEach方法求和
            intList.ForEach(v => sum += v);
            Console.WriteLine(sum);
        }
    }
}
```

