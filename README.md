# Agent Loop — 多智能体协作开发框架

Planner → Builder → Reviewer 五 Agent 架构，用于自动化代码审查和迭代开发。

## 使用方式

在目标项目的 `.codebuddy/` 目录下运行：

```
加载 loop-engine skill，跑一次 Loop。
```

详见 [使用文档](agents/HOWTO.md)。

## 目录结构

```
├── agents/       ← Agent 定义（Master/Planner/Builder/Reviewer/User）
├── scenes/       ← 场景插槽（模板见 _template.md）
├── skills/       ← Skill 包（loop-engine 调度器 + master 搜索 + user-reviewer UX 审查）
├── project/      ← 项目级静态 Spec
└── memory/       ← 运行时状态（loop-state / runtime-spec / lessons-learned）
```
