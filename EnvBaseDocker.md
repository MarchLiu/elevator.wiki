任务 issue 
 - [#2](https://github.com/MarchLiu/elevator/issues/2)

这个任务旨在验证如何通过 stdin/stdout 与docker 实例交互，完成有状态和无状态的算法执行过程。

我们的一阶段目标是实现linux二进制程序、python和java三类程序的容器化运行。 #2 实现了 python 类型的程序验证。

由 Python 程序开始并非最简程序结构，选择这个路径是因为 Python 脚本最容易修改，可以尽快完成。而如果docker可以正确与python脚本交互，也就应该能够与二进制程序和java jar交互。