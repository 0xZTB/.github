# 0xZTB · Zero-Trust Brigade (Full Text / 文字版)

> **Shatter the ceiling, verify every byte.**（敢于炸穿技术天花板，同时对每一字节的证据保持零信任。）

[返回中文视觉主页](https://github.com/0xZTB) · [English Visual Overview](./README.en.md) · [Community Hub](https://github.com/0xZTB/community)

---

## 组织定位（Origin & Mission）

**`0xZTB`** 源于团队创世代号 **「炸天帮（Zha · Tian · Bang）」**，英文展开为 **`Zero-Trust Brigade`**。我们是一支专注于 **AI Agent × 网络安全攻防与确定性验证** 的开源极客共同体，将零信任原则（Never Trust, Always Verify）注入智能体执行闭环，让每一次漏洞判断、工具调用与代码定位都拥有可追溯证据、隔离沙箱边界与可复现审计链。

## 三大技术路线（Tracks）

1. **Track 01 · 自主攻防与沙箱智能体（Autonomous Sec-Agents）**：面向全断网隔离沙箱、跨周期持久记忆与多角色黑板协同（`Planner / Solver / Observer`）的自动化攻防智能体。
2. **Track 02 · 零信任漏洞核验与治理（Evidence-First Audit）**：基于不可变主张冻结、固定源码快照取证、SHA-256 证据护栏与严格结构契约的漏洞情报验证系统。
3. **Track 03 · 模型护栏与模块化战术（Guardrails & SKILL.md）**：Prompt 注入隔离防线、畸形结构化输出自愈引擎，以及按标签动态装载的 `SKILL.md` 安全战术规范与离线评测基准。

## 公开仓库与开放课题

| 仓库 / 课题 | 状态 | 说明 | 入口 |
| :--- | :---: | :--- | :--- |
| **[0xZTB/community](https://github.com/0xZTB/community)** | `Public` | 组织开源中心：加入申请表、技术路线图、RFC 提案与新手任务池 | [加入组织](https://github.com/0xZTB/community/issues/new?template=join-organization.yml) · [Discussions](https://github.com/0xZTB/community/discussions) |
| **[0xZTB/.github](https://github.com/0xZTB/.github)** | `Public` | 组织概览档案、自适应 SVG 视觉规范、贡献准则与安全响应基线 | [CONTRIBUTING](../CONTRIBUTING.md) · [SECURITY](../SECURITY.md) |
| **Issue #1 · `SKILL.md` Spec & Validator** | `Open RFC` | 模块化安全战术技能规范与离线校验器 | [查看 Issue #1](https://github.com/0xZTB/community/issues/1) |
| **Issue #2 · Evidence Benchmark Suite** | `Good First Issue` | 面向大模型零幻觉核验的最小证据链样本集 | [查看 Issue #2](https://github.com/0xZTB/community/issues/2) |
| **Issue #3 · Sandbox Preflight Guard** | `Good First Issue` | 离线沙箱自检与防越界目标拦截工具 | [查看 Issue #3](https://github.com/0xZTB/community/issues/3) |

## 3 步加入 `0xZTB`

1. 浏览 [ROADMAP](https://github.com/0xZTB/community/blob/main/ROADMAP.md) 或筛选 [`good first issue`](https://github.com/0xZTB/community/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)。
2. 填写 [组织成员加入申请表](https://github.com/0xZTB/community/issues/new?template=join-organization.yml)，介绍技术栈与方向。
3. 完成首个 PR 或参与一次 [Discussions](https://github.com/0xZTB/community/discussions) 讨论，经维护者确认后受邀成为 `@0xZTB` 正式成员。

## 招募角色

- **AI Agent 架构与调度开发**：`Python 3.11+`、`asyncio`、LangGraph / Agent Kernel、Pydantic
- **安全研究与 CTF / 靶场极客**：渗透测试、CTF、Docker 靶场、静态/动态分析
- **全栈与沙箱基础设施工程**：`FastAPI`、`SQLite WAL`、`React` / `TypeScript`、Docker
- **数据治理与评测基准共建**：数据工程、Benchmark 设计、Python 脚本

## 工程信条（Engineering Creed）

- **Evidence over Hallucination**：无事实不立结论，无法验证的推断必须诚实降级。
- **Sandbox Determinism**：离线可复现、资源有边界、中断可优雅恢复。
- **Security by Default**：授权范围硬校验、零秘密硬编码、所有研究仅在显式授权的隔离环境中进行。
