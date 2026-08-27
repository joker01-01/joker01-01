<p>
  <a href="#english"><kbd>&nbsp;English&nbsp;</kbd></a>
  &nbsp;
  <a href="#zhong-wen"><kbd>&nbsp;中文&nbsp;</kbd></a>
</p>

<a id="english"></a>

# ShangWu

**AI Agent & Automation Engineer**

Building reliable AI systems for real-world workflows.

I turn real-world workflows into software: local-first AI products, agent loops with explicit approval gates, evaluation pipelines that refuse to guess, and retrieval systems that show their sources.

## Focus

- **AI Agents** — spec-first planning, bounded execution, evidence-based review
- **LLM applications** — provider abstraction, on-demand calls, fail-soft local fallbacks
- **Workflow automation** — scheduled data sync, version matching, human-in-the-loop publish
- **RAG** — file ingestion, heading-based chunking, retrieval, cited answers
- **Practical AI product engineering** — local-first storage, tests, CI, documented product constraints

## Featured work

### [Night Notes](https://github.com/joker01-01/night-notes)

Local-first AI reflection app. Flutter Android + FastAPI, on-device SQLite, optional LLM.

This is the flagship: it shows I can take an LLM call and turn it into a product with storage, privacy boundaries, tests, and a written product constitution.

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

[Live site](https://joker01-01.github.io/ai-model-leaderboard/) · React + TypeScript

An AI model evaluation platform with automated data sync and human-in-the-loop verification. Official sources are matched by exact model version, a validation report is opened as a PR, and only a human merge publishes to GitHub Pages.

### [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

A reusable agent workflow: **Planner → Builder → Judge**.

Vague tasks become testable specs. Implementation stays inside those bounds. Review uses repository evidence, not the agent's own summary. Fail does not auto-rework.

## More projects

| Project | What it demonstrates |
| --- | --- |
| [RAG Mini](https://github.com/joker01-01/rag-mini) | Minimal RAG pipeline: files → Markdown → bge-m3 → Chroma → DeepSeek answers with citations |
| [Comment Battle Arena](https://github.com/joker01-01/comment-battle-arena) | Deterministic Canvas physics, seeded battles, skills, and creator tooling in TypeScript |
| [Awesome Cursor Skills](https://github.com/joker01-01/awesome-cursor-skills) | Forked curated list of Cursor agent skills — ecosystem study, not an original product |

## How the work fits together

```text
AI Agent Engineering     Plan-Build-Judge · Cursor Skills
AI Application           Night Notes · RAG Mini
AI Evaluation / Automate AI Model Leaderboard
Software Engineering     Comment Battle Arena
```

The through-line is reliability: specify the job, bound the model, verify with evidence, keep humans in the loop where the data can lie.

## Currently focused on

- Agent workflows that stop for approval instead of silently expanding scope
- Evaluation pipelines that drop unmatched versions rather than interpolating them
- Local-first AI products where the model is optional and the user's notes stay on device

---

<a id="zhong-wen"></a>

# 中文

<p>
  <a href="#english"><kbd>&nbsp;English&nbsp;</kbd></a>
  &nbsp;
  <a href="#zhong-wen"><kbd>&nbsp;中文&nbsp;</kbd></a>
</p>

# ShangWu

**AI Agent & Automation Engineer**

把真实业务流程做成可靠的 AI / 自动化软件系统。

我做的不是「再包一层 ChatGPT」，而是把工作流变成可验收的软件：本地优先的 AI 产品、带审批门的 Agent 流程、拒绝猜版本的评测管道，以及带引用的检索系统。

## 关注方向

- **AI Agents** — 先规格化，再受控执行，最后基于证据验收
- **LLM 应用** — Provider 抽象、按需调用、失败时本地兜底
- **工作流自动化** — 定时同步、版本对齐、人工审核后再发布
- **RAG** — 文件摄入、按标题切分、检索、带引用的回答
- **AI 产品工程** — 本地优先存储、测试、CI、写清楚的产品约束

## 核心作品

### [Night Notes / 夜记](https://github.com/joker01-01/night-notes)

本地优先的 AI 反思应用。Flutter Android + FastAPI，设备内 SQLite，LLM 可选。

这是旗舰项目：证明我能把一次 API 调用做成完整产品——存储、隐私边界、测试和产品宪法。

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

[在线查看](https://joker01-01.github.io/ai-model-leaderboard/) · React + TypeScript

带自动数据同步和人工审核发布的模型评测平台。只接受精确版本匹配；对不上的版本不进主榜；同步结果先开 Review PR，人工合并后才发布到 GitHub Pages。

### [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

可复用的 Agent 工作流：**Planner → Builder → Judge**。

模糊任务先变成可验收规格；实现不越界；审查看仓库证据，而不是模型自己说「做完了」。Fail 之后不自动返工。

## 其他项目

| 项目 | 用来证明 |
| --- | --- |
| [RAG Mini](https://github.com/joker01-01/rag-mini) | 最小完整 RAG：文件 → Markdown → bge-m3 → Chroma → 带引用的 DeepSeek 回答 |
| [Comment Battle Arena](https://github.com/joker01-01/comment-battle-arena) | TypeScript Canvas 确定性物理、种子对战、技能和创作工具 |
| [Awesome Cursor Skills](https://github.com/joker01-01/awesome-cursor-skills) | Cursor Agent Skill 精选列表的 fork，用来跟踪生态，不是原创系统 |

## 项目怎么连成一条线

```text
AI Agent 工程            Plan-Build-Judge · Cursor Skills
AI 应用工程              Night Notes · RAG Mini
AI 评测 / 自动化         AI Model Leaderboard
通用软件工程             Comment Battle Arena
```

主线是可靠性：先把任务说清楚，把模型关在边界里，用证据验收，数据可能说谎的地方留人工门。

## 当前在做

- 会停下来等人审批、而不是偷偷扩范围的 Agent 工作流
- 版本对不上就丢掉、而不是用相近模型凑数的评测管道
- 模型可选、笔记留在设备上的本地优先 AI 产品
