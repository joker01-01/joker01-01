# ShangWu

**AI Agent & Automation Engineer**

Building reliable AI systems for real-world workflows.

I turn real-world workflows into software: local-first AI products, agent loops with explicit approval gates, evaluation pipelines that refuse to guess, and retrieval systems that show their sources.

`中文 / English`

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
