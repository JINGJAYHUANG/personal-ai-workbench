# Personal AI Workbench

### One clear task. The right tool. An inspectable result.
### 把任务说清楚，选合适的工具，用结果验收。

A lightweight **navigation and task-design kit** for working with coding agents and research tools. Start here when you need a repeatable way to define work, preserve project context and review the result.

This repository contains documentation and reusable Markdown templates. It is **not** a universal CLI launcher, an agent runtime, or an automatic integration of the linked tools. The earlier P020 concept of unifying multiple AI tools remains a direction, not a delivered compatibility claim.

[Full public portfolio](https://github.com/JINGJAYHUANG/JINGJAYHUANG) · [Task brief](templates/task-brief.md) · [Review checklist](templates/review-checklist.md) · [Worked example](examples/document-workflow.md)

## Start without installing anything

Copy the [task brief](templates/task-brief.md) into your own working folder. Describe the outcome, permitted inputs, constraints and acceptance checks. Use the [review checklist](templates/review-checklist.md) before accepting the result. No account connection, token or subscription is required to read or copy these Markdown files; any AI service you choose has its own requirements.

不要从“让 AI 自己想办法”开始。先写清楚交付物、可以动什么、不能动什么，以及怎样判定任务真的完成。

## Choose the capability you need

| Need | Tool | Boundary |
|---|---|---|
| Carry project state across sessions | [Agent Workspace Continuity](https://github.com/JINGJAYHUANG/agent-workspace-continuity-template/blob/main/START_HERE.md) | Local state and handoffs; not cloud sync or a security sandbox. |
| Render organized research as HTML | [Daily Report Factory](https://github.com/JINGJAYHUANG/daily-report-factory/blob/main/START_HERE.md) | Structured input to report; not web research or factual certification. |
| Preserve evidence and review decisions | [Research Evidence Ledger](https://github.com/JINGJAYHUANG/research-evidence-ledger/blob/main/START_HERE.md) | Explicit schemas and rules; not automatic truth discovery. |
| Run a recurring check | [Signal Pipeline](https://github.com/JINGJAYHUANG/signal-pipeline-github-actions-template/blob/main/START_HERE.md) | Synthetic dry-run reference; real adapters need implementation. |
| Evaluate an open-source dependency | [Open Source Project Audit Kit](https://github.com/JINGJAYHUANG/open-source-project-audit-kit/blob/main/START_HERE.md) | Evidence-aware decision support; not a security or legal guarantee. |

## Other AI-related work

The collection also includes [Codex work skills](https://github.com/JINGJAYHUANG/codex-executive-skill-pack), [local-first agent operations](https://github.com/JINGJAYHUANG/local-first-agent-ops), [workflow safety experiments](https://github.com/JINGJAYHUANG/github-agentic-workflow-safety-lab) and an [agent capability audit harness](https://github.com/JINGJAYHUANG/agent-capability-audit-harness). Read each repository's current scope and maturity before adopting it; inclusion here is not a compatibility or readiness certification.

## A minimal workflow

```text
Define the task
    → inspect permitted inputs
    → choose one bounded tool
    → produce an example result
    → verify against acceptance checks
    → record what changed and what remains unknown
```

The linked tools have independent contracts. Moving data between them requires an explicit mapping; copying a link into a workflow does not create an integration.

## Included files

| File | Use |
|---|---|
| [templates/task-brief.md](templates/task-brief.md) | Define objective, evidence, permission boundary and acceptance. |
| [templates/review-checklist.md](templates/review-checklist.md) | Review correctness, usability, privacy and completion claims. |
| [examples/document-workflow.md](examples/document-workflow.md) | A fictional document-comparison task with concrete acceptance criteria. |

## Public boundary

Templates are generic. Do not commit completed briefs containing personal records, customer documents, credentials, real internal endpoints or confidential decisions. Keep real working notes outside public forks. AI-generated text, code and claimed actions still need independent checks.

## Contribute

Improve a template with a small synthetic example, explain the problem it prevents, and keep the kit lightweight. Implementation bugs in linked tools belong in those repositories. More repositories are not a substitute for a clearer example.
