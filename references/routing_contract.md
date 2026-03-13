# 路由协议

本文件定义 `agent-delegate` 推荐使用的半结构化路由输出。

目标：
- 让主智能体在正式派发前先有一份可检查的路由计划
- 让多轮派发更容易复用
- 让失败重试、冲突仲裁、人工审阅更简单

---

## 最小协议

简单任务至少输出：

```text
task_type: {代码改动|调研总结|方案设计|数据处理|混合}
mode: {survey|implement|review|resolve|deliver}
batches:
  - batch: 1
    goal: {目标}
    agents: [{agent_type}]
    parallel: {true|false}
risks:
  - {风险}
fallback:
  - {降级策略}
```

---

## 完整协议

复杂任务建议输出：

```text
task_type: {代码改动|调研总结|方案设计|数据处理|混合}
mode: {survey|implement|review|resolve|deliver}
why_this_mode: {一句话说明为什么这样选}

batches:
  - batch: 1
    goal: {这一批要解决什么}
    agents: [{planner|explorer|analyst|worker|reviewer|tester|arbiter|documenter}]
    parallel: {true|false}
    ownership:
      - {如有写入，则列文件/目录/模块边界}
    expected_output:
      - {这一批应该产出什么}

entry_conditions:
  - {进入当前计划前必须成立的条件}

exit_conditions:
  - {本轮计划完成后必须拿到的结果}

risks:
  - {关键风险}

fallback:
  - {失败或上下文不足时的降级方案}
```

---

## 字段说明

- `task_type`
  - 用户任务的大类，用来辅助选 mode。
- `mode`
  - 本轮主导执行模式，不要同时填多个。
- `why_this_mode`
  - 可选，但建议保留，方便后续审阅。
- `batches`
  - 路由核心。按批次列出目标、agent 和并行方式。
- `ownership`
  - 只有涉及写入时才需要。必须明确边界。
- `expected_output`
  - 便于主智能体判断该批次是否达标。
- `entry_conditions`
  - 防止在上下文不够时过早派实现 agent。
- `exit_conditions`
  - 防止批次完成标准模糊。
- `risks`
  - 至少写最关键的 1-3 条。
- `fallback`
  - 至少写 1 条，说明失败时如何退化执行。

---

## 推荐校验清单

在正式派发前，主智能体至少检查：

1. 是否有两个 `worker` 指向同一写入范围。
2. 是否把强依赖任务错误并行了。
3. 是否在上下文不足时过早派了 `worker`。
4. 是否缺少验证或审查环节。
5. 是否给出了 fallback。

---

## 示例

```text
task_type: 代码改动
mode: implement
why_this_mode: 需求明确，目标是修复 bug 并完成验证

batches:
  - batch: 1
    goal: 定位根因
    agents: [explorer]
    parallel: false
    expected_output:
      - 根因判断
      - 影响范围
  - batch: 2
    goal: 完成修复
    agents: [worker]
    parallel: false
    ownership:
      - src/auth/*
    expected_output:
      - 修改文件清单
      - 最小实现说明
  - batch: 3
    goal: 做验证与审查
    agents: [tester, reviewer]
    parallel: true
    expected_output:
      - 验证结论
      - 风险清单

entry_conditions:
  - 已知 bug 现象和复现路径

exit_conditions:
  - 有可验证的修复方案
  - 有最小回归检查结果

risks:
  - 根因判断可能不完整
  - 登录链路回归风险较高

fallback:
  - 若根因不明确，退回 explorer 继续收集证据
  - 若测试不可运行，至少提供替代验证步骤
```
