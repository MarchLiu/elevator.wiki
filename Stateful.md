# 状态管理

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