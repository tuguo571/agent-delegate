# 自动路由样例库

本文件给 `agent-delegate` 提供“任务 -> mode -> agent 组合 -> 批次”的参考样例。

使用原则：
- 先找最接近的样例，再按当前约束微调。
- 不要机械套用；若 ownership 冲突或上下文不足，优先降级。
- 若样例与当前任务不完全匹配，优先保留 mode 和批次思路，再调整 agent 数量。

---

## 1) 修单个 bug

用户任务：
```text
修复登录后页面白屏的问题，并确认不会影响现有登录流程。
```

推荐路由：
```text
task_type: 代码改动
mode: implement
batches:
  - batch: 1
    goal: 定位问题和影响范围
    agents: [explorer]
    parallel: false
  - batch: 2
    goal: 修复问题
    agents: [worker]
    parallel: false
  - batch: 3
    goal: 验证与回归检查
    agents: [tester, reviewer]
    parallel: true
```

---

## 2) 多文件独立改造

用户任务：
```text
把后台导出、邮件通知、日志埋点三个模块分别补齐错误处理。
```

推荐路由：
```text
task_type: 代码改动
mode: implement
batches:
  - batch: 1
    goal: 梳理每个模块的入口、边界和 ownership
    agents: [planner, explorer]
    parallel: true
  - batch: 2
    goal: 分模块实现
    agents: [worker, worker, worker]
    parallel: true
    ownership:
      - worker-1: 导出模块
      - worker-2: 邮件通知模块
      - worker-3: 日志埋点模块
  - batch: 3
    goal: 总体验证和审查
    agents: [tester, reviewer]
    parallel: true
```

注意：
- 只有在 3 个模块没有共享写入目标时，才允许 3 个 `worker` 并行。

---

## 3) 方案选型

用户任务：
```text
比较三种缓存方案，给我一个推荐，并说明为什么不选另外两个。
```

推荐路由：
```text
task_type: 方案设计
mode: survey
batches:
  - batch: 1
    goal: 收集每个方案的事实和约束
    agents: [explorer, explorer]
    parallel: true
  - batch: 2
    goal: 归纳比较并给出推荐
    agents: [analyst]
    parallel: false
  - batch: 3
    goal: 检查推荐是否遗漏关键风险
    agents: [reviewer]
    parallel: false
```

---

## 4) 代码评审

用户任务：
```text
帮我 review 这次改动，重点看回归风险和缺失测试。
```

推荐路由：
```text
task_type: 代码改动
mode: review
batches:
  - batch: 1
    goal: 找 bug / 找回归
    agents: [reviewer]
    parallel: false
  - batch: 2
    goal: 检查验证是否充分
    agents: [tester]
    parallel: false
```

---

## 5) 数据分析后出结论

用户任务：
```text
帮我分析近 30 天投放数据，找异常，再给业务结论。
```

推荐路由：
```text
task_type: 数据处理
mode: survey
batches:
  - batch: 1
    goal: 清点数据口径、范围、缺口
    agents: [explorer]
    parallel: false
  - batch: 2
    goal: 分析结果、找模式、形成判断
    agents: [analyst]
    parallel: false
  - batch: 3
    goal: 面向业务输出结论
    agents: [documenter]
    parallel: false
```

---

## 6) 多结论冲突

用户任务：
```text
两个 agent 对根因判断不一致，你来裁一下。
```

推荐路由：
```text
task_type: 混合
mode: resolve
batches:
  - batch: 1
    goal: 对照证据并裁决
    agents: [arbiter]
    parallel: false
```

---

## 7) 需求含糊的大任务

用户任务：
```text
把这个老系统整理一下，顺便优化性能和体验。
```

推荐路由：
```text
task_type: 混合
mode: survey
batches:
  - batch: 1
    goal: 先拆任务、划边界、识别风险
    agents: [planner]
    parallel: false
  - batch: 2
    goal: 按拆解结果分别探索
    agents: [explorer, analyst]
    parallel: true
```

注意：
- 这种任务不要直接派 `worker`。
- 必须先把范围缩小成几个明确子任务。
