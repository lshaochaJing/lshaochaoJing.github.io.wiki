```csharp
//while()
int grade = 0;
bool isContinue = true;
while (isContinue)
{
    Console.Write("Please input the first number:");
    string str01 = Console.ReadLine();
    int num01 = int.Parse(str01);

    Console.Write("Please input the second number:");
    string str02 = Console.ReadLine();
    int num02 = int.Parse(str02);

    int sum = num01 + num02;
    if (sum == 100)
    {
        grade++;
        //Console.WriteLine($"Correct!{0} + {1} = {2},{num01}{num02}{sum}");
        Console.WriteLine("Correct!{0} + {1} = {2}",num01,num02,sum);
    }
    else
    { 
        Console.WriteLine("Error!{0} + {1} = {2}",num01,num02,sum);
        isContinue = false;

    }
}
Console.WriteLine($"Game Over! TotalGameCount is {grade} times.");
```