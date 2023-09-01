也需要在不安全的上下文中。 
现实工作中用得很少，当做知识了解一下即可。
如何设置unsafe环境，详情请参考：《基本操作符之sizeof 操作符》篇


***
class Program
{
    static void Main(string[] args)
    {
        unsafe
        {
            Student stu;
            stu.ID = 1;
            stu.Score = 99;

            // & 取地址
            Student* pStu = &stu;
            pStu->Score = 100;
            // * 取引用
            (*pStu).Score = 1000;

            Console.WriteLine(stu.Score);
        }
    }
}

struct Student
{
    public int ID;
    public long Score;
}
***

可参考：https://blog.csdn.net/xiaoyaolangwj/article/details/115280383