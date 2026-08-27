# ShangWu

**AI Agent & Automation Engineer**

I build reliable AI systems for real-world workflows — from agent execution and evaluation to local-first products, automation pipelines, and RAG.

`Python` · `TypeScript` · `FastAPI` · `Flutter` · `React` · `LLM` · `RAG` · `GitHub Actions`

## What I work on

- **Agent engineering** — planning, bounded autonomy, verification, handoff, project continuity
- **Workflow automation** — scheduled jobs, data validation, review pipelines, human-in-the-loop publishing
- **LLM applications** — provider abstraction, local-first design, optional AI, fail-soft fallbacks
- **RAG systems** — heterogeneous file ingestion, retrieval, grounded answers, citations

## Building now

### Night Mode Skill — in development

A skill/workflow for AI coding agents to keep working while I am away: inspect project state, review unfinished work, continue only within predefined boundaries, verify the result, and leave an evidence-based handoff for the next morning.

**Focus:** autonomous review loops · bounded execution · tests/checks · project continuity · morning handoff

### Power of Belief / 相信的力量 — next product

A Web + Android + iOS product built around a lightweight daily affirmation habit: receive one sentence each day, read it silently or aloud, and check in.

**Focus:** cross-platform product engineering · habit loop · simple daily interaction · product design

## Selected work

### [Night Notes](https://github.com/joker01-01/night-notes)

Local-first AI reflection app built with Flutter and FastAPI. Notes stay in local SQLite storage; AI is optional and the product continues to work when the model or network is unavailable.

**Engineering:** local-first architecture · secure local key storage · pluggable backend LLM providers · tests · Docker

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

AI model evaluation platform with an automated data pipeline and human review before publication.

**Engineering:** exact model-version matching · validation reports · scheduled GitHub Actions · review PRs · GitHub Pages

[Live site](https://joker01-01.github.io/ai-model-leaderboard/)

### [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

Reusable workflow for coding agents: **Planner → Builder → Judge**. Vague tasks become testable specs, implementation stays within approved bounds, and review is based on repository evidence rather than self-reported completion.

**Agent design:** spec-first · approval gates · bounded execution · evidence-based review

## More projects

| Project | Focus |
| --- | --- |
| [RAG Mini](https://github.com/joker01-01/rag-mini) | Files → Markdown → bge-m3 → Chroma → grounded DeepSeek answers with citations |
| [Comment Battle Arena](https://github.com/joker01-01/comment-battle-arena) | TypeScript Canvas battle engine, deterministic physics, seeded matches, skills, creator tooling |

## Engineering principles

- Make model behavior **checkable**, not just plausible.
- Use autonomy inside explicit boundaries, with clear stop conditions and handoff.
- Keep humans in the loop where matching, evaluation, or publication can be wrong.
- Treat the LLM as one component of the product, not the product itself.

<details>
<summary><strong>中文简介</strong></summary>

<br>

我是 ShangWu，方向是 **AI Agent 与自动化工程**。

我关注的是把真实工作流做成可以运行、验证和维护的软件系统，包括 Agent 工作流、LLM 应用、自动化数据管道和 RAG。

**目前正在做：**

- **Night Mode Skill**：让 AI 在夜间、无人值守时，在明确边界内自行审查项目、继续工作、执行检查，并在第二天留下可验证的交接结果。
- **相信的力量**：Web + Android + iOS 三端产品。围绕“每天一句”建立轻量习惯，可以默念或读出来，然后完成当天打卡。

**已公开的主要作品：**

- **Night Notes / 夜记**：本地优先的 AI 应用，Flutter + FastAPI，模型可选，网络或模型不可用时仍能完成核心流程。
- **AI Model Leaderboard**：自动同步数据、精确版本匹配、生成审核 PR，并由人工确认后发布的模型评测平台。
- **Cursor Plan-Build-Judge**：Planner → Builder → Judge 的 Agent 工作流，用规格、边界和真实证据约束 AI 编码过程。

当前重点：**可靠 Agent、AI 工作流自动化、跨端 AI 产品、LLM 评测。**

</details>
