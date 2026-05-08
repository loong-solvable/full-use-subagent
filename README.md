# full-use-subagent

`full-use-subagent` is a Codex skill for general software development tasks where the user wants to trade AI subscription quota and tokens for better speed, coverage, and quality.

Instead of letting one agent read, implement, test, and review everything sequentially, this skill turns the main agent into a controller. The controller opens as many useful subagent lanes as the current coding IDE or agent platform allows, then integrates and verifies the final result.

## Install

Clone this repo into your Codex skills directory:

```bash
git clone https://github.com/loong-solvable/full-use-subagent.git ~/.codex/skills/full-use-subagent
```

Then invoke it in Codex:

```text
Use $full-use-subagent for this development task. Max out useful parallel subagents and do not optimize for token use.
```

## When to Use

Use this skill when you start almost any coding task and want maximum parallel help without worrying about token consumption, especially:

- Opening a broad development task with a brief prompt
- Building a medium or large feature
- Fixing complex bugs with multiple possible causes
- Refactoring across several independent modules
- Adding or repairing test coverage
- Investigating many failing tests
- Running implementation, verification, and review at the same time
- Spending available AI quota to reduce elapsed time

## What It Does

The main agent stays responsible for the final outcome and dispatches specialized subagents such as:

- Explorers: map architecture, entry points, tests, conventions, data flow, and risks
- Workers: implement bounded changes in disjoint write scopes
- Verifiers: run tests, reproduce bugs, inspect UI/API behavior, and validate fixes
- Reviewers: check spec compliance, code quality, regressions, and edge cases
- Fixers: address targeted failures from tests or review findings

The skill aims to fill every useful available lane. If implementation cannot be split safely, extra capacity is used for read-only exploration, verification, review, risk scanning, documentation checks, or alternate root-cause analysis instead of competing edits.

## Safety Model

Maximum parallelism is useful only when agents do not overwrite each other. The skill uses:

- One writer per overlapping write scope
- Explicit owned paths and forbidden paths for each worker
- No duplicate workers editing the same files
- Review of all returned changes before integration
- Final verification by the controller

The controller should never treat a subagent success report as proof. It must inspect changes, resolve conflicts, and run the relevant tests or checks.

## Good Fit Examples

```text
Use $full-use-subagent to add GitHub OAuth login, including backend routes, UI wiring, tests, and review.
```

```text
Use $full-use-subagent to investigate and fix these failing test files. Max out parallel subagents.
```

```text
Use $full-use-subagent to refactor this package into separate modules and add coverage for the new boundaries.
```

## Flexibility

This skill should remain flexible. It should not refuse a task just because the work split is imperfect. For small or tightly coupled tasks, it can still use extra agents for exploration, review, and verification while the controller or a single worker makes the core edit.

It is only truly unavailable when the platform has no subagent support.

In that case, the main agent should work locally and explain why delegation is unavailable.

## Files

- `SKILL.md`: trigger metadata and orchestration workflow
- `references/prompts.md`: reusable prompt templates for explorers, workers, verifiers, reviewers, and fixers
- `agents/openai.yaml`: UI metadata for Codex skill discovery
