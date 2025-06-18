#架构设计

这里我们总是选择达成某一个功能的最短路径，所以部分设计和实现包含了被简化的内容，还有些会随着工程推进做升级。

## 假设和约定

楼宇可能有很多种构型，这里我们首先假设一种构型，并作适当简化:
 - 4 部电梯
 - 25层楼
 - 4部电梯都可以到达所有的楼层
 - 电梯运行起来后，每三秒移动一层楼
 - 不考虑电梯运动的加减速，但是电梯如果在某一层停下，至少会停留5秒种，并且每上下一位乘客，延长3秒
 - 乘客在起点楼层选择上或者下，其中一层只能向上，顶层只能向下。
 - 进入轿厢后，乘客选择目的楼层
 - 我们假设每一位乘客都是理性人，这样我们可以用简洁的原子化模型表现人流
  - 不会重复按键
  - 不会按错楼层
  - 进入电梯后，会立即确认目的楼层，并且目的楼层总是与其选择的搭乘方向相符
  - 等待电梯的乘客会一直等待
  - 大多数乘客都是在一楼和某一楼层之间往返，但是也有极少数会选择一个随机的起止位置。
 - 电梯所在楼层不会超出`[1, 25]`，当到达边界时，会自动停止。

*备注* 实际上也存在呼叫电梯时直接选择目的楼层的设计，我们可以在后续的开发中设计对应的场景。

## 最简模型

基于前述的假设，我们可以跳过算法程序的上传和管理，直接构造运行场景的程序。

对于每一次模拟实验，我们需要构造一个运行环境，这个环境可以程序化的传入消息，这样我们可以构造能够重放的 script，也可以与算法程序交互。这个概念并不新颖，在游戏开发中，我们称这种场景为“副本”、“房间”或“棋局”等等，对于强化学习，这是“环境”或者仿真。

### 最简实现

一个完整的最简单功能，可以剪裁为以下场景：

1. 通过 GUI 展现一个建筑物仿真环境，展现四部电梯的运行情况
1. 启动场景，导入预设的乘客行为脚本
1. 响应乘客行为，与算法通信，调度电梯
1. 直至完成预设的步骤，将所有出现的乘客运送到目的地
1. 统计运行过程的各种数据

我们简单的使用一组PostgreSQL代替 Actor 实例和 MQ 组件。

```postgresql
create table scene(
    id serial primary key ,
    finished boolean default false,
    meta jsonb default '{}'::jsonb,
    content jsonb default '{}'::jsonb,
    created_at timestamp default now(),
    updated_at timestamp default now()
);
create index idx_scene_meta on scene using gin(meta);
create index idx_scene_finished on scene(finished);

create table message(
    id serial primary key,
    scene_id int references scene(id) on delete cascade ,
    meta jsonb default '{}'::jsonb,
    content jsonb default '{}'::jsonb,
    created_at timestamp default now()
);
create index idx_message_meta on message using gin(meta);
create index idx_message_created on message(created_at);

create table output(
    id serial primary key,
    scene_id int references scene(id) on delete cascade ,
    meta jsonb default '{}'::jsonb,
    content jsonb default '{}'::jsonb,
    created_at timestamp default now()
);
create index idx_output_meta on output using gin(meta);
create index idx_output_created on output(created_at);
```

这种技巧可以为我们省掉在B/S架构中比较困扰的并发冲突问题。当然，如果是访问量巨大的开放互联网项目，这种机构会暴露出明显的性能问题，但是对于我们这个电梯项目，它已经可以胜任。