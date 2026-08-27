# ShangWu

**AI Agent & Automation Engineer**

### How do we make AI useful when nobody is watching it?

That is the question I keep coming back to.

A model can generate code, answer questions, or call tools. The harder part is making the whole system reliable: knowing what it is allowed to do, when it should stop, how it verifies its work, what happens when something fails, and what evidence it leaves for a human.

Most of what I build is an attempt to answer some part of that problem.

## What I'm building now

### Night Mode Skill — AI that keeps working after I leave

What if I could give a coding agent a project at night, close the laptop, and review real progress the next morning?

Night Mode is my current experiment in **bounded autonomous work**. The agent should be able to inspect project state, review unfinished work, continue where it is safe to continue, run checks, and leave a clear morning handoff — without silently expanding the task or pretending something passed when it did not.

`autonomous review` · `bounded execution` · `verification` · `project continuity` · `handoff`

### Power of Belief — a deliberately small product

I am also building something very different: a Web + Android + iOS product around a tiny daily ritual.

One sentence a day. Read it silently or aloud. Check in. Come back tomorrow.

The interesting question here is almost the opposite of Night Mode: **how small can an interaction be and still become a useful product habit?**

`cross-platform` · `habit loop` · `product design` · `Web / Android / iOS`

## Things I've built along the way

### [Cursor Plan-Build-Judge](https://github.com/joker01-01/cursor-plan-build-judge)

While working with coding agents, I kept seeing the same failure modes: they start implementing too early, drift from the request, and then judge their own work from a summary.

So I built a reusable workflow around three explicit stages:

**Planner → Builder → Judge**

The task becomes a testable spec first. Implementation stays inside approved bounds. Review looks at repository evidence — diffs, files, logs, tests — rather than the agent saying “done”.

`spec-first` · `approval gates` · `bounded execution` · `evidence-based review`

### [Night Notes](https://github.com/joker01-01/night-notes)

Night Notes explores another reliability question: **what should still work when the AI does not?**

It is a local-first reflection app built with Flutter and FastAPI. Notes stay in local SQLite storage, the model is optional, and the core product continues to work when the network or LLM is unavailable.

The goal was not to build another chatbot wrapper. The product has its own interaction model, storage, privacy boundaries, fallbacks, tests, and documented product constraints.

`Flutter` · `FastAPI` · `SQLite` · `local-first` · `LLM providers` · `tests` · `Docker`

### [AI Model Leaderboard](https://github.com/joker01-01/ai-model-leaderboard)

Model evaluation has a different failure mode: when data does not line up, it is tempting to fill the gap with something “close enough”.

This project takes the opposite approach. It matches benchmark data to exact model versions, writes missing or ambiguous matches into a validation report, opens a review PR, and publishes only after a human checks the result.

I would rather leave a score blank than make one look more certain than it is.

[Live site](https://joker01-01.github.io/ai-model-leaderboard/)

`React` · `TypeScript` · `data pipeline` · `GitHub Actions` · `human-in-the-loop`

### [RAG Mini](https://github.com/joker01-01/rag-mini)

A deliberately small RAG system: heterogeneous files → Markdown → heading-based chunks → bge-m3 → Chroma → DeepSeek answers with citations.

I kept it minimal so the retrieval path, grounding behavior, and limitations stay visible instead of disappearing behind a framework.

`Python` · `bge-m3` · `Chroma` · `DeepSeek` · `citations`

## Outside the AI thread

### [Comment Battle Arena](https://github.com/joker01-01/comment-battle-arena)

A TypeScript / Canvas battle simulator with deterministic physics, seeded matches, configurable characters, skills, animation, and creator tooling.

I keep projects like this around because software engineering should still be software engineering even when there is no LLM in the loop.

## The thread connecting these projects

Across all of them, I care about a few recurring ideas:

- **Autonomy needs boundaries.** A useful agent should know what it may do, when to stop, and how to hand control back.
- **Verification matters more than confidence.** “Looks right” is not the same as evidence.
- **Failure should be designed for.** A product should know what happens when the model, network, or data is unavailable.
- **Humans should stay in the loop where uncertainty matters.** Especially around evaluation, publishing, and irreversible changes.
- **The LLM is a component, not the product.** The workflow around it is usually where most of the engineering lives.

## Tools I use

`Python` · `TypeScript` · `FastAPI` · `Flutter` · `React` · `SQLite` · `GitHub Actions` · `LLM APIs` · `RAG`

<details>
<summary><strong>中文简介</strong></summary>

<br>

我是 ShangWu，方向是 **AI Agent 与自动化工程**。

我最近一直在研究一个问题：

**当没有人在旁边盯着 AI 时，怎样让它依然可靠地工作？**

模型会写代码、调用工具已经不稀奇。更难的是让整个系统知道边界、知道什么时候停止、知道怎么验证结果、失败以后怎么办，以及最后给人留下什么可检查的证据。

我现在主要在做两件事：

- **Night Mode Skill**：让 AI 在夜间无人值守时，在明确边界内审查项目、继续工作、运行检查，并在第二天留下可验证的交接结果。
- **相信的力量**：Web + Android + iOS 三端产品。每天一句，可以默念或朗读，然后完成当天打卡。我想验证一个非常小的交互能不能形成长期习惯。

已经公开的项目里：

- **Plan-Build-Judge** 研究如何用 Planner → Builder → Judge、审批门和真实证据约束 coding agent。
- **Night Notes / 夜记** 研究“AI 不可用时，产品还能不能成立”，因此采用本地优先和可选 LLM。
- **AI Model Leaderboard** 研究数据可靠性：版本对不上宁可留空，也不拿相近数据补齐；自动同步后先生成审核 PR，再由人工发布。
- **RAG Mini** 保留一条尽量透明、可理解的最小 RAG 链路。

这些项目背后的主线不是“用了多少 AI”，而是：**边界、验证、失败处理、人工接管和真实产品化。**

</details>
