# 如何对方法进行 debug

● 设置断点（breakpoint）
● 观察方法调用时的 call stack
● Step-in、Step-over、Step-out
● 观察局部变量的值与变化

## call stack

**通过 call stack 可以直观的追溯方法调用链。**
![CallStack](call stack  通过 call stack 可以直观的追溯方法调用链。)

## Step-out

** Step-out（Shift + F11）用于跳出当前方法并返回到调用它的方法。 **
 **这在跨文件方法调用、大项目里面很有用，你想知道到底谁调用了这个方法，直接一个 Shift + F11 就跳过去了。**
[DeBug](https://www.bilibili.com/video/BV13b411b7Ht?t=2801.6&p=9)

**钉变量**
![钉变量](https://cdn.nlark.com/yuque/0/2018/png/101969/1541987485561-2410a6e1-6846-42c2-b2c9-6d2dbe37e021.png?x-oss-process=image%2Fresize%2Cw_677%2Climit_0)
