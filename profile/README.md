<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ZeroTrustWork/.github/main/assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ZeroTrustWork/.github/main/assets/hero-light.svg" />
    <img alt="ZeroTrustWork — Never Trust, Always Verify" src="https://raw.githubusercontent.com/ZeroTrustWork/.github/main/assets/hero-dark.svg" width="100%" />
  </picture>
</p>

<p align="center">
  <b>🇨🇳 简体中文</b> &nbsp;|&nbsp; <a href="https://github.com/ZeroTrustWork/.github/blob/main/profile/README.en.md">🇺🇸 English</a>
</p>

<p align="center">
  <a href="https://github.com/ZeroTrustWork/community/issues/new?template=join-organization.yml"><b>🚀 申请加入组织</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ZeroTrustWork/community/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22"><b>🎯 新手任务池</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ZeroTrustWork/community/issues/new?template=idea-proposal.yml"><b>💡 提交技术提案</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ZeroTrustWork/community/discussions"><b>💬 社区讨论区</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ZeroTrustWork/community/blob/main/ROADMAP.md"><b>🗺️ 技术路线图</b></a>
</p>

---

## 🧭 组织定位与愿景（Our Mission）

**ZeroTrustWork** 是一个专注于 **AI Agent × 网络安全攻防与确定性验证** 的开源技术共同体。我们相信大模型在安全领域的下一代生产力不在于“单次对话碰运气”，而在于将 **零信任原则（Never Trust, Always Verify）** 注入智能体执行闭环：

> 让每一次漏洞判断、每一次工具调用、每一次代码定位都具备**可追溯证据、确定性沙箱边界与可复现审计链**。

---

## ⚡ 我们在构建什么（What We Build）

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>⚔️ 自主攻防与沙箱智能体</h3>
      <p><b>Autonomous Sec-Agents</b></p>
      <p>面向全断网隔离沙箱、跨周期持久记忆与多角色黑板协同（Planner / Solver / Observer）的自动化攻防智能体，聚焦零人工干预实战、优雅断点续跑与自适应防御机制。</p>
    </td>
    <td width="33%" valign="top">
      <h3>🛡️ 零信任漏洞核验与治理</h3>
      <p><b>Zero-Trust Vuln Verification</b></p>
      <p>基于不可变主张冻结、固定源码快照取证、SHA-256 证据护栏与严格结构契约的漏洞情报验证系统，拒绝“幻觉定罪”与“工具失效误判”。</p>
    </td>
    <td width="33%" valign="top">
      <h3>🔒 模型护栏与模块化战术</h3>
      <p><b>Guardrails &amp; Skill Ecosystem</b></p>
      <p>Prompt 注入隔离防线、畸形结构化输出自愈引擎，以及按领域标签动态按需装载的模块化 <code>SKILL.md</code> 安全战术规范与离线评测基准。</p>
    </td>
  </tr>
</table>

---

## 📦 公开入口与在研方向（Repositories & Incubation）

| 仓库 / 方向 | 当前状态 | 定位说明 | 参与入口 |
|---|---|---|---|
| [**ZeroTrustWork/community**](https://github.com/ZeroTrustWork/community) | `Public` · **Recruiting** | 组织开源中心：加入申请表单、技术路线图、RFC 提案与新手任务池 | [加入组织](https://github.com/ZeroTrustWork/community/issues/new?template=join-organization.yml) · [任务池](https://github.com/ZeroTrustWork/community/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) |
| [**ZeroTrustWork/.github**](https://github.com/ZeroTrustWork/.github) | `Public` · Active | 组织概览档案、视觉规范、贡献准则与安全响应基线 | [查看规范](https://github.com/ZeroTrustWork/.github/blob/main/CONTRIBUTING.md) |
| **Autonomous Combat Kernel** | `Incubating` | 离线断网容器内多智能体协作内核、防越界工具底座与持久黑板状态机 | [查看路线图 Track 1](https://github.com/ZeroTrustWork/community/blob/main/ROADMAP.md) |
| **Evidence-Guarded Audit & Eval** | `Incubating` | 确定性证据锚点校验、最小零幻觉评测基准与结构化输出修复套件 | [查看路线图 Track 2](https://github.com/ZeroTrustWork/community/blob/main/ROADMAP.md) |
| **Modular Security `SKILL.md` Spec** | `Open RFC` | 面向 Web / 内网 / 二进制 / 云原生安全的按需战术包标准与校验器 | [查看 Issue #1](https://github.com/ZeroTrustWork/community/issues) |

---

## 🤝 开发者招募：我们在寻找这样的你

无论你是专注底层调度、精通漏洞利用的极客，还是热爱构建高质感工程工具的开发者，这里都有可以直接落地的硬核课题：

| 招募角色 | 你将参与的核心课题 | 推荐技能栈 |
|---|---|---|
| **🤖 AI Agent 架构与调度开发** | 异步多角色黑板图谱调度、Prompt 注入清洗、多模型路由与结构化输出自愈 | `Python 3.11+`、`asyncio`、LangGraph / Agent Kernel、Pydantic |
| **🕵️ 安全研究与 CTF / 靶场极客** | Web / 内网 / Pwn / 云容器方向模块化 `SKILL.md` 战术沉淀、局部断网靶场搭建 | 渗透测试、CTF、Docker 靶场、静态/动态分析 |
| **⚡ 全栈与沙箱基础设施工程** | React / TypeScript 审计工作台、SSE 实时追踪、OCI 离线镜像与防越界工具底座 | `FastAPI`、`SQLite WAL`、`React` / `TypeScript`、Docker |
| **📐 数据治理与评测基准共建** | 高质量漏洞基准样本构建、确定性评价指标设计、零泄漏实验与技术文档撰写 | 数据工程、Benchmark 设计、Python 脚本 |

### 🌟 加入 ZeroTrustWork 你将获得什么？

- **硬核工程实践与团队协同**：直接参与面向顶级 AI 攻防挑战赛与开源安全基础设施的一线研发，拒绝空壳 Demo。
- **共同署名与开源影响力**：所有核心代码、RFC 标准、基准数据集与技术报告均严格保留贡献者署名与记录。
- **官方组织成员身份认证**：完成首个有效贡献或技术对接后，受邀成为 `@ZeroTrustWork` 正式成员，并在个人 GitHub 主页点亮组织徽章。
- **零官僚极客氛围**：全异步透明协作、问题驱动评审，尊重每一份有实证的代码和 Idea。

---

## 🚀 3 步极速加入（Join Us in 3 Steps）

1. **选定方向**：浏览 [社区中心路线图](https://github.com/ZeroTrustWork/community/blob/main/ROADMAP.md) 或筛选 [`good first issue`](https://github.com/ZeroTrustWork/community/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) 新手任务。
2. **提交申请（1 分钟）**：点击填写 [**🚀 组织成员加入申请表**](https://github.com/ZeroTrustWork/community/issues/new?template=join-organization.yml)，勾选你感兴趣的方向并简单介绍过往经历或 GitHub 作品。
3. **完成首次破冰**：认领 1 个新手任务提交 PR、或在 [Discussions](https://github.com/ZeroTrustWork/community/discussions) 发起一条高质量技术讨论，维护者审核后即发送组织成员邀请。

---

## 🛡️ 工程信条（Our Engineering Creed）

- **Evidence over Hallucination（证据优于幻觉）**：无事实不立结论，无法验证的推断必须诚实降级。
- **Sandbox Determinism（沙箱确定性）**：离线可复现、资源有边界、中断可优雅恢复。
- **Security by Default（默认安全边界）**：授权范围硬校验、零秘密硬编码、所有研究仅在显式授权的隔离环境中进行。

---

<p align="center">
  <sub>Built in the open by <b>ZeroTrustWork</b> · <a href="https://github.com/ZeroTrustWork/community">前往社区中心开始协作 →</a></sub>
</p>
