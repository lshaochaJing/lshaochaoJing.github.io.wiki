```csharp
        List<Student> intList = new List<Student>();
        for (int i = 0; i < 100; i++)
        {
            Student s = new Student(23);
            s.Grade = i;
            intList.Add(s);
        }
        Student.TotalStu();

        int TotalAge = 0;
        double TotalGrade = 0;
        foreach (var stu in intList)
        {
            TotalAge += stu.Age;
            TotalGrade += stu.Grade;
            Student.AvgAge = TotalAge / Student.StuCount;
            Student.AvgGrade = TotalGrade / Student.StuCount;
        }
        //调用方法
        Student.PrintAvgAge();
        Student.PrintAvgGrade();


    }
}
class Student
{
    //par
    public int Age;
    public double Grade;

    //static
    public static int AvgAge;
    public static double AvgGrade;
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
    public static void PrintAvgAge()//仅打印
    {
        Console.WriteLine($"All students' AvgAge is {AvgAge}.");
    }
    public static void PrintAvgGrade()//仅有打印输出结果，不计算
    {
        Console.WriteLine($"All students' AvgGrade is {AvgGrade}.");
    }
```