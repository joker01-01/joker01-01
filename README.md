# ShangWu

![Focus: AI Agents](https://img.shields.io/badge/Focus-AI%20Agents-D97706?style=flat-square)
![Engineering: Automation](https://img.shields.io/badge/Engineering-Automation-0A7E8C?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Principle: Bounded Autonomy](https://img.shields.io/badge/Principle-Bounded%20Autonomy-6A1B9A?style=flat-square)
![Review: Evidence Based](https://img.shields.io/badge/Review-Evidence%20Based-2EA44F?style=flat-square)

**AI Agent & Automation Engineer building evidence-first AI products.**

I turn ambiguous requirements and messy data into software with explicit boundaries, deterministic fallbacks, and reviewable release gates. I care less about making an AI look certain and more about making the whole system reliable when models, networks, or source data are incomplete.

## Featured project

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

> **How can model selection stay useful without pretending uncertain data is certain?**

A deployed AI model decision product built around complete source-native Artificial Analysis data:

- five public ability, speed, and price leaderboards with deterministic ranking and filtering;
- a one-shot Advisor that selects candidates from validated data before adding optional no-search model knowledge;
- strict frontend/backend contracts and deterministic AA-only fallback when the model service is unavailable;
- automated data synchronization that prepares review PRs instead of publishing unchecked changes;
- protected GitHub Actions verification, GitHub Pages frontend, and FastAPI backend deployment.

[**Live site →**](https://joker01-01.github.io/ai-model-leaderboard/)

`React` · `TypeScript` · `FastAPI` · `LangGraph` · `DeepSeek` · `GitHub Actions` · `human-in-the-loop`

## Selected builds

### [Night Notes](https://github.com/joker01-01/night-notes)

A local-first reflection app built with Flutter, FastAPI, SQLite, and pluggable LLM providers. Notes remain usable when AI or the network is unavailable.

### [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

A spec-first **Planner → Builder → Judge** workflow that keeps coding agents inside approved boundaries and judges results from repository evidence.

### [AI Sales Report Automator](https://github.com/joker01-01/japanese-sales-data-automation-demo)

A Japanese-language Streamlit workflow that cleans mixed Excel/CSV files, detects quality problems, and generates a reviewable multi-sheet sales report.

### [RAG Mini](https://github.com/joker01-01/rag-mini)

A deliberately small RAG pipeline that keeps ingestion, chunking, retrieval, grounding, citations, and limitations visible.

### [Night Mode](https://github.com/joker01-01/night-mode)

An experiment in bounded autonomous coding: inspect project state, continue only where safe, verify changes, stop on uncertainty, and leave an evidence-based handoff.

## How I build

- **Autonomy needs boundaries.** Define what may happen, when to stop, and when to hand control back.
- **Verification beats confidence.** Tests, contracts, logs, and deployed behavior are stronger than an agent saying “done”.
- **Fallback is a product feature.** Core workflows should remain useful when an LLM or network dependency fails.
- **Uncertainty should stay visible.** Missing or ambiguous evidence is not permission to invent an answer.

`Python` · `TypeScript` · `FastAPI` · `LangGraph` · `Flutter` · `React` · `Streamlit` · `SQLite` · `GitHub Actions` · `RAG`

<details>
<summary><strong>中文简介</strong></summary>

<br>

我是 ShangWu，方向是 **AI Agent 与自动化工程**。我喜欢把模糊需求和杂乱数据变成真正可运行的软件，并通过明确边界、确定性兜底和可复核的发布流程，让系统在模型、网络或数据不完整时仍然可用。

目前的旗舰项目是 [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)：基于完整的 Artificial Analysis 源数据提供能力、速度和价格榜单；先由确定性代码完成候选筛选，再由模型补充不联网搜索的知识说明；模型服务不可用时仍返回 AA-only 结果。数据更新先生成审核 PR，经 GitHub Actions 验证后再发布到 GitHub Pages，FastAPI 后端独立部署。

其他公开项目包括：

- [Night Notes](https://github.com/joker01-01/night-notes)：Flutter + FastAPI 的本地优先 AI 反思应用。
- [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)：用规格、审批边界和证据评审约束 coding agent。
- [AI Sales Report Automator](https://github.com/joker01-01/japanese-sales-data-automation-demo)：面向日文业务场景的 Excel/CSV 清洗、异常检测和报告生成工具。
- [RAG Mini](https://github.com/joker01-01/rag-mini)：保持检索、引用与限制透明的最小 RAG 链路。

我反复关注四件事：**边界、验证、失败兜底，以及不隐藏不确定性。**

</details>

<details>
<summary><strong>日本語プロフィール</strong></summary>

<br>

ShangWuです。**AIエージェントと自動化エンジニアリング**に取り組んでいます。曖昧な要件や整理されていないデータを、境界・検証・フォールバックが明確なソフトウェアへ変えることを大切にしています。

現在の主要プロジェクトは [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard) です。Artificial Analysisのソースデータを利用した能力・速度・価格ランキングと、検証済みデータから候補を決定するワンショットAdvisorを公開しています。モデルサービスが利用できない場合もAA-onlyの結果を返し、データ更新はレビュー用PRとGitHub Actionsの検証を通してから公開します。

そのほか、Flutter + FastAPIのローカルファーストAIアプリ [Night Notes](https://github.com/joker01-01/night-notes)、仕様と証拠でcoding agentを制御する [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)、日本語業務向けの [AI Sales Report Automator](https://github.com/joker01-01/japanese-sales-data-automation-demo)、透明性を重視した [RAG Mini](https://github.com/joker01-01/rag-mini) を公開しています。

一貫して重視しているのは、**境界、検証、失敗時のフォールバック、そして不確実性を隠さないこと**です。

</details>
