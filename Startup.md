首先，我们构造一个足够简单的场景：
1. 项目初始化，此时在一楼停有若干电梯（默认4部）。
2. 一个乘客在一楼呼叫电梯，前往2楼
3. 其中一部电梯应保持停止，开门。
4. 三秒后检查电梯状态，此时之前开门的电梯中应存在一个前往2楼的乘客
5. 此时其它电梯应该无人，处于停止状态
6. 此时应该没有等待电梯的乘客。

不失一般性，我们这里约定楼层遵循计算机编程中常规的索引定义，从0开始，0表示第一层。后面我们也遵循这个结果。

我们尝试将这个场景具体化。
一个完整的电梯测试框架的运行架构应该包含

1. 控制和管理GUI
2. 框架运行服务器
   1. web 服务
   2. docker 运行环境
   3. 智能体docker 实例
3. 场景环境实例（Env）
4. 电梯控制算法实例（Agent）

我们观察如下的场景 

![Run Once](https://github.com/MarchLiu/elevator/blob/main/doc/figs/run-once.png)

运行一个最小的实例，我们并不需要这样一个完整的架构
* 测试时，我们可以跳过交互逻辑，仅实现运行过程
* 我们可以跳过 Docker 控制相关的部分，直接实现一个能够和 Env 运行在一起的 Agent。
    * 实际上 Docker 的基本控制功能我们在最初的探索阶段就做过 [issues 2](https://github.com/MarchLiu/elevator/issues/2)。这暗示了 Docker 相关的控制逻辑可以划分为独立的开发任务
    * 我们仅需通过这个开发过程，实现了一个用于测试的紧凑的内存 Agent，通过这个[编码过程](https://github.com/MarchLiu/elevator/blob/3f8501a8df95d4fff156515bdecd5afa418d45ce/backend/test/models/env_tests.py)，我们可以确认，在未来的完整功能集中，我们也需要一个同样的控制接口与 Docker 交互
* 我们需要一个可运行的Agent，同样我们也需要找到Agent的最小实现集合
* 在第一个开发过程中，我们仅需要测试 Env 向 Agent 传递状态，Agent 收到状态以后计算出第一步响应。那么我们仅需要开发：
    * Env 和 Agent 的构造和初始化
    * Env 向 Agent 发送当前状态
    * Agent 反馈响应，停止并打开一个电梯，我们可以约定这就是第一个电梯
    * Env 接收乘客

前面这个过程，足以验证 Env、Env投放的状态（EnvMap类型）Message和Agent的接口是否能够正常的交互。同时，我们构造的TestAgent，其控制逻辑完全可以用于未来运行于Docker中的Agent实现。

实际上，这个过程我们已经提交，在 [d45ce](https://github.com/MarchLiu/elevator/commit/3f8501a8df95d4fff156515bdecd5afa418d45ce) 。后面的开发，我们也遵循同样的方式，逐步拆解，逐个寻找最小实现，然后完成它。

在项目根目录运行
```bash
source venv/bin/activate
export PYTHONPATH=`pwd`/backend
python backend/test/models/env_tests.py
```
可以运行这个测试程序。

在前面的讨论中我们可以发现：
* 设计和实现不一定有严格的先后顺序，开发可以在一些功能设计明确后就开始，而一些开发过程可以反过来促进设计工作，这对于小团队，或者科研、探索类型的开发任务中，尤其重要。
* 设计和规划的足够细致，就会发现很多开发任务没有先后依赖，可以并行的进行。设计越明确，越细致，往往任务就更容易分解。