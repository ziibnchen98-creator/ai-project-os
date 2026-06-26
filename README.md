# Loop Project

## 一句话说明

这是一个给“不懂代码但想用 AI agent 做项目”的人用的项目工作流。

它不是帮你直接一句话写完代码，而是让 AI 先像一个小项目团队一样，帮你把想法聊清楚、查资料、写需求、拆任务、做设计、写代码、测试、验收、记录变化，然后再进入下一轮优化。

## 它解决什么问题

很多人用 AI 写项目时会遇到这些情况：

- 你只是随口说了一个想法，AI 就开始写代码。
- 聊了几轮以后，AI 忘了最开始的目标。
- 需求越改越乱，没有一个地方记录。
- AI 自己加功能、改风格、重构一大片。
- 你不会代码，不知道它到底做对了没有。
- 出问题以后，不知道是谁改的、改了哪里、为什么改。
- 换一个新对话，项目上下文又丢了。

这个工作流想解决的就是这些问题。

## 它怎么帮你

你可以把 Loop Project 理解成一个“AI 项目管家”。

当你说“我想做一个产品”时，它不会马上写代码，而是会先帮你做这些事：

```text
先把想法问清楚
→ 帮你扩展和补全需求
→ 需要时去外部研究
→ 写成总需求文档
→ 拆成产品、设计、开发、测试等角色任务
→ 每个角色做事前先读文档
→ 做完以后自测和记录
→ 给你一份不会代码也能看懂的验收清单
→ 再进入下一轮优化
```

## 一个简单例子

你可以这样对 AI 说：

```text
Use loop-project.
我想做一个给小红书创作者用的选题和内容规划工具。
我不会代码，你先不要写代码。
先帮我把需求问清楚，做外部研究，然后整理成项目总需求文档和第一版 MVP 计划。
```

AI 应该先进入“需求挖掘 loop”，而不是直接进入开发。

## 它适合谁

适合这些人：

- 不会代码，但想用 AI 做网站、工具、App 或 MVP。
- 有想法，但不知道怎么写需求。
- 经常觉得 AI 写着写着就跑偏。
- 需要让 AI 像产品经理、设计师、工程师、测试一样分工。
- 希望每次修改都有记录，项目可以长期维护。

## 现在它是什么状态

这是一个已经封装好的 agent 工作流草案版本，当前版本是 `v0.1`。

当前仓库里先提供了一个 Codex-compatible 的 skill 实现，所以可以直接作为 Codex 技能包测试。它的思想不绑定 Codex，也可以改写给 Claude Code、Cursor、Kiro、Windsurf 或其他 AI agent 使用。

## Professional Overview

Loop Project is an AI-agent project workflow for non-coders and product owners who want to build software with AI agents without letting the project drift, bloat, or lose context.

This repository currently includes a Codex-compatible skill implementation, but the method is agent-agnostic. It can be adapted to Claude Code, Cursor, Kiro, Windsurf, custom multi-agent systems, or any coding agent that can follow project documents and workflow rules.

It turns vague product ideas into a structured AI-assisted project workflow:

```text
Idea discussion
→ requirement discovery
→ external research
→ project brief
→ role-based documents
→ scoped implementation
→ QA and non-coder acceptance
→ change log and retrospective
→ next loop
```

The core idea is simple: do not treat AI coding as one prompt followed by one code dump. Treat it like a small AI project company with roles, documents, loops, verification, and memory.

## What This Is

Loop Project is a master orchestration skill. It does not try to put every possible workflow into one giant prompt. Instead, it coordinates multiple Loop Engineering workflows and loads the smallest relevant reference for the current project stage.

```text
Master Skill
→ selects the current loop
→ reads the required project documents
→ calls relevant tools or external skills when needed
→ produces or updates durable documents
→ verifies the result
→ records what changed
```

It is designed for users who may not write code themselves but still need to control product direction, scope, quality, cost, and delivery.

## Core Principles

### Documents Are Project Memory

The project should not depend only on chat history. Every important project state should be stored in documents:

- What the project is
- Who it serves
- What is in scope
- What is out of scope
- What decisions were made
- What changed
- What still needs to be verified

### Roles Are Responsibility Boundaries

AI roles are not decorative personas. Each role owns a different responsibility:

- Product Manager: requirements, MVP scope, user stories, acceptance criteria
- Researcher: external evidence, competitors, feasibility, risks
- Designer: UX, interaction, visual direction, design acceptance
- Engineer: scoped implementation and technical verification
- QA / Tester: pass/fail validation and reproduction steps
- Project Manager / Orchestrator: routing, progress, logs, risks, next steps
- Architecture / Code Hygiene Reviewer: structural sanity and complexity control

### Loop Engineering Beats One-Shot Coding

Each project phase is a loop:

```text
Read → Clarify → Research → Plan → Act → Verify → Record → Reflect → Next
```

The agent must read current documents before work and update documents after work.

### Non-Coder Acceptance Is Mandatory

Verification must be understandable to the user. It should answer:

- What page should I open?
- What should I click?
- What should I enter?
- What should happen?
- What would count as failure?
- Which old behavior should still work?

## Included Loop Engineering Workflows

The package includes one master skill and ten reference files.

### 1. Requirement Discovery Loop

Turns a vague idea into:

- Project goal
- Target users
- Core scenarios
- MVP scope
- Out-of-scope list
- User stories
- Acceptance criteria
- Open questions

File: `loop-project/references/requirement-loop.md`

### 2. Research Loop

Forces evidence-backed thinking when facts should not be guessed.

Use it for:

- Competitor research
- User research
- Technical feasibility
- API and library checks
- Pricing and cost research
- Design references
- Platform rules and policy checks

File: `loop-project/references/research-loop.md`

### 3. Design Loop

Keeps product experience and visual direction from drifting.

It records:

- Product personality
- UX flow
- Core screens
- Interaction rules
- Visual style
- Responsive behavior
- Do-not-change constraints
- Design acceptance criteria

File: `loop-project/references/design-loop.md`

### 4. Implementation Loop

Controls coding work through small, verifiable changes.

Before coding, the agent must state:

- Documents read
- Relevant files
- Assumptions
- Ambiguities
- Task scope
- Explicit non-goals
- Verification plan

File: `loop-project/references/implementation-loop.md`

### 5. QA And Non-Coder Acceptance Loop

Transforms technical verification into visible user checks.

It produces:

- Test scenarios
- Pass/fail status
- Reproduction steps
- Failure signs
- Manual acceptance instructions

File: `loop-project/references/qa-loop.md`

### 6. Change Log And Retrospective Loop

Preserves what happened and why.

It records:

- Role
- Task
- Documents read
- Files changed
- Reason for change
- Verification
- Known risks
- Next step

File: `loop-project/references/change-log-loop.md`

### 7. Cost, Time, And Risk Loop

Helps a non-coder understand likely project cost and uncertainty.

It estimates:

- Low-cost MVP
- Standard version
- Full version
- Feature complexity
- Cost drivers
- Unknowns
- Suggested scope cuts

File: `loop-project/references/cost-risk-loop.md`

### 8. Role System

Defines the responsibilities, inputs, outputs, and boundaries of each AI role.

File: `loop-project/references/role-system.md`

### 9. Document System

Defines the recommended project structure:

```text
project/
  app/
  tests/
  docs/
    00-project-brief.md
    01-product-requirements.md
    02-design-requirements.md
    03-tech-plan.md
    04-test-plan.md
    05-acceptance.md
    06-change-log.md
    07-decisions.md
    08-work-logs/
  research/
  handoff/
```

File: `loop-project/references/document-system.md`

### 10. Method Foundations

Explains the research basis behind the skill:

- Spec-driven development
- Multi-agent software company workflows
- Multi-agent research
- Acceptance criteria
- Decision records
- Estimation uncertainty

File: `loop-project/references/method-foundations.md`

## Repository Structure

```text
.
├── README.md
├── loop-project/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
│       ├── requirement-loop.md
│       ├── research-loop.md
│       ├── design-loop.md
│       ├── implementation-loop.md
│       ├── qa-loop.md
│       ├── change-log-loop.md
│       ├── cost-risk-loop.md
│       ├── role-system.md
│       ├── document-system.md
│       └── method-foundations.md
└── VALIDATION.md
```

## How To Use With Any Agent

Loop Project is not limited to Codex. For any AI coding agent, give it the Loop Project documents and ask it to follow the same rules:

```text
Use Loop Project.
Do not start coding immediately.
First identify the current loop: requirement, research, design, implementation, QA, change log, or cost/risk.
Read or create the project documents.
Ask questions if the requirement is unclear.
Use external tools when facts need verification.
Make only scoped changes.
Verify the result.
Update the change log and next-step state.
```

The important part is not the tool name. The important part is that the agent follows the loop:

```text
Read → Clarify → Research → Plan → Act → Verify → Record → Reflect → Next
```

## Codex-Compatible Skill Usage

The included `loop-project/` folder is packaged as a Codex-compatible skill.

Clone this repository, then copy the skill folder into your Codex skills directory:

```bash
git clone https://github.com/<your-account>/loop-project.git
cp -R loop-project/loop-project ~/.codex/skills/
```

Restart Codex if needed so the skill list refreshes.

## Example Prompts

For a new idea:

```text
Use the loop-project skill.
I have an idea for a product, but I do not code.
Do not start coding yet.
First run the requirement discovery loop and help me create the project brief, product requirements, MVP scope, non-goals, and acceptance criteria.
```

For an existing project:

```text
Use loop-project to organize this project.
First inspect the current project state, create or update the document system, then tell me which loop we should enter next.
```

For implementation:

```text
Use loop-project implementation loop.
Read the latest project brief, product requirements, design requirements, and acceptance checklist before changing code.
Make the smallest safe change, verify it, and update the change log.
```

For QA:

```text
Use loop-project QA loop.
I do not know if this feature is done.
Give me non-coder acceptance steps and identify pass/fail results.
```

## Example Workflow

```text
User:
I want to build a small web app that helps creators plan Xiaohongshu posts.

Loop Project:
1. Routes to requirement discovery loop.
2. Asks product-manager-style questions.
3. Drafts project brief and MVP scope.
4. Routes uncertain market/design assumptions to research loop.
5. Returns with options and tradeoffs.
6. Updates product requirements.
7. Routes UI work to design loop.
8. Routes scoped feature tasks to implementation loop.
9. Routes completion checks to QA loop.
10. Updates change log and next-step handoff.
```

## Guardrails

Before implementation, the agent must state:

```text
Assumptions:
Ambiguities:
Tradeoffs:
This task will do:
This task will not do:
Documents read:
Verification plan:
```

After implementation, the agent must state:

```text
What changed:
Files/documents touched:
Why it changed:
How it was verified:
Non-coder acceptance steps:
Known limits:
Next recommended step:
```

## Stop Conditions

The agent should stop and return to clarification or diagnosis when:

- Two consecutive attempts fail without a new hypothesis.
- Requirements and acceptance criteria conflict.
- The implementation requires unrelated architecture or design changes.
- The user goal changed but project documents were not updated.
- Current facts are needed but no research/tool check has been done.
- The agent cannot explain how the user can verify the result.

## Validation Status

This package has been locally validated.

Checks performed:

```text
Codex skill validator: passed
Placeholder scan: passed
Reference routing check: passed
Zip/package integrity check: passed
```

Validator result:

```text
Skill is valid!
```

See `VALIDATION.md` for the packaging validation notes.

## Research Basis

Loop Project is inspired by and aligned with several broader software and AI-agent patterns:

- Kiro-style spec-driven development: requirements, design, and task documents before implementation.
- MetaGPT-style multi-agent software company: specialized roles, SOPs, and intermediate artifacts.
- BMAD-style agent workflows: structured phases and specialized agents.
- Anthropic-style multi-agent research: external tool use, parallel exploration, and synthesis.
- Acceptance criteria practice: clear, testable, outcome-oriented completion standards.
- Architecture Decision Records: preserving why important decisions were made.
- Software estimation uncertainty: early estimates should be ranges with confidence, not fake precision.

Useful references:

- Kiro Specs: https://kiro.dev/docs/specs/
- MetaGPT paper: https://arxiv.org/html/2308.00352v7
- Anthropic multi-agent research system: https://www.anthropic.com/engineering/multi-agent-research-system
- BMAD Method documentation: https://mintlify.wiki/bmad-code-org/BMAD-METHOD
- Martin Fowler on spec-driven development: https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html
- Atlassian on acceptance criteria: https://www.atlassian.com/work-management/project-management/acceptance-criteria
- AWS ADR process: https://docs.aws.amazon.com/prescriptive-guidance/latest/architectural-decision-records/adr-process.html

## Current Status

Version: v0.1

This is a packaged and validated local skill draft. It is ready for real-project trial use, but it should continue evolving based on actual failures, unclear moments, and repeated project patterns.

## Roadmap

Possible next improvements:

- Add project bootstrap templates.
- Add automatic document creation scripts.
- Add example projects.
- Add checklist-based QA templates.
- Add cost-estimation examples.
- Add installation script.
- Forward-test the skill with independent agents on realistic projects.
- Add a Chinese-first version of all reference docs if needed.

## License

No license has been selected yet. Add a license before treating this as an open-source project for external reuse.
