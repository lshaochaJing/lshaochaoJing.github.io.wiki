```csharp
/* 导入必要的命名空间 */
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

/* 声明命名空间 WeiTuoSample001 */
namespace WeiTuoSample001 {
    /* 声明类 Program */
    internal class Program {
        /* 声明 Main 方法 */
        static void Main(string[] args) {
            /* 创建一个 Cal 对象 */
            Cal cal1 = new Cal();
            /* 创建 MyDelTest 委托并指定其为 Add 方法的引用 */
            MyDelTest dele01 = new MyDelTest(cal1.Add);
            double x = 45;
            double y = 456;
            //dele01(x, y);
            
            /* 将 Copy 方法也添加到委托链中 */
            dele01 += cal1.Copy;
            
            /* 调用委托链中的方法 */
            dele01(354.5, 67.234);

            /* 创建 CalculateT<double> 对象 */
            CalculateT<double> calculateT = new CalculateT<double>();
            /* 创建 MyFinallyDeleT<double> 委托并指定其为 Add 方法的引用 */
            MyFinallyDeleT<double> fun1 = new MyFinallyDeleT<double>(calculateT.Add);

            //fun1 += calculateT.Sub;

            /* 调用委托并输出结果 */
            Console.WriteLine(fun1(234, 455));

            /* 创建 CalculateT<int> 对象 */
            CalculateT<int> calculateT1 = new CalculateT<int>();
            /* 创建 MyFinallyDeleT<int> 委托并指定其为 Sub 方法的引用 */
            MyFinallyDeleT<int> myFinallyDeleT = new MyFinallyDeleT<int>(calculateT1.Sub);
            
            /* 将 Div 方法也添加到委托链中 */
            myLastlyDeleT += (new CalculateT<int>().Div);
            
            /* 调用委托并输出结果 */
            Console.WriteLine(myFinallyDeleT(356, 0));
        }
    }

    /* 声明类 Cal */
    class Cal {
        /* 声明 Add 方法 */
        public void Add(double a,double b) {
            /* 计算并输出两个数的和 */
            double res = a + b;
            Console.WriteLine("{0} + {1} = {2}.",a,b,res);
        }
        
        /* 声明 Copy 方法 */
        public void Copy(double a,double b) {
            /* 输出一段文字 */
            Console.WriteLine("I'm making CodeNet");
        }

    }

    /* 声明委托 CalTestOne */
    delegate double CalTestOne(double a, double b);

    /* 声明类 Calculate */
    public class Calculate {
        /* 声明 Add 方法 */
        public double Add(double a,double b) {
            /* 返回两个数的和 */
            return a + b; 
        }
        
        /* 声明 Sub 方法 */
        public double Sub(double a,double b) {
            /* 返回两个数的差 */
            return a - b;
        }
        
        /* 声明 Mul 方法 */
        public double Mul(double a,double b) {
            /* 返回两个数的积 */
            return a * b;
        }
        
        /* 声明 Div 方法 */
        public double Div(double a,double b) {
            /* 判断除数是否为零 */
            if(b == 0) {
                /* 如果除数为零，输出错误信息并返回正无穷 */
                Console.WriteLine("在除法运算中，除数不能为零。");
                return double.PositiveInfinity;
            } else {
                /* 如果除数不为零，返回两个数的商 */
                return a / b;
            }
        }
    }

    /* 声明委托 CalTwo */
    delegate int CalTwo(int a, int b);

    /* 声明类 Calculate2 */
    public class Calculate2 {
        /* 声明 Add 方法 */
        public int Add(int a,int b) {
            /* 返回两个数的和 */
            return a + b;
        }
        
        /* 声明 Sub 方法 */
        public int Sub(int a,int b) {
            /* 返回两个数的差 */
            return a - b;
        }
        
        /* 声明 Mul 方法 */
        public int Mul(int a,int b) {
            /* 返回两个数的积 */
            return a * b;
        }
        
        /* 声明 Div 方法 */
        public int Div(int a,int b) {
            /* 判断除数是否为零 */
            if(b == 0) {
                /* 如果除数为零，输出错误信息并返回除数 */
                Console.WriteLine("分数的分母不能为零。");
                return b;
            } else {
                /* 如果除数不为零，返回两个数的商 */
                return a / b;
            }
        }
    }

    /* 声明委托 MyFinallyDeleT<T> */
    delegate T MyFinallyDeleT<T>(T a, T b);

    /* 声明类 CalculateT<T> */
    class CalculateT<T> {
        /* 声明 Add 方法 */
        public T Add(T a,T b) {
            /* 返回两个数的和 */
            return (dynamic)a + b;
        }
        
        /* 声明 Sub 方法 */
        public T Sub(T a,T b) {
            /* 返回两个数的差 */
            return (dynamic)a - b;
        }
        
        /* 声明 Mul 方法 */
        public T Mul(T a,T b) {
            /* 返回两个数的积 */
            return (dynamic)a * b;
        }
        
        /* 声明 Div 方法 */
        public T Div(T a,T b) {
            /* 判断除数是否为零 */
            if((dynamic)b == 0) {
                /* 如果除数为零，输出错误信息并返回除数 */
                Console.WriteLine("在除法运算中，除数不能为零。");
                return b;
            } else {
                /* 如果除数不为零，返回两个数的商 */
                return (dynamic)a / b;
            }
        }
    }
}
```