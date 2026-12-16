# ADR 0001: Follow a lightweight, MVP-like AIDLC in Markdown

Status: Proposed · Date: 2026-12-16 · Deciders: tech lead, tutor

## Context

We want to build the TA Interview Tracker with AI agents writing most of the code, without losing control of scope or quality. The tutor's whiteboard flow is: requirement → modules → spec, test cases, design → plan, tasks → code → review → deploy. AWS publishes a full AI-DLC engine ([awslabs/aidlc-workflows](https://github.com/awslabs/aidlc-workflows)) with 5 phases, 33 stages, 14 agents and 11 workflow profiles. See [the comparison](../aidlc-comparison.md).

## Options considered

1. **Install the AWS AI-DLC engine** and run `/aidlc mvp`.
   - Pros: automatic approval gates, audit trail, traceability, role agents.
   - Cons: its own folder layout (not the tutor's structure); adds an engine, hooks and state files; heavy for a 3-day demo; ties the repo to that tool.
2. **Plain Markdown and HTML docs following the whiteboard flow**, borrowing a few AWS ideas.
   - Pros: matches what the tutor asked for; anyone can read and review it on GitHub; works with any agent, or with none.
   - Cons: gates and traceability are kept by people, not enforced by an engine.

## Decision

Option 2. We follow an **MVP-like profile**: full requirements, design and construction for each module, **no Operation phase** (observability, incident response, performance tuning), because this is a demo. From the AWS engine we borrow: `[Answer]:` tags for open questions, a traceability matrix, ADRs, and naming the profile.

## Consequences

+ The structure is the one the tutor asked for, and easy to learn from.
+ No tooling to install. Any AI agent can follow `CLAUDE.md`.
- Approval gates and traceability rely on discipline and review. Automatic checks (every doc has `Status:`, every AC has a TC) are planned in T-01.5.
- No operational readiness. Acceptable for a demo; not for production.

## Revisit when

The app goes to real production use, or several teams need to run the same process repeatedly. At that point, consider the AWS engine's Feature or Enterprise profile.
