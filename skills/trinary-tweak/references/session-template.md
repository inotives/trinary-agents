---
id: TW-0001
title: Example tweak session
status: Active
branch: tweak/example
base_commit: 0000000
origin: null
started_at: 2026-01-01T00:00:00Z
closed_at: null
checkpoints: per-change
review: human-iterated
reviewer: null
---

# TW-0001: Example tweak session

Origin: [BL-0001](../../backlog/BL-0001--example-item.md), or `None` when the session did not start from a backlog item.

## Focus

One or two sentences on what the human is polishing, quoting their first request.

## Changes

Append one entry per kept, dropped, or carried-over change:

### C1: Tighten card spacing — kept (approved)

- Request: "the cards feel cramped, give them more room"
- Iterations: 3 — tried 24px gap (too loose), 12px (too tight); settled on 16px with 20px padding.
- Result: Card grid uses `gap-4` and `p-5`; hover shadow unchanged.
- Files: `src/components/CardGrid.tsx`, `src/components/Card.tsx`
- Commit: abc1234

The status after the title is `kept (approved)`, `kept (moved on)`, `dropped`,
or `carried over`. Record the final result, not every attempt; Iterations keeps
the rejected alternatives in one sentence. For a dropped change, say why under
Result. `Commit:` is the checkpoint's short SHA, `none` for dropped and
carried-over changes, or `at wrap-up` for kept changes while checkpoints are
off.

## Decisions

- [YYYY-MM-DD] Pre-existing uncommitted files at start, scope-guard overrides, turned-off checkpoints, and decisions that span changes.

## Checks

- `command` — result, marking pre-existing failures. Filled at wrap-up.

## Review

- Not independently reviewed; each change was checked by the human. Replace with the reviewer, checks rerun, and findings when a wrap-up review ran.

## Open items

- Unfinished requests, carried-over changes, known rough edges, or `None`.

## Handoff

Written at wrap-up: summary, files changed since `base_commit`, backlog items captured or promoted, and how to continue.
