当说“操作符在C#中就是方法和函数的简记法”时，意思是在C#中，许多操作符实际上是对应的预定义方法或函数的简写形式。

在C#中，操作符可以看作是一种语法糖，使我们能够以简洁的方式执行常见的操作，而不需要显式地调用方法或函数。

例如，我们在使用加法操作符 `+` 时，实际上是调用了 `System.Int32` 类中定义的 `op_Addition` 方法。这个方法会执行两个整数相加的操作，并返回结果。通过使用操作符，我们可以像 `int result = 2 + 3;` 这样简洁地完成加法运算。

类似地，减法操作符 `-` 对应 `op_Subtraction` 方法，乘法操作符 `*` 对应 `op_Multiply` 方法，除法操作符 `/` 对应 `op_Division` 方法等等。其他操作符也有对应的方法实现。

使用操作符的好处是可以提高代码的可读性和简洁性。我们可以直接使用操作符来进行常见的操作，而无需关心具体的实现细节。

当然，C#也提供了自定义操作符的能力，通过重载相应的方法来定义自己的操作符行为。这允许我们创建自己的类型，并像使用内置类型一样使用操作符来进行操作。

总结起来，当说“操作符在C#中就是方法和函数的简记法”时，强调了操作符是对应方法或函数的简写形式，使用它们可以使代码更加简洁、可读性更高，并且还可以自定义操作符来扩展C#的功能。


```csharp
namespace ExpressionSample
{
    internal class Program
    {
        static void Main(string[] args)
        {
            //textOne
            int s, y;
            s = 4;
            y = 5;
            int res01 = s / y;
            Console.WriteLine(res01);

            double num1 = 4.0;
            double num2 = 5.0;
            double res02 = num2 / num1;
            Console.WriteLine(res02);
            Console.WriteLine();

            //textTwo
            Person person01 = new Person("Berry");
            Person person02 = new Person("Berry's wife");
            //person01.Name = "Beery";
            //person02.Name = "Beery'wife";
            //List<Person> nation = Person.GetMarry(person01, person02);
            List<Person> nation = person01 + person02;
            foreach(Person p in nation)
            {
                Console.WriteLine(p.Name);
            }
            Console.WriteLine();

            //textThree






            Console.ReadKey();

        }
    }
    //textTwo
    class Person
    {
        public string Name;

        //构造函数
        public Person()
        {
            
        }
        public Person(string pName)
        {
            this.Name = pName;
            
        }

        //method
        //public static List<Person> GetMarry(Person p1,Person p2)
        //操作符在C#中就是方法和函数的简记法
        public static List<Person> operator +(Person p1, Person p2)
        {
            List<Person> people = new List<Person>();
            people.Add(p1);
            people.Add(p2);
            for (int i = 0; i < 11; i ++)
            {
                Person child = new Person();
                child.Name = p1.Name + " & " + p2.Name + "'s child.";
                people.Add(child);

            }

            return people;

        }


    }


}

```