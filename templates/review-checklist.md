# Review checklist / AI 工作验收清单

[Workbench](../README.md) · [Task brief](task-brief.md)

Use this after a result exists. For each check, record **pass**, **fail**, **not checked**, or **not applicable with a reason**. A convincing explanation is not evidence that an action occurred.

## 1. Did it solve the intended problem?

| Check | Evidence to record |
|---|---|
| The requested output exists at the agreed destination. | Exact file path, commit, or action receipt. |
| The output answers the actual question. | Match each requirement to a section or behavior. |
| Important constraints were preserved. | Compare the result against the original task brief. |
| Missing inputs remain explicit. | List unknowns rather than substituting invented values. |

## 2. Can another person verify it?

| Check | Evidence to record |
|---|---|
| Important factual claims have supporting sources. | Source, date and the part that supports the actual wording. |
| Calculations use consistent units, dates and denominators. | Formula and a small independently checked example. |
| Instructions work in the stated environment. | Commands, environment and observed exit status. |
| Planned work is distinguished from completed work. | Separate implementation, testing and deployment evidence. |
| Changed behavior has an appropriate test. | Reproduction before the change and observed result after it. |

Do not mark a command as passed because it appears in documentation. Do not mark a deployment as complete because a file was generated locally.

## 3. Is the result usable?

Can a new reader identify the purpose, input, first action and expected output? Are errors understandable? Do links resolve to the intended files? Are tables readable on a small screen? Does an example use safe, reproducible input rather than private data?

## 4. Were boundaries respected?

| Check | Evidence to record |
|---|---|
| No unrelated files, history or settings were changed. | Review the actual diff or action log. |
| No confidential content was published. | Inspect outputs, logs and attachments before sharing. |
| External actions were explicitly authorized. | Approval scope and the actual action receipt. |
| Upstream attribution and licenses are preserved. | Relevant license and source records. |
| Limitations remain visible. | Document what the result cannot establish. |

## Acceptance record

**Accepted output:**

**Checks completed and evidence:**

**Checks not completed:**

**Blocking problems:**

**Non-blocking limitations:**

**Decision:** accept / revise / stop

验收的目标不是证明 AI 很厉害，而是确认这个结果可用、可复核，而且没有越界。把“未检查”保留下来，比用模糊的“应该没问题”更有价值。
