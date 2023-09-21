using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;
using System.Threading.Tasks;

namespace CanShu
{
    internal class Program
    {
        static void Main(string[] args)
        {
            //传值参数_值类型
            /*Student s01 = new Student();
            int y = 100;
            s01.AddOne(y);//101
            Console.WriteLine(y);//100*/

            //传值参数——yinyon类型
            /*Student stu = new Student() { Name = "King" };
            SomeMethod(stu);*/

            //ref
            /*Student s02 = new Student() { Name = "Marry" };
            Console.WriteLine("{0}, {1}",s02.GetHashCode(),s02.Name);
            RefMethod(s02);
            Console.WriteLine($"{s02.GetHashCode()}, {s02.Name}");
            Console.WriteLine("=================================");

            Student outterStu = new Student() { Name = "YuiYun"};
            Console.WriteLine("HashCode = {0}, Name = {1}",outterStu.GetHashCode(),outterStu.Name);
            Console.WriteLine("------------------------");
            IWantSideEffect(ref outterStu);
            Console.WriteLine("HashCode = {0}, Name = {1}",outterStu.GetHashCode(),outterStu.Name);*/

            //out
            /*Console.WriteLine("Input the First number:");
            string str01 = Console.ReadLine();
            double x = Convert.ToDouble(str01);
            Console.WriteLine(x.GetType().FullName + "\t" + x);*/

            /*double x = 0;
            bool b1 = double.TryParse(str01, out x);//string -> double ,result -> x
            if (b1 == false)
            {
                Console.WriteLine("Input Error!");
                return;
            }

            Console.WriteLine("Input the second number:");
            string str02 = Console.ReadLine();
            double y = 0;
            *//*double y = Convert.ToDouble(str02);
            Console.WriteLine(y.GetType().FullName + "\t" + y);*//*
            bool b2 = double.TryParse(str02, out y);
            if (b2 == false)
            {
                Console.WriteLine("Input Error!");
                return;
            }*/

            //TryParse
            /*Console.WriteLine("Please input one number:");
            string str03 = Console.ReadLine();
            double gg = 1000;
            bool b3 = DoubleTryParse.TryParse(str03, gg);
            //bool b3 = double.TryParse(str03, gg);
            if (b3 == true)
            {
                Console.WriteLine(double.Parse(str03) + 5555);
                //Console.WriteLine(str03 + 5555);
                //Console.WriteLine(gg + 5555);
            }
            else
            {
                Console.WriteLine("gg = {0}", gg);
                Console.WriteLine("THe number what you input is not a number.");
            }*/

            //string out
            /*MyStudent stu04 = null;
            bool b5 = MyStudentFactory.IsCreat(45, "Jiojio", out stu04);
            if (b5 == true)
            {
                Console.WriteLine("Student {0}, age is {1}",stu04.Name,stu04.Age);
            }*/

            //[] + pro
            //int[] Myints = new int[] {1, 2, 3, 4};
            //int[] Myints = {1, 2, 3, 4 };
            //int result01 = CalintArray(Myints);

            //use "params"
            /*int result01 = CalintArray(1, 2, 3, 4);
            Console.WriteLine(result01);

            //[]
            int x = 32;
            int y = 45;
            int z = x + y;
            Console.WriteLine("{0} + {1} = {2}.",z,y,x);

            //another []
            string str = "Marrry;Tom,Jion.Timi";
            string[] result = str.Split('.',';',',');
            foreach (var name in result)
            {
                Console.WriteLine(name);
            }*/

            //name age
            /*PrintImage("Jack",23);
            PrintImage(name:"Gamdel",age:23);
            PrintImage(age:23,name:"lsc");*/

            //可选
            //NoChance();

            //精确到小数点后几位
            /*//eg:
            double x = 3.1415926;
            //double y = x.R
            double y = Math.Round(x,4);
            Console.WriteLine(y);*/
            //use static class
            //double x = 3.1415926;
            //double y = x.Round(4);
            //Console.WriteLine(y);

            //use static method
            List<int> intList = new List<int>() {31, 22, 45, 67, 34, 25, 12 };
            bool result = AllGreaterThanThen(intList);
            Console.WriteLine(result);

            Console.ReadLine();
        }
        //methods
        static void SomeMethod(MyStudent stu)
        {
            stu = new MyStudent() { Name = "Tom" };//chushihua
            Console.WriteLine(stu.Name);//print
        }

        //ref
        static void RefMethod(MyStudent stu)
        {
            stu = new MyStudent() { Name = "Join" };
            Console.WriteLine(stu.GetHashCode() + ", " + stu.Name);
        }
        //new 创建一个新的dx,xiugai引用地址并修改值
        static void IWantSideEffect(ref MyStudent stu)
        {
            stu = new MyStudent()
            {
                Name = "JioJio"
            };
            Console.WriteLine("HashCode = {0},Name = {1}", stu.GetHashCode(), stu.Name);
        }
        //only change the value
        static void OtherSideEffect(ref MyStudent stu)
        {
            stu.Name = "Jingjing";
            Console.WriteLine("HashCode={0}, Name={1}", stu.GetHashCode(), stu.Name);
        }

        //[] + pro
        //static int CalintArray(int[] ints)
        static int CalintArray(params int[] ints)
        {//放进一个数组，计算总数值
            int sum = 0;
            foreach (var num in ints)
            {
                sum += num;
            }
            return sum;
        }
        
        //name age ,具名参数就是用来把输入的参数以“某种你所期望的”形式输出
        static void PrintImage(string name, int age)
        {
            Console.WriteLine("My name is {0}, and I'm {1} years old this year.",name,age);
        }

        //可选
        static void NoChance(string name = "Tony", int age = 44)
        {
            Console.WriteLine("Hello {0}， you are {1} years old.",name,age);
        }

        static bool AllGreaterThanThen(List<int> ints)
        {
            foreach (var num in ints)
            {
                if (num < 10)
                {
                    return false;
                }
            }

            return true;
        }
        




    }

    class Student
    {


        public void AddOne(int a)
        {
            a += 1;
            Console.WriteLine(a);
        }

        public string Name { get; set; }
    }

    //TryParse
    class DoubleTryParse
    {
        public static bool TryParse(string input, double result)
        {
            try
            {
                result = double.Parse(input);
                return true;
            }
            catch
            {
                result = 0;
                return false;
            }
        }
    }

    //string + out
    class MyStudent
    {
        public int Age { get; set; }
        public string Name { get; set; }

    }
    class MyStudentFactory
    {
        public static bool IsCreat(int stuAge,string stuName, out MyStudent result)
        {
            result = null;
            if (string.IsNullOrEmpty(stuName))
            {
                return false;
            }
            if (stuAge < 20 || stuAge > 80)
            {
                return false;
            }
            //result.Name = stuName;
            //result.Age = stuAge;
            result = new MyStudent()
            {
                Age = stuAge,
                Name = stuName
            };
            return true;
        }
    }

    //static class
    static class DoubleExtension
    {
        //public static double Round(double input, int digits)
        public static double Round(this double input, int digits)
        {
            double result = Math.Round(input, digits);
            return result;
        }
    }

}
