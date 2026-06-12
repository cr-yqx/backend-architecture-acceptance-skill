---
name: backend-architecture-acceptance
description: Evidence-based acceptance workflow for AI-generated backend architecture. Use when Codex needs to review, validate, or turn into project rules a backend scaffold created by AI or vibe coding tools; when the user asks whether a backend architecture is ready for business feature development; when creating backend architecture acceptance reports, directory responsibility tables, API response contracts, runtime evidence packs, or backend implementation guidelines for Codex/Cursor/AI agents.
---

# Backend Architecture Acceptance

## Purpose

Use this skill to verify whether an AI-generated backend scaffold is a stable base for business development. Do not accept "done", "optimized", or "best practice" claims without file paths, commands, examples, logs, or other checkable evidence.

The user may be non-technical. Explain findings in plain language, but keep the evidence precise.

## Workflow

1. **Collect project context**
   - Locate product/business docs, backend architecture docs, README, package or project manifests, env examples, startup scripts, tests, and source directories.
   - Identify backend language, framework, module layout, database layer, auth layer, config mechanism, logging mechanism, and API style.
   - If required docs are missing, mark the related acceptance items as `未验证`; do not invent rules.

2. **Audit rules before features**
   - Build an acceptance matrix with: `验收项`, `规则来源`, `对应文件`, `验证方式`, `实际证据`, `结论`.
   - Require evidence for every pass.
   - Treat undocumented assumptions as risk, even when the code appears to run.

3. **Validate directory responsibilities**
   - Produce a directory responsibility table.
   - Check whether each directory has one main purpose, clear allowed/prohibited contents, and a source: framework default, framework recommendation, or project custom convention.
   - Flag vague descriptions like "handles business logic" repeated across many folders.

4. **Run a minimal module rehearsal**
   - Do not jump into full business implementation.
   - Trace one small hypothetical module through request entry, validation, business rule, data access, response formatting, error handling, auth, config, and logging.
   - Verify that the proposed files follow the directory responsibility table.

5. **Demand concrete API and error examples**
   - Require HTTP status codes and JSON examples for list, detail, create, update, delete, empty list, validation error, unauthenticated, unauthorized, not found, and system error.
   - Verify whether framework-native behavior is reused where appropriate.
   - If custom business error codes exist, require format, naming, and ownership rules.

6. **Review framework reuse and custom abstraction boundaries**
   - Prefer framework mechanisms for validation, routing, middleware, dependency injection, HTTP status codes, exception handling, logging, and configuration.
   - Require every custom abstraction to state the problem it solves and what breaks if removed.
   - Flag premature wrappers that exist only because they look professional.

7. **Create a runtime evidence pack**
   - Verify dependency install command, startup command, listening port, health check, config source, `.env.example`, database connection check, request log example, and error log example.
   - Commands that were not actually run must be marked `未验证`.
   - A changing or ambiguous startup command is an acceptance failure.

8. **Close with a decision**
   - Summarize what passed, what failed, where the evidence is, and whether each failed item blocks business development.
   - Give one explicit final decision: `可以进入业务开发`, `可以有限进入业务开发`, or `暂不建议进入业务开发`.
   - If accepted, recommend creating or updating a backend implementation guideline document and committing the backend scaffold as a stable baseline.

## Output Requirements

Always prefer a concise evidence report over a long essay. Include:

- Executive conclusion.
- Acceptance matrix.
- Directory responsibility table.
- Minimal module rehearsal.
- API response examples checklist.
- Framework reuse/custom abstraction review.
- Runtime evidence pack.
- Required follow-up actions.

Use `未验证` for anything without evidence. Do not soften it into `基本完成`.

## Reference Prompts

For reusable Chinese prompt templates and checklist details, read `references/checklists-and-prompts.md` when the user asks for prompt wording, a reusable checklist, a README, an agent constitution rule, or a backend implementation guideline.
