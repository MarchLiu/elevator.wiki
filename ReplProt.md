智能体模拟器

```mermaid
%% 电梯控制程序流程图
graph TD
    %% 节点定义
    A[从外部环境读入环境状态] --> B{当前每部电梯是否到达某个楼层?}
    B -->|是| C
    B -->|否| F
    C{当前电梯是否客满?} -->|是| D[直接驶往前方的最近楼层]
    C -->|否| E[停止，开门，等待电梯接收所有乘客或者客满]
    F[检查电梯是否有既定方向] -->|有| G
    F -->|无| H
    G{检查电梯运行方向上是否有呼叫,或者电梯内是否有要前往前方的乘客} -->|有| I[继续向前]
    G -->|无| J
    H{检查电梯内是否有想要前往某个方向的乘客} -->|有| K[确认关门,前往目的方向]
    H -->|无| L{检查是否有搭乘呼叫}
    L -->|有| K
    L -->|无| M[关门，停止]

    %% 样式设置
    style A fill:#D5E8D4,stroke:#333,stroke-width:2px
    style B fill:#FFD2D2,stroke:#333,stroke-width:2px
    style C fill:#FFD2D2,stroke:#333,stroke-width:2px
    style D fill:#FFF2CC,stroke:#333,stroke-width:2px
    style E fill:#FFF2CC,stroke:#333,stroke-width:2px
    style F fill:#FFD2D2,stroke:#333,stroke-width:2px
    style G fill:#FFD2D2,stroke:#333,stroke-width:2px
    style H fill:#FFD2D2,stroke:#333,stroke-width:2px
    style I fill:#FFF2CC,stroke:#333,stroke-width:2px
    style J fill:#D5E8D4,stroke:#333,stroke-width:2px
    style K fill:#FFF2CC,stroke:#333,stroke-width:2px
    style L fill:#FFD2D2,stroke:#333,stroke-width:2px
    style M fill:#FFF2CC,stroke:#333,stroke-width:2px
```

基本流程设计：

从外部环境读入环境状态
1. 当前每部电梯电梯是否到达某个楼层？如果是，转2，否则转5
2. 当前电梯是否客满？如果是，转3，否则转4
3. 直接驶往前方的最近楼层
4. 停止，开门，等待电梯接收所有乘客或者客满
5. 检查电梯是否有既定方向，如果有，转6，否则转7
6. 检查电梯运行方向上是否有呼叫，或者电梯内是否有要前往前方的乘客，如果有，继续向前，否则转10
7. 检查电梯内是否有想要前往某个方向的乘客，如有，转8，否则转9
8. 确认关门，前往目的方向
9. 检查是否有搭乘呼叫，如果有，转8，否则转10
10. 关门，停止，