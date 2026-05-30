# astrbot_plugin_alive_persona_demo

AstrBot 活人感人设插件 demo 分享版。

这份目录可以直接分享给别人，不包含私人角色设定。默认人设是通用示例，可以在 `data/persona.json` 里改成自己的角色。

## 怎么改人设

打开：

```text
data/persona.json
```

优先改这些字段：

- `name`: 角色名字
- `identity`: 角色身份
- `personality`: 性格特点
- `speaking_style`: 说话风格
- `likes` / `dislikes`: 喜好和雷点
- `catchphrases`: 常用短句，少量即可
- `rules`: 行为边界
- `example_dialogues`: 示例回复，只放短句
- `special_users`: 特殊关系，可按 `user_id`、昵称或配置名匹配
- `work_knowledge`: 角色负责回答的固定知识

## 活人感参数

- `max_reply_chars`: 回复软长度限制，默认 60
- `short_reply_rate`: 随机短回概率
- `light_reply_rate`: 群聊轻轻接话概率
- `recent_context_limit`: 注入最近聊天条数
- `persona_flexibility`: 人设弹性，越高越不死板
- `trait_anchor_rate`: 显性体现人设特征的概率
- `catchphrase_cooldown`: 避免连续使用口头禅
- `identity_mention_policy`: 身份背景主动提及策略，建议 `rare`

## 命令

- `/persona`: 查看当前人设
- `/mood`: 查看当前心情
- `/memory`: 查看记忆和关系
- `/alive`: 查看活人感运行状态
- `/favorability`: 查看好感度，关闭时不显示数值

## 私人人设

如果你想本地保留私人人设，可以新建：

```text
data/persona_private.json
```

插件会优先读取 `persona_private.json`，没有它才读取 `persona.json`。
