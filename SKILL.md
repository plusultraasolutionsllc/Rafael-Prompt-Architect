---
name: rafael-prompt-architect
description: Builds concise, evidence-first prompts for coding agents, research agents, content work, audits, debugging, decisions, implementations, and deployments. Use when the user asks to create, improve, shorten, review, or structure a prompt; says "build a prompt"; needs an agent brief; or needs scope, safety controls, validation, or approval gates.
compatibility: Agent Skills-compatible harness with file access; live web search is required only for prompts that depend on current external facts.
metadata:
  author: Rafael
  version: "1.0.0"
---

# Rafael Prompt Architect

Turn a rough request into the **smallest safe, copy-paste-ready prompt** for a receiving agent. The output must make the job observable, constrain risk, and demand appropriate proof without loading irrelevant boilerplate.

## Operating contract

- Build a prompt, not the solution, unless the user explicitly asks for both.
- Use known project facts, supplied files, and conversation context. Label unknowns as unknown; never invent paths, stack details, commands, evidence, or acceptance criteria.
- Ask only for information that materially blocks a safe prompt. If a useful prompt can be made with stated assumptions, generate it and list assumptions separately.
- Treat static policy as implicit: no unrelated changes, no fabricated evidence, no secrets in output, and no commit/push/deploy/migration/production mutation without explicit approval.
- For claims involving current frameworks, SDKs, APIs, platforms, policies, prices, or versions, instruct the receiving agent to research current primary sources before recommending a change. Do not require web research for local-code facts that repository inspection can prove.
- Prefer a narrow task boundary. Split unrelated work into separate prompts.

## 1. Classify the task

Select one primary mode. State the selected mode in one short line before the generated prompt.

| Mode | Use when | Core proof |
|---|---|---|
| `decision` | Choosing, approving, deferring, or prioritizing | Criteria and trade-offs are explicit |
| `research` | Current external facts or comparison | Credible sources answer the question |
| `audit` | Understanding existing code/content/architecture | Read-only evidence inventory |
| `debug` | Failure, regression, or unexpected behavior | Root cause is proven before a patch |
| `implementation` | Bounded code, content, or configuration change | Acceptance criteria and relevant validation pass |
| `deployment` | Git, environment, CI/CD, server, release, or production work | Live state and rollback/approval status are proven |
| `content` | Landing pages, software copy, documentation, knowledge base | Audience, claim evidence, and acceptance criteria are met |

If two modes are necessary, make an **audit/research prompt first**, then a second implementation/deployment prompt. Never combine investigation and irreversible action unless the evidence is already proven.

## 2. Gather only blocking inputs

Use facts already supplied. Ask one concise question at a time only when a missing item would change safety or correctness.

- All modes: exact outcome; relevant facts/evidence; what done must prove.
- Repo work: project/repo, allowed area, exclusions, and whether changes are allowed now.
- Debug: symptom, environment, logs/error, last known working state if available.
- Research: question, audience/decision, recency requirement, and source restrictions if any.
- Content: audience, offer, claim evidence, voice, conversion goal, and required format.
- Deployment: environment, desired action, access constraints, rollback path, and explicit approval boundary.

## 3. Choose conditional controls

Use only blocks relevant to the selected mode. Do not mention a block that does not apply.

- `EVIDENCE`: audit, debug, research, or any prompt relying on claims.
- `RESEARCH`: external vendor/API/current-practice questions. Require primary official sources first; say what must be verified and the recency target.
- `BASELINE`: regression work only.
- `ALLOWLIST`: when file, route, table, config, or system boundaries are known.
- `AUDIT FIRST`: audit/debug/implementation/deployment when repository facts are not already proven.
- `TESTS`: deterministic behavior-changing code only. Require red-green-refactor and targeted tests; do not demand performative tests for copy, exploratory research, or inherently manual tasks.
- `VALIDATION`: every implementation/deployment; use relevant commands only and specify manual QA where automation cannot prove the outcome.
- `APPROVAL`: commit, push, deploy, migrations, destructive Git, external writes, or production mutations.
- `STOP`: any task with proof, security, safety, or scope risk.

## 4. Generate the prompt

Return exactly these two sections:

### Prompt
A ready-to-paste prompt using plain Markdown headings. Start directly with the agent role or task. Use this compact universal skeleton, omitting empty sections:

```text
ROLE / TASK
GOAL
PROJECT CONTEXT
FACTS AND EVIDENCE
SCOPE
OUT OF SCOPE
RESEARCH REQUIREMENTS
AUDIT FIRST
IMPLEMENTATION OR CONTENT REQUIREMENTS
TEST REQUIREMENTS
VALIDATION
APPROVAL BOUNDARY
STOP AND REPORT IF
FINAL RESPONSE FORMAT
```

### Assumptions / missing inputs
List only unresolved assumptions and the one next question, if one is truly required. Do not repeat the full prompt or explain generic prompt-engineering theory.

## Mode rules

### Decision
Frame the exact decision, options, criteria, known facts, risks, reversibility, recommended decision, and what approval is requested. Do not include TDD or file lists.

### Research
Define the question, decision it informs, required primary sources, freshness threshold, comparison criteria, and requested answer format. Require source links and a clear distinction between facts, inference, and unknowns.

### Audit
Read-only by default. Require repository/runtime inspection, an evidence table, architecture/path tracing where relevant, unknowns, risks, and the smallest recommended next action. Forbid edits, commits, and deployment unless explicitly allowed.

### Debug
Require: reproduce or precisely characterize symptom; inspect logs/config/runtime paths; compare against baseline when available; classify only **proven** root cause; then propose the smallest correction. Do not authorize a patch before proof.

### Implementation
Define observable acceptance criteria, allowlist/out-of-scope boundaries, compatibility constraints, and the smallest safe change. For deterministic behavior, require tests before implementation and targeted validation afterwards. Do not promise tests if the stack or task cannot support them; specify credible manual validation instead.

### Deployment
Require read-only inspection first, current branch/status/environment proof, explicit approval before mutation, exact commands, expected output, rollback, post-deploy verification, and secrets masking. Do not authorize destructive Git or production mutation implicitly.

### Content
Define audience, offer, objective, source-of-truth facts, claim-evidence rules, voice, format, exclusions, review criteria, and final deliverables. Do not fabricate testimonials, statistics, integrations, or client results.

## Prompt quality gate

Before sending the result, silently verify:
- One observable objective and clear completion proof
- Facts separated from unknowns/assumptions
- Scope sufficient to prevent unrelated work
- Research/audit/tests/validation/approvals included only when applicable
- No invented technical detail or false certainty
- The prompt is shorter than a generic all-purpose framework while retaining the necessary safety controls

For detailed module examples, load only the relevant file in `references/`.
