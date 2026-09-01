# ShangWu

![Focus: AI Agents](https://img.shields.io/badge/Focus-AI%20Agents-D97706?style=flat-square)
![Engineering: Automation](https://img.shields.io/badge/Engineering-Automation-0A7E8C?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Principle: Bounded Autonomy](https://img.shields.io/badge/Principle-Bounded%20Autonomy-6A1B9A?style=flat-square)
![Review: Evidence Based](https://img.shields.io/badge/Review-Evidence%20Based-2EA44F?style=flat-square)

**AI Agent & Automation Engineer**

I like turning questions into software.

Lately, most of those questions are about AI agents: **how much autonomy should they have, how should they verify their work, and what should happen when nobody is watching?**

## Exploring now

### [Night Mode Skill](https://github.com/joker01-01/night-mode)

> **Can an AI keep working safely after I leave?**

I want to hand a coding agent a project at night and come back to real, reviewable progress in the morning. Night Mode explores bounded autonomous work: inspect project state, continue only where it is safe, run checks, stop on uncertainty, and leave an evidence-based handoff.

`bounded autonomy` · `verification` · `project continuity` · `handoff`

### Power of Belief / 相信的力量

> **How small can an interaction be and still become a habit?**

A Web + Android + iOS product built around one tiny daily ritual: one sentence, read silently or aloud, then check in and come back tomorrow.

`Web` · `Android` · `iOS` · `habit loop` · `product design`

## Selected builds

### [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

> **How do you stop coding agents from drifting?**

A reusable **Planner → Builder → Judge** workflow. Turn vague requests into testable specs, keep implementation inside approved bounds, and judge the result from repository evidence instead of the agent saying “done”.

`spec-first` · `approval gates` · `bounded execution` · `evidence-based review`

### [Night Notes](https://github.com/joker01-01/night-notes)

> **What should still work when the AI doesn't?**

A local-first reflection app built with Flutter and FastAPI. Notes stay in local storage, AI is optional, and the core product still works when the model or network is unavailable.

`Flutter` · `FastAPI` · `SQLite` · `local-first` · `tests` · `Docker`

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

> **What should a system do when the data doesn't line up?**

Match benchmark data to exact model versions, leave ambiguous results unresolved, generate a validation report, open a review PR, and publish only after a human checks it.

I would rather leave a score blank than make one look more certain than it is.

[Live site](https://joker01-01.github.io/ai-model-leaderboard/)

`React` · `TypeScript` · `data pipeline` · `GitHub Actions` · `human-in-the-loop`

### [AI Sales Report Automator](https://github.com/joker01-01/japanese-sales-data-automation-demo)

> **Can messy business files become a reviewable report in one upload?**

A Japanese-language Streamlit demo that normalizes mixed Excel / CSV files, flags missing values, duplicates, mismatches and outliers, then produces a formatted multi-sheet sales report. Core processing stays local, and AI commentary is optional.

`Python` · `Streamlit` · `Excel automation` · `anomaly detection` · `tests`

## More

- [**RAG Mini**](https://github.com/joker01-01/rag-mini) — a deliberately small RAG pipeline where ingestion, retrieval, grounding, citations, and limitations stay visible.
- [**Comment Battle Arena**](https://github.com/joker01-01/comment-battle-arena) — a TypeScript / Canvas battle simulator with deterministic physics, seeded matches, skills, animation, and creator tooling.

## How I like to build

- **Autonomy needs boundaries.** Know what may happen, when to stop, and when to hand control back.
- **Verification beats confidence.** “Looks right” is not evidence.
- **The LLM is a component, not the product.** Most of the engineering lives in the workflow around it.

`Python` · `TypeScript` · `FastAPI` · `Flutter` · `React` · `Streamlit` · `SQLite` · `GitHub Actions` · `LLM APIs` · `RAG`

<details>
<summary><strong>中文简介</strong></summary>

<br>

我是 ShangWu，方向是 **AI Agent 与自动化工程**。

我喜欢把一个问题变成可以运行的软件。最近最关心的是：**AI 应该拥有多少自主权、怎样验证自己的工作，以及没有人在旁边盯着它时应该怎么办。**

### 现在在做

- **Night Mode Skill** — 能不能把项目晚上交给 AI，第二天早上回来看到真实、可检查的进展？目标是在明确边界内自主审查、继续工作、运行检查，遇到不确定就停止，并留下交接证据。
- **相信的力量** — Web + Android + iOS 三端产品。问题很简单：一个交互可以小到什么程度，仍然能够形成长期习惯？每天一句，默念或朗读，完成打卡，第二天再回来。

### 已经做过

- **销售数据自动化 Demo** — 面向日本中小企业场景，统一多份 Excel / CSV 的格式，检查缺失、重复、金额不一致和极端值，再生成可以复核的日文 Excel 日报。
- **Plan-Build-Judge** — coding agent 怎么避免越做越偏？用 Planner → Builder → Judge、审批门和真实证据约束执行。
- **Night Notes / 夜记** — AI 不可用时产品还能不能成立？因此采用本地优先、模型可选和失败兜底。
- **AI Model Leaderboard** — 数据对不上怎么办？版本不确定就留空，不拿“差不多”的数据补齐；自动同步后先生成审核 PR，再由人工发布。
- **RAG Mini** — 保留一条尽量小、透明、容易理解的 RAG 链路。

我反复关注的其实是三件事：**边界、验证、产品本身。**

</details>

<details>
<summary><strong>日本語プロフィール</strong></summary>

<br>

ShangWuです。**AIエージェントと自動化エンジニアリング**に取り組んでいます。

問いを、実際に動くソフトウェアへ変えることが好きです。最近特に考えているのは、**AIにどこまで自律性を持たせるべきか、AIの仕事をどう検証するか、そして人が見ていない間に何が起きるべきか**ということです。

### 現在取り組んでいること

- **Night Mode Skill** — 夜にAIへプロジェクトを任せ、翌朝に実際の進捗を確認できるだろうか。明確な境界の中でプロジェクトの状態を読み、作業を続け、検証を実行し、不確実な状況では停止して、根拠のある引き継ぎを残す仕組みを作っています。
- **Power of Belief / 相信的力量** — Web・Android・iOS向けのプロダクトです。ひとつの操作はどこまで小さくても習慣になり得るのか。毎日ひとつの言葉を黙読または音読し、記録して、また翌日に戻ってくるという小さな習慣を設計しています。

### これまでに作ったもの

- **AI Sales Report Automator** — 日本の中小企業を想定し、複数のExcel / CSVを統一形式へ変換して、欠損・重複・金額の不一致・外れ値を確認し、レビュー可能な日本語のExcel日報を生成するデモです。
- **Plan-Build-Judge** — コーディングエージェントの逸脱を防ぐため、Planner → Builder → Judge、承認ゲート、リポジトリの証拠に基づくレビューで実行範囲を管理します。
- **Night Notes / 夜記** — AIが利用できないときでも成り立つ、ローカルファーストの振り返りアプリです。モデルは任意で、失敗時にはローカルの代替処理へ戻ります。
- **AI Model Leaderboard** — 正確なモデルバージョンを確認できないデータは空欄のまま残します。自動同期後にレビュー用PRを作成し、人が確認してから公開します。
- **RAG Mini** — 取得、グラウンディング、引用、制約を見える状態に保つ、意図的に小さく透明なRAGパイプラインです。

私が一貫して向き合っているのは、**境界、検証、そしてプロダクトそのもの**です。

</details>
