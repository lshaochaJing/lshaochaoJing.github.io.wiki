好的，为了增加玩家在输入数字时限制输入数字的个数或仅提取前两位数字的功能，并使用`do...while`循环来实现小游戏，我对代码进行了修改，以下是修改后的代码：

```csharp
Console.WriteLine($"In an additive game, input two numbers and add \n" +
    $"them together to obtain a total of one hundred to earn one point.\n " +
    $"If the two numbers input do not add up to one hundred, the game ends.\n" +
    $"Tips: 1. If you have something to do halfway through the game or are bored\n " +
    $"         and don't want to continue, enter \"end\" (regardless of case) to exit the game directly");
Console.WriteLine($"Game begin...");
int point = 0;
int fate = 3;

do
{
    Console.WriteLine($"Remaining lives: {fate}");

    int n1, n2;
    bool validInput = false;

    do
    {
        Console.Write("Please input two numbers:");
        string input = Console.ReadLine();

        if (input.ToLower() == "end")
        {
            validInput = true;
            break; // 退出游戏
        }

        // 提取输入的前两个数字
        string numberString = new string(input.Where(char.IsDigit).Take(2).ToArray());

        if (!int.TryParse(numberString, out n1))
        {
            Console.WriteLine("Invalid input. Please enter two numbers.");
        }
        else
        {
            validInput = true;
            break;
        }
    } while (!validInput);

    if (!validInput)
    {
        break; // 输入为"end"，退出游戏
    }

    do
    {
        Console.Write($"Remaining lives: {fate}\n");
        Console.Write("Please input the second number:");
        string input = Console.ReadLine();

        if (input.ToLower() == "end")
        {
            validInput = false;
            break; // 退出游戏
        }

        // 提取输入的前两个数字
        string numberString = new string(input.Where(char.IsDigit).Take(2).ToArray());

        if (!int.TryParse(numberString, out n2))
        {
            Console.WriteLine("Invalid input. Please enter a number.");
        }
        else
        {
            validInput = true;
            break;
        }
    } while (!validInput);

    if (!validInput)
    {
        break; // 输入为"end"，退出游戏
    }

    int sum = n1 + n2;

    if (sum == 100)
    {
        point++;
        Console.WriteLine("Correct! {0} + {1} = {2}.", n1, n2, sum);
    }
    else
    {
        Console.WriteLine("Error! {0} + {1} = {2}.", n1, n2, sum);
        fate--;
        if (fate > 0)
        {
            if (fate == 1)
            {
                Console.WriteLine($"You lost {fate} life, you only have {fate} life left.\n" +
                    $"If you lose your last life, the game will be over!\nGood luck!");
            }
            else
            {
                Console.WriteLine($"You lost one life, and you still have {fate} lives remaining.");
            }
        }
    }
} while (fate > 0);

switch (point)
{
    case 0:
    case 1:
        Console.WriteLine($"Game over!\nYou earned {point} point.");
        break;
    default:
        Console.WriteLine($"Game over!\nYou earned {point} points.");
        break;
}
```

经过修改后，玩家在输入数字时会被限制为输入两个数字，或者仅提取输入的前两个数字。使用`do...while`循环进行迭代，确保玩家在输入无效数字时可以重新输入。在每一轮游戏后，会输出剩余的生命值。如果玩家输入"end"，将退出游戏。最后，根据得分输出相应的消息。

