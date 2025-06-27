智能体模拟器

```mermaid
%% 电梯控制程序流程图
%% 电梯控制程序流程图
graph TD
    %% 节点定义
    A[从外部环境读入环境状态] --> B{当前每部电梯是否到达某个楼层?}
    B -->|是| C{当前电梯是否有要在本层离开的乘客?}
    B -->|否| F[检查电梯是否有既定方向]
    C -->|是| G[停止，开门，等待乘客离开]
    C -->|否| D{当前电梯是否客满?}
    D -->|是| E[直接驶往前方的最近楼层]
    D -->|否| J[检查电梯是否有既定方向]
    G --> H[电梯接收当前层要进入，并前往匹配方向的所有乘客或者客满]
    H --> I[转到4步骤]
    I --> E
    F -->|有| K{检查电梯运行方向上是否有呼叫，或者电梯内是否有要前往前方的乘客}
    F -->|无| L{检查电梯内是否有想要前往某个方向的乘客}
    K -->|有| M[继续向前]
    K -->|无| N[确认关门，前往目的方向]
    L -->|有| O[转到4步骤]
    L -->|无| P{检查是否有搭乘呼叫}
    P -->|有| Q[转到8步骤]
    P -->|无| R[确认关门，前往目的方向]
    J --> S{检查电梯运行方向上是否有呼叫，或者电梯内是否有要前往前方的乘客}
    S -->|有| T[继续向前]
    S -->|无| U[确认关门，前往目的方向]
    O --> E
    Q --> S
    R --> V[检查是否有搭乘呼叫]
    V -->|有| W[转到8步骤]
    V -->|无| X[关门，停止]

    %% 样式设置
    style A fill:#D5E8D4,stroke:#333,stroke-width:2px
    style B fill:#FFD2D2,stroke:#333,stroke-width:2px
    style C fill:#FFD2D2,stroke:#333,stroke-width:2px
    style D fill:#FFD2D2,stroke:#333,stroke-width:2px
    style E fill:#FFF2CC,stroke:#333,stroke-width:2px
    style F fill:#FFD2D2,stroke:#333,stroke-width:2px
    style G fill:#FFF2CC,stroke:#333,stroke-width:2px
    style H fill:#FFF2CC,stroke:#333,stroke-width:2px
    style I fill:#D5E8D4,stroke:#333,stroke-width:2px
    style J fill:#FFD2D2,stroke:#333,stroke-width:2px
    style K fill:#FFD2D2,stroke:#333,stroke-width:2px
    style L fill:#FFD2D2,stroke:#333,stroke-width:2px
    style M fill:#FFF2CC,stroke:#333,stroke-width:2px
    style N fill:#FFF2CC,stroke:#333,stroke-width:2px
    style O fill:#D5E8D4,stroke:#333,stroke-width:2px
    style P fill:#FFD2D2,stroke:#333,stroke-width:2px
    style Q fill:#D5E8D4,stroke:#333,stroke-width:2px
    style R fill:#FFF2CC,stroke:#333,stroke-width:2px
    style S fill:#FFD2D2,stroke:#333,stroke-width:2px
    style T fill:#FFF2CC,stroke:#333,stroke-width:2px
    style U fill:#FFF2CC,stroke:#333,stroke-width:2px
    style V fill:#FFD2D2,stroke:#333,stroke-width:2px
    style W fill:#D5E8D4,stroke:#333,stroke-width:2px
    style X fill:#FFF2CC,stroke:#333,stroke-width:2px
```

从外部环境读入环境状态
1. 当前每部电梯电梯是否到达某个楼层？如果是，转2，否则转5
2. 当前电梯是否有要在本层离开的乘客？如果有，转5，否则转4
3. 当前电梯是否客满？如果是，转4，否则转5
4. 直接驶往前方的最近楼层
5. 停止，开门，等待乘客离开，转6
6. 电梯接收当前层要进入，并前往匹配方向的所有乘客或者客满，转4
7. 检查电梯是否有既定方向，如果有，转10，否则转9
8. 检查电梯运行方向上是否有呼叫，或者电梯内是否有要前往前方的乘客，如果有，继续向前，否则转10
9. 检查电梯内是否有想要前往某个方向的乘客，如有，转4，否则转11
10. 确认关门，前往目的方向
11. 检查是否有搭乘呼叫，如果有，转8，否则转10
12. 关门，停止，