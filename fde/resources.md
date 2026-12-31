# 三家官方 FDE 学习资源对照

> 收录 Anthropic、Palantir、OpenAI 三家与 FDE（前线部署工程师）直接相关的官方学习路径与课程映射。精选直达入口见 [官方课程](../courses.md)，各站完整课程表与课时口径存档见 [源站清单](../catalog.md)。

## 一、Anthropic 官方《Claude Forward Deployed Engineer》学习路径

- **平台**：Anthropic Partner Academy（Skilljar），2026-11-30 核查收录
- **地址**：[anthropic-partners.skilljar.com/path/claude-fde](https://anthropic-partners.skilljar.com/path/claude-fde)
- **规模**：11 个条目（10 门 Skilljar 课程＋1 篇 Claude Academy 教程），约 9.5 小时，自定进度；公开页可见课时合计约 100 课（其中 1 门未公开课时清单、1 篇为教程）
- **受众**：会写软件、且直接与客户团队合作过的人——与本站讲的 FDE 定位一致
- **三组结构**：
  1. **基础**：AI 能力与局限、AI 熟练度·开发者、Claude 平台与模型基础、如何选 Claude 模型
  2. **构建类**：Claude Platform 101、Claude Code 101、[Claude Code 实战（Claude Code in Action）](https://academy.claude.com/courses/claude-code-in-action)、MCP 简介（Introduction to MCP）、代理技能简介（Introduction to Agent Skills）——公开课均可在 [Claude Academy 课程目录](https://academy.claude.com/courses) 查阅
  3. **交付试点类（FDE 专属）**：`Delivery Methodology`（交付方法论）、`Driving Enterprise Adoption of Claude`（推动企业采用 Claude）
- **核心价值**：最后两门是这条路径的 FDE 专属部分——试点怎么设计、ROI 怎么量、如何分阶段推广，正是 Echo＋Delta 干活的方法论；其余 9 门与 Claude Developer 路径共享
- **访问**：课程免费，但注册学习需 Skilljar 账号，路径注册面向 Claude Partner Network 成员；学完可衔接 *Claude Certified Developer - Foundations* 认证考试
- **完整目录**：见 [源站清单第三节](../catalog.md)

## 二、Palantir 官方《Palantir Learn》学习路径与认证体系

- **平台**：Palantir Learn，2026-12-11 收录目录
- **地址**：[learn.palantir.com](https://learn.palantir.com/)
- **定位**：FDE 模式的源头厂商官方学习平台；公开站不以「FDE」命名单门课（FDE 是其内部岗位），而是按 **Foundry + AIP** 现场交付所需的技术角色拆分路径与认证
- **三层结构**：
  1. **基础**：*Introduction to Foundry & AIP for Enterprise Organizations*、*Foundry Aware*
  2. **角色主干路径**：
     - **Data Engineer**（Ontology 以南：数据接入、管道构建与对象建模）
     - **Application Developer**（Ontology 以北：Workshop / Slate / Quiver 业务应用与操作流）
     - **AI Engineer**（全平台 AIP：AIP Logic、AIP Agent Studio、AIP Evals、*Speedrun: Your First AIP Workflow*）
     - 其他并行角色：Data Scientist / Frontend Developer / Data Analyst
  3. **认证阶梯**：`Foundry Aware`（基础）→ `Associate`（角色级限时开卷）→ `Specialist`（真实 Foundry / AIP 环境实操）
- **产品延伸**：Foundry 官方文档另含 **AI FDE（AI Forward Deployed Engineer）**——将 FDE 的数据集成、Ontology 编辑、Functions 与治理操作封装为平台内置交互式 AI 代理
- **访问**：课程免费开放；实操需 Foundry / AIP 开发者层（Developer Tier）或企业/合作伙伴环境；认证考试需通过企业或合作伙伴渠道获取访问码
- **完整目录**：见 [源站清单第四节](../catalog.md)

## 三、OpenAI Academy 中的 FDE 核心对口课程

OpenAI 目前没有独立的「OpenAI FDE」官方课程，但 [OpenAI Academy](https://academy.openai.com/) 的课程里有多门直接对应 FDE 的能力支线：

| FDE 能力支线 | 对口课程 | 官方入口 |
|---|---|---|
| 01 定题与范围界定（Echo） | Scoping AI Solutions（界定 AI 解决方案的范围） / AI Leadership（AI 领导力） | [OpenAI Academy](https://academy.openai.com/) |
| 02 现场构建与 Agent 工作流（Delta） | [Agents and Workflows（智能体与工作流）](https://academy.openai.com/home/courses/agents-and-workflows-y0qoc) / Design and Build Agentic Systems / Get Started with Codex | [OpenAI Academy](https://academy.openai.com/) |
| 04 评估、生产化与回流（Delta + Echo） | Evaluating AI Applications（评估 AI 应用） / Build with RAG（利用 RAG 进行开发） / Optimize AI Application Performance | [OpenAI Academy](https://academy.openai.com/) |

---

上一篇：[实战工作台：集成商版 FDE 与五场景工作卡](playbook.md) · 返回 [FDE 专题总览](README.md) · [首页](../README.md)
