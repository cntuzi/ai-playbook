# 个人外脑（三）｜Agent 的双重角色与记忆工具选型

> 2026-12-29 · 设计讨论稿

## 一、OpenViking 解决什么问题？

假设今天用 Claude Code 讨论了一个项目，明天换成 Codex，后天又用 DSH。怎样让这些 Agent 接着使用之前的资料、记忆和方法？

[OpenViking](https://github.com/volcengine/OpenViking) 是给 Agent 使用的上下文数据库（Context Database）。它通过虚拟文件系统组织上下文，让不同的 Agent 共享三类资产。

| 类型 | 内容 |
| --- | --- |
| Resources 资源 | 文档、代码、项目资料、业务知识 |
| Memories 记忆 | 个人偏好、历史决策、事实、执行经验 |
| Skills 技能 | 操作方法、工作流程、可复用能力 |

OpenViking 提供[三级上下文加载](https://docs.openviking.ai/zh/concepts/context-model)。

- **L0 摘要**　先看一句话的目录摘要，判断是否相关。
- **L1 概览**　了解目录中的核心内容，判断如何使用。
- **L2 详情**　需要时再读取完整正文。

Agent 可以按需获取上下文，减少重复解释和 Token 消耗。

OpenViking 提供了 [Claude Code](https://docs.openviking.ai/zh/agents/claude-code)、[Codex](https://docs.openviking.ai/zh/agents/codex)、[Pi](https://docs.openviking.ai/zh/agents/pi) 和 [DeepSeek Harness（DSH）](https://docs.openviking.ai/zh/agents/dsh) 等接入方案，通过 Hooks、插件和 MCP 自动召回、记录和沉淀上下文。omp 的兼容性仍需单独验证。

## 二、GBrain 和 OpenViking 的区别

| 能力 | [GBrain](https://github.com/garrytan/gbrain) | [OpenViking](https://github.com/volcengine/OpenViking) |
| --- | --- | --- |
| 核心定位 | Agent 共享的长期记忆 | Agent 共享的上下文数据库 |
| 知识组织 | Markdown、知识图谱、引用关系 | 虚拟文件系统、目录层级 |
| 跨 Agent 记忆 | 支持 | 支持 |
| 历史决策追溯 | 重点能力 | 支持 |
| 技能与经验管理 | 支持 | 重点能力 |
| 上下文按需加载 | 支持 | L0、L1、L2 分层设计 |
| 自动记忆沉淀 | 支持 | 支持 |
| 行动记录与策略 | 已有相关能力 | 更侧重上下文管理 |
| 自部署模型依赖 | 基础检索可以无模型运行 | 标准部署需要嵌入模型和视觉语言模型服务 |

GBrain 的[官方工具清单](https://github.com/garrytan/gbrain/blob/stable/docs/TOOL_CATALOG.md)还包括行动账本、Agent 策略、后台任务和跨 Agent 任务上下文。之前把它简单归为知识库，低估了它的覆盖范围。

## 三、Agent 生态中的超级大脑

![我日常与 Claude Code、Codex、omp、DSH 等 Agent 交互。超级大脑包括全局指挥、认知与记忆、上下文与能力、自主演化。Agent 组织与执行覆盖甲公司、乙公司、个人成长和家庭生活。](./assets/agent-ecosystem.svg)

[单独查看可编辑的架构图](./assets/agent-ecosystem.svg)

**Agent 同时具有两种身份。**

- **交互入口**。我可以在任意 Agent 中表达意图、讨论问题、作出决定。
- **执行资源**。超级大脑可以在授权范围内调动不同 Agent 完成工作。

我无需专门打开另一个 AI 工作台才能使用超级大脑。

## 四、我的判断

| 项目 | 重点 |
| --- | --- |
| GBrain | 长期认知、跨 Agent 连续性、决策追溯 |
| OpenViking | 上下文组织、自动召回、经验与技能积累 |
| 超级大脑 | 全局意志、条块关系、跨组织统筹、Agent 指挥、结果闭环、自主演化 |

两个项目都值得深入研究。它们的能力有大量重叠，没有必要同时部署两套基础设施。

[OpenViking 官方标准自部署](https://github.com/volcengine/OpenViking#readme)依赖 Python，与我希望避开 Node.js 和 Python 的技术约束存在冲突。

回头看“北辰”这次尝试，最大的偏差是把产品的中心放在了独立应用上，忽略了 **Agent 才是我日常工作的原生入口**。

[下一篇 · 个人外脑（四）｜GBrain 与 OpenViking 的读写分工](./超级知识库与智能运行层.md) · [回到整体架构](./个人超级大脑的整体架构.md) · [回到条块与元能力](./从横纵时间到个人超级大脑.md) · [返回碎碎念目录](../README.md)
