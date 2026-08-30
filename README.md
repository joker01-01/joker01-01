# ShangWu

**AI Agent & Automation Engineer**

I build reliable AI workflows, business automation, and local-first products with Python and TypeScript.

Most of my projects start with the same kind of question: **where should AI be autonomous, what should stay deterministic, and how can a human verify the result?**

## Building now

### [Night-Mode](https://github.com/joker01-01/night-mode)

> **Can a coding agent keep working safely after I leave?**

A file-backed Codex workflow controller for supervised daytime development and bounded autonomous Night Shift execution. It keeps requirements human-owned, runs verification outside the worker, uses a separate read-only reviewer, and leaves final acceptance to a human.

`TypeScript` · `Node.js` · `Codex CLI` · `workflow orchestration` · `project memory`

### [AI Sales Report Automator](https://github.com/joker01-01/japanese-sales-data-automation-demo)

> **Can messy business files become a reviewable report in one upload?**

A Japanese-language Streamlit demo for small-business sales operations. It normalizes mixed Excel / CSV files, preserves source traceability, flags missing values, duplicates, mismatches and outliers, then produces a formatted multi-sheet Excel report. Core processing stays local; AI commentary is optional and falls back safely.

`Python` · `Streamlit` · `pandas` · `openpyxl` · `pytest`

## Selected builds

### [Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

> **How do you stop coding agents from drifting?**

A reusable **Planner → Builder → Judge** Skill for Cursor and Claude Code: turn vague requests into testable specs, require approval before implementation, keep execution inside approved bounds, and review from repository evidence.

`agent workflow` · `spec-first` · `approval gates` · `evidence-based review`

### [Night Notes / 夜记](https://github.com/joker01-01/night-notes)

> **What should still work when the AI doesn't?**

A local-first reflection app with a Flutter Android client and a FastAPI web prototype. Notes stay in SQLite, AI remains optional, secrets stay local, and missing keys or network failures do not break the core product ritual.

`Flutter` · `FastAPI` · `SQLite` · `Docker` · `GitHub Actions`

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

> **What should a system do when the data doesn't line up?**

An AI model evaluation platform that accepts only exact-version benchmark matches. Automated sync records missing or ambiguous data, opens a review PR, and publishes only after human review.

[Live site](https://joker01-01.github.io/ai-model-leaderboard/)

`React` · `TypeScript` · `data pipeline` · `GitHub Actions` · `human-in-the-loop`

## More experiments

- [**RAG Mini**](https://github.com/joker01-01/rag-mini) — a deliberately small RAG pipeline where ingestion, heading-based chunking, retrieval, grounding, citations, and limitations remain visible.
- [**Comment Battle Arena**](https://github.com/joker01-01/comment-battle-arena) — a TypeScript / Canvas auto-battle simulator with deterministic physics, seeded matches, configurable characters, and creator tooling.

## How I like to build

- **Autonomy needs boundaries.** Define what may happen, when to stop, and when to hand control back.
- **Verification beats confidence.** Tests, artifacts, logs, and reproducible checks matter more than “looks right”.
- **AI should fail soft.** The core product should remain useful when a model, API key, or network is unavailable.
- **The LLM is a component, not the product.** Most of the engineering lives in the workflow around it.

`Python` · `TypeScript` · `FastAPI` · `Flutter` · `React` · `Streamlit` · `SQLite` · `GitHub Actions` · `LLM APIs` · `RAG`

<details>
<summary><strong>中文简介</strong></summary>

<br>

我是 ShangWu，方向是 **AI Agent、自动化工程与本地优先 AI 产品**。

我喜欢把一个现实问题变成可以运行、可以验证、也可以交接的软件。我反复关注的是：**AI 应该拥有多少自主权，哪些部分必须保持确定性，以及人怎样检查它的结果。**

### 最近在做

- [**Night-Mode**](https://github.com/joker01-01/night-mode) — 面向 Codex 的长期开发工作流控制器。白天支持人在回路的单任务开发，夜间只在明确授权和资源边界内持续工作；需求、外部验证、独立审查与最终人工验收彼此分离。
- [**AI Sales Report Automator**](https://github.com/joker01-01/japanese-sales-data-automation-demo) — 面向日本中小企业场景的销售数据自动化 Demo。一次上传多份 Excel / CSV，完成格式统一、异常检测、分组汇总和日文 Excel 日报输出；核心处理不依赖 AI，模型不可用时仍能完成工作。

### 代表项目

- [**Plan-Build-Judge**](https://github.com/joker01-01/cursor-plan-build-judge) — 用 Planner → Builder → Judge、审批门和仓库证据约束 coding agent，支持 Cursor 与 Claude Code。
- [**Night Notes / 夜记**](https://github.com/joker01-01/night-notes) — Flutter + FastAPI 的本地优先反思应用；AI 可选，失败时有本地兜底，核心记录流程不依赖模型。
- [**AI Model Leaderboard**](https://github.com/joker01-01/ai-model-leaderboard) — 对不上准确模型版本就留空；自动同步后生成审核 PR，由人工确认后再发布。
- [**RAG Mini**](https://github.com/joker01-01/rag-mini) — 保留一条尽量小、透明、可替换的 RAG 链路，让检索、引用和局限都留在明面上。

我希望自己的项目不只展示“AI 能做什么”，也能说明：**它什么时候不该做、失败时怎么办、结果由谁负责。**

</details>
