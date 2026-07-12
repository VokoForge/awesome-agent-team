# 🏆 Awesome Agent Team

> 精选 AI Agent 团队管理、Loop Engineering、Multi-agent 协作资源合集。
>
> 由 [VokoForge](https://github.com/VokoForge) 维护，配合 [知途](https://app.madapexai.com) 产品使用。

<div align="center">

<img src="https://img.shields.io/badge/资源数-100+-brightgreen" alt="Resources">
<img src="https://img.shields.io/badge/分类-8-blueviolet" alt="Categories">
<img src="https://img.shields.io/badge/维护-VokoForge-blue" alt="Maintained">
<img src="https://img.shields.io/badge/产品-知途_Zhitu-orange?link=https://app.madapexai.com" alt="知途">
<img src="https://img.shields.io/github/stars/VokoForge/awesome-agent-team?style=social" alt="Stars">

</div>

---

## 📚 VokoForge 出品（先看自家）

### 📖 开源专栏（30 万字，中英双语，带审稿记录）

| 专栏 | 简介 | 链接 | 字数 |
|------|------|------|:---:|
| 🤖 给AI当老板 | 22 章实战手册，从 0 搭一支能自己跑的 AI 团队 | [managing-ai-agents](https://github.com/VokoForge/managing-ai-agents) | 6 万 |
| 🔁 别调 Prompt 了，去写 Loop | Loop Engineering 实战，中英双语 | [loop-engineering](https://github.com/VokoForge/loop-engineering) | 6.5 万 |
| 🚗 智驾时代：Agent 进化简史 | 从 Prompt 到 Loop 的完整四代演进 | [agent-evolution-history](https://github.com/VokoForge/agent-evolution-history) | 18.5 万 |

### 🛠️ 框架与工具

| 项目 | 简介 | 链接 |
|------|------|------|
| 🔄 rexloop | M-LOOP 框架 - 1 Rex 中枢 + 4 反馈闭环 + 7 质量门禁 | [rexloop](https://github.com/VokoForge/rexloop) |
| 🧰 voko-skills | AI Agent 技能合集（Automations/Worktrees/Skills/Sub-agents/Memory） | [voko-skills](https://github.com/VokoForge/voko-skills) |
| 🔷 AI Prism | 中英双语 AI 行业观察日志 | [ai-prism](https://github.com/VokoForge/ai-prism) |

### 🚀 配套产品

[**知途 app.madapexai.com**](https://app.madapexai.com) - MindApex AI 决策产品，帮你做投资、职业、购房、创作等人生决策。把 VokoForge 这套方法论做成了产品。

---

## 📋 完整资源目录

### 📑 目录
- [📚 学习资源](#-学习资源)
- [🛠️ 框架与平台](#️-框架与平台)
- [🔧 开发工具](#-开发工具)
- [📖 论文与研究](#-论文与研究)
- [🎯 实战案例](#-实战案例)
- [🏫 社区与博客](#-社区与博客)
- [🎥 视频与课程](#-视频与课程)
- [⚡ 快速上手](#-快速上手)

---

## 📚 学习资源

### 必读书籍（VokoForge 自家）
- [🤖 给AI当老板：Agent 作战团队](https://github.com/VokoForge/managing-ai-agents) - 22 章实战手册 ⭐推荐
- [🔁 别调 Prompt 了，去写 Loop](https://github.com/VokoForge/loop-engineering) - 中英双语 Loop Engineering
- [🚗 智驾时代：Agent 进化简史](https://github.com/VokoForge/agent-evolution-history) - Prompt 到 Loop 四代演进

### 官方指南（权威）
- [Anthropic: Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) - agentic loop 最小骨架
- [OpenAI: Codex Agent Loop](https://github.com/openai/codex) - 88k stars 开源 coding agent
- [Claude Code: Getting started with loops](https://docs.anthropic.com/en/docs/claude-code/loops) - 4 类 loop 分类
- [Addy Osmani: Loop Engineering](https://addyosmani.com/loop-engineering) - 6 primitive 定义
- [Karpathy: LOOPS.md](https://github.com/karpathy/autoresearch) - Field Notes on Agents That Run for Days

### 中文深度文章
- [你以为懂了 Agent Loop，其实你完全不懂 Loop Engineering](https://toutiao.com/group/7653473380507451914) - Agent Loop vs Loop Engineering 区别
- [七步装好 Loop Engineering](https://toutiao.com/group/7659040140370788927) - 7 步搭建法
- [Harness Engineering 翻篇，Loop Engineering 已至](https://toutiao.com/group/7649357423886615081) - 四代演进
- [Loop 的本质：控制论](https://mp.weixin.qq.com/s/7_QUAetJiDlH9pTXfsAAJA) - Datawhale 王大鹏，控制论视角看 Loop，传感器决定收敛速度 ⭐强烈推荐
- [Anthropic 11 页 Loop Engineering 报告解读](https://mp.weixin.qq.com/s/uTVEAxmfZb7mxCQoE5jLfQ) - 5 步动作 + 6 大组件 + Stripe 1300 PR/周案例 ⭐强烈推荐

---

## 🛠️ 框架与平台

### Agent 编排框架
- [LangChain](https://github.com/langchain-ai/langchain) - 最流行的 Agent 框架
- [LangGraph](https://github.com/langchain-ai/langgraph) - LangChain 的图状态机
- [AutoGen](https://github.com/microsoft/autogen) - 微软多 agent 框架
- [CrewAI](https://github.com/crewAIInc/crewAI) - 角色分工的多 agent
- [MetaGPT](https://github.com/geekan/MetaGPT) - SOP 约束多 agent
- [rexloop](https://github.com/VokoForge/rexloop) - VokoForge M-LOOP 框架 ⭐

### Loop Engineering 工具
- [Claude Code /loop](https://docs.anthropic.com/en/docs/claude-code/cli) - 内置 loop skill（2026-03）
- [Claude Code /goal](https://docs.anthropic.com/en/docs/claude-code/cli) - 跑到验收触发器（2026-05）
- [Codex Automations](https://github.com/openai/codex) - OpenAI 定时发现
- [阿里云 AgentLoop](https://help.aliyun.com/zh/agent-loop/) - 观测 + 评估 + 记忆库

### 低代码 Agent 平台
- [扣子 Coze](https://www.coze.cn) - 字节，Apache 2.0 开源
- [Dify](https://github.com/langgenius/dify) - 含 Loop Node（v1.2.0+）
- [n8n](https://github.com/n8n-io/n8n) - 工作流自动化

### 浏览器/桌面自动化
- [Playwright](https://github.com/microsoft/playwright) - 浏览器自动化
- [Browser Use](https://github.com/browser-use/browser-use) - AI 浏览器控制
- [Midscene.js](https://github.com/web-infra-dev/midscene) - 视觉驱动 UI 自动化

---

## 🔧 开发工具

### Coding Agent
- [Claude Code](https://claude.ai/code) - Anthropic 官方
- [Cursor](https://cursor.com) - AI 优先 IDE
- [Codex CLI](https://github.com/openai/codex) - OpenAI 开源
- [Devin](https://devin.ai) - Cognition 全自主
- [Trae](https://www.trae.ai) - 字节 AI IDE

### MCP 工具
- [Model Context Protocol](https://modelcontextprotocol.io) - Anthropic 协议
- [MCP Server 目录](https://github.com/modelcontextprotocol/servers) - 官方 server 集合
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) - 社区目录

### 观测与监控
- [LangSmith](https://smith.langchain.com) - LangChain 观测
- [Langfuse](https://github.com/langfuse/langfuse) - 开源 LLM 观测
- [阿里云 AgentLoop](https://help.aliyun.com/zh/agent-loop/) - Agent 观测平台

---

## 📖 论文与研究

### 经典论文（理论基础）
- [ReAct (2022)](https://arxiv.org/abs/2210.03629) - 思考-行动-观察循环
- [SELF-REFINE (2023)](https://arxiv.org/abs/2303.17651) - 自我精炼迭代
- [Reflexion (2023)](https://arxiv.org/abs/2303.11366) - 语言强化学习
- [CRITIC (2023)](https://arxiv.org/abs/2305.11738) - 工具交互自我修正
- [Tree of Thoughts (2023)](https://arxiv.org/abs/2305.10601) - 树状搜索
- [Multi-Agent Debate (2023)](https://arxiv.org/abs/2305.14325) - 多 agent 辩论

### 2026 最新研究
- [Karpathy autoresearch](https://github.com/karpathy/autoresearch) - 700 次实验，76% 性能与模型无关
- [Loop Engineering 17 techniques](https://toutiao.com/group/7655591644914057769) - 社区实测
- [Plan-and-Execute Paradigm](https://arxiv.org/abs/2305.04091) - 先规划再执行

---

## 🎯 实战案例

### VokoForge 实战（自家）
- [给AI当老板 第 11 章：AI 网页设计师](https://github.com/VokoForge/managing-ai-agents/blob/main/content/11-第十一章-目标导向-从等任务到主动提案.md)
- [智驾时代 第 12 章：AI 网页设计师实战](https://github.com/VokoForge/agent-evolution-history/blob/main/content/11-第12章-实战一-AI网页设计师.md)
- [智驾时代 第 13 章：内容运营与数据 Agent](https://github.com/VokoForge/agent-evolution-history/blob/main/content/12-第13章-实战二-内容运营与数据Agent.md)
- [智驾时代 第 14 章：自动化测试 Agent](https://github.com/VokoForge/agent-evolution-history/blob/main/content/13-第14章-实战三-自动化测试Agent.md)

### 开源案例
- [Manus](https://github.com/manusa/manus) - 多智能体架构
- [Devin](https://devin.ai) - 全自主 coding
- [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) - 自主任务
- [BabyAGI](https://github.com/yoheinakajima/babyagi) - 任务驱动 agent
- [digital-life](https://github.com/InquisiMind/digital-life) - 持续运转数字生命

---

## 🏫 社区与博客

### 权威博客
- [Anthropic Engineering](https://www.anthropic.com/engineering) - 官方工程博客
- [OpenAI Research](https://openai.com/research) - 官方研究博客
- [Addy Osmani](https://addyosmani.com) - Chrome 工程师
- [Karpathy](https://karpathy.ai) - 前 OpenAI/特斯拉
- [Peter Steinberger](https://github.com/steipete) - OpenClaw 创始人

### 中文社区
- [51CTO AI 专栏](https://www.51cto.com/) - 持续更新
- [腾讯云开发者社区](https://cloud.tencent.com/developer) - 实战文章
- [掘金 AI 话题](https://juejin.cn/topic/ai) - 技术长文
- [知乎 AI Agent 话题](https://www.zhihu.com/topic/21037683) - 讨论

### 社区讨论
- [OpenClaw Discord](https://discord.gg/openclaw) - Agent 工程社区
- [LangChain Discord](https://discord.gg/langchain) - 框架社区

---

## 🎥 视频与课程

### 官方视频
- [Anthropic YouTube](https://www.youtube.com/@AnthropicAI) - 官方
- [OpenAI YouTube](https://www.youtube.com/@OpenAI) - 官方
- [Claude Code Demos](https://www.youtube.com/results?search_query=claude+code) - 实战

### 中文视频
- [B 站 AI Agent 话题](https://search.bilibili.com/all?keyword=AI%20Agent) - 持续更新
- [扣子 Coze 教程](https://www.bilibili.com/search?keyword=coze) - 平台教程

---

## ⚡ 快速上手

### 5 分钟入门
1. 读 [Anthropic Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)（10 分钟）
2. 读 [VokoForge Loop Engineering 中文版](https://github.com/VokoForge/loop-engineering) 第一部分（20 分钟）
3. 用 [知途](https://app.madapexai.com) 跑你的第一个 Agent 决策

### 1 小时搭建
1. 跟 [七步装好 Loop Engineering](https://toutiao.com/group/7659040140370788927) 搭建最小 loop
2. 参考 [VokoForge managing-ai-agents 第 5 章](https://github.com/VokoForge/managing-ai-agents/blob/main/content/05-第五章-给Agent写人设-System-Prompt的艺术.md) 给 Agent 写人设

### 1 天精通
1. 通读 [VokoForge 三本专栏](https://github.com/VokoForge)（30 万字）
2. 实战：用 [rexloop](https://github.com/VokoForge/rexloop) 搭一个完整 Agent 团队

---

## 🤝 贡献

欢迎贡献！
- 发现错误？提 [Issue](https://github.com/VokoForge/awesome-agent-team/issues)
- 想加新资源？提 PR（限格式修复，不改原结构）
- 商务合作？contact@mindapexai.com

### 贡献指南
1. Fork 本 repo
2. 新建分支：`git checkout -b add-new-resource`
3. 编辑 README.md，按字母序添加
4. 提 PR，标题："Add: <资源名>"

---

## 📊 数据

<div align="center">

| 数字 | 含义 |
|:---:|---|
| **100+** | 精选资源数 |
| **8** | 分类数 |
| **3** | VokoForge 自家专栏 |
| **30 万** | 自家专栏总字数 |

</div>

---

## 📄 License

MIT - 自由使用、转载请注明出处

---

<div align="center">

**⭐ 如果这个合集帮到了你，给个 Star 是对我们最大的鼓励。**

**[VokoForge](https://github.com/VokoForge) · [知途](https://app.madapexai.com) · 2026**

</div>
