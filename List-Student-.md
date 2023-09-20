```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ClassSampleCode
{
    internal class Program
    {
        static void Main(string[] args)
        {
            //feild
            //new
            //Student stu01 = new Student();
            //stu01.Age = 36;
            //stu01.Grade = 88.8;

            //Student stu02 = new Student();
            //stu02.Age = 23;
            //stu02.Grade = 66.6;

            //Student.TotalStu();
            //List<int> intList = new List<int>{ };//No
            List<Student> intList = new List<Student>();
            for (int i = 0; i < 100; i++)
            {
                Student s = new Student(23);
                s.Grade = i;
                intList.Add(s);
            }
            Student.TotalStu();

        }
    }
    class Student
    {
        //par
        public int Age;
        public double Grade;

        //static
        public static int AvgAge;
        public static double AvgDrade;
        public static int StuCount;

        //Meth
        public Student()
        {
            Student.StuCount++;
        }
        public Student(int StuAge)
        {
            this.Age = StuAge;
            StuCount++;
        }
        public Student(int StuAge, double StuGrade)
        {
            this.Age = StuAge;
            this.Grade = StuGrade;
            Student.StuCount++;
        }

        //meth
        public static void TotalStu()//int
        {
            //return StuCount;
            Console.WriteLine($"Total number of students is {StuCount}.");
        }
    }

}
```