# Agent Delegate

给朋友分发和使用的简明说明。

---

## 这是什么

`agent-delegate` 是一个多智能体编排 skill。

它的目标是：
- 自动拆解任务
- 按任务类型分配合适的 agent
- 尽量并行执行互不冲突的子任务
- 最后由主智能体汇总结果

适合场景：
- 复杂任务拆解
- 多步骤代码修改
- 方案调研与比较
- 需要先分析再执行的任务
- 需要并行提速的任务

不适合场景：
- 很小的一步任务
- 不需要拆解和并行的简单问答
- 明显必须严格串行的一条短链路任务

---

## 目录结构

```text
agent-delegate/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── prompt_templates.md
    ├── routing_contract.md
    └── routing_examples.md
```

---

## 如何安装

把整个 `agent-delegate` 文件夹复制到对方机器的 Codex skills 目录下。

目标位置通常是：

```text
~/.codex/skills/agent-delegate
```

Windows 常见路径类似：

```text
C:\Users\你的用户名\.codex\skills\agent-delegate
```

安装后：
1. 确认目录结构完整，不要只拷贝 `SKILL.md`
2. 重启 Codex，或重新加载 skills
3. 在对话里显式使用 `$agent-delegate`

---

## 最推荐的分享方式

### 方式 1：直接发文件夹

把整个 `agent-delegate` 目录打包发给朋友。

优点：
- 最简单
- 不容易漏文件

### 方式 2：放进 Git 仓库

把这个 skill 单独放进一个仓库，让对方 clone 到 `~/.codex/skills/`。

优点：
- 方便后续更新
- 方便多人同步

### 方式 3：做成 skills 集合仓库

如果你后面还有别的 skill，可以把多个 skill 放进同一个仓库统一管理。

---

## 怎么触发使用

推荐直接在对话里写：

```text
使用 $agent-delegate 帮我拆解这个任务并自动分配 agent
```

也可以这样写：

```text
使用 $agent-delegate 先分析，再按批次并行执行
```

```text
使用 $agent-delegate 帮我安排 explorer、worker、reviewer
```

```text
这个任务有点复杂，使用 $agent-delegate 先做路由
```

---

## 典型用法

### 1) 修 bug

```text
使用 $agent-delegate 修复这个登录问题，并确保不回归
```

### 2) 做方案对比

```text
使用 $agent-delegate 比较这三个方案，并给出推荐
```

### 3) 复杂任务先拆解

```text
使用 $agent-delegate 先拆解任务，再决定哪些步骤可以并行
```

### 4) 多模块改动

```text
使用 $agent-delegate 帮我规划这几个模块的修改，避免写冲突
```

---

## 这个 skill 现在支持什么

当前主要角色有：
- `planner`
- `explorer`
- `analyst`
- `worker`
- `reviewer`
- `tester`
- `arbiter`
- `documenter`

当前主要能力有：
- 自动选 `mode`
- 自动分批
- ownership 边界控制
- 并行/串行判断
- 冲突仲裁
- fallback 降级
- 统一路由协议

---

## 关键参考文件

如果想深入看规则，重点看这几个文件：

- `SKILL.md`
  - skill 主规则
- `references/prompt_templates.md`
  - 各类 agent 的提示词模板
- `references/routing_examples.md`
  - 典型任务路由样例
- `references/routing_contract.md`
  - 路由对象格式

---

## 常见问题

### 1) 为什么朋友那里没生效

优先检查：
1. 有没有把整个目录都复制过去
2. `SKILL.md` 是否在 skill 根目录
3. 是否重启或重新加载了 skills
4. 是否显式写了 `$agent-delegate`

### 2) 为什么没有并行

因为这个 skill 会优先避免写冲突。

如果任务存在强依赖、上下文不够、或多个步骤共享写入目标，它会故意退化成串行。

### 3) 为什么没有直接派 worker

因为任务可能还不够清楚。

这个 skill 的设计是：
- 上下文不足时先探索
- 边界不清时先拆解
- 能并行再并行

---

## 给朋友的一段最小说明

你可以直接把下面这段发给朋友：

```text
这是一个 Codex skill，名字叫 agent-delegate。
作用是把复杂任务拆成多个子任务，自动分配不同 agent，并尽量并行执行。

安装方式：
把整个 agent-delegate 文件夹放到 ~/.codex/skills/ 下面。

使用方式：
在对话里写：
使用 $agent-delegate 帮我拆解这个任务并自动分配 agent
```

---

## 后续维护建议

如果你准备长期分享给别人，建议你后续再做两件事：

1. 给这个 skill 单独建 Git 仓库
2. 每次更新时维护一个简短变更记录

这样别人升级会更轻松。
