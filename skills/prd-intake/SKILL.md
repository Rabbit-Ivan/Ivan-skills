---
name: prd-intake
description: 将多份、多格式需求资料整理成可交给 PRD 设计流程的结构化 intake brief。用于用户提供需求文档、口述记录、图片、思维导图、录音转写、PDF、PPT 或表格，需要抽取事实、合并重复、标记冲突和缺口时。此 skill 不直接生成最终 PRD；资料整理完成后交给 hai-prd 判断、设计、修复或拆分 PRD。
---

# PRD Intake

把分散的需求资料收敛成可追溯、可确认的输入，不在证据不足时直接写最终 PRD。

## Workflow

1. Inventory every supplied source and record its format, date, scope, and apparent authority.
2. Read each source with the appropriate file or transcription skill. If extraction fails, ask for a text export instead of guessing.
3. Extract target outcome, users, pain points, workflows, requirements, non-functional constraints, milestones, risks, decisions, and acceptance signals.
4. Merge equivalent claims. Preserve materially different versions as explicit conflicts.
5. Use an explicit user decision as the highest authority. Treat file modification time only as a clue; ask when authority cannot be established safely.
6. Identify missing information that would change scope, behavior, acceptance, or delivery. Keep optional unknowns as `TBD` only when the user allows it.
7. Produce the intake brief below, then hand it to `hai-prd` for the actual PRD decision or drafting workflow.

## Output

```markdown
# PRD Intake: <topic>

## Source Inventory
## Target Outcome
## Users and Pain Points
## Confirmed Requirements
## Workflows and Business Rules
## Non-functional Constraints
## Acceptance Signals
## Conflicts Requiring Decision
## Missing Information
## Assumptions and TBDs
## Handoff to hai-prd
```

Do not silently resolve conflicts, invent missing facts, or produce a polished PRD that hides uncertainty.
