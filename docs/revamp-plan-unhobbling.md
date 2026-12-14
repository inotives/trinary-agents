# Revamp plan: unhobbling trinary-agents and trinary-rapid

Status: decided and implemented 2026-12-14 on branch `revamp/unhobbling` (trinary-agents 2.0.0, trinary-rapid 2.0.0); measurement runs pending. Written 2026-12-14 against `trinary-agents`
1.2.0 and `trinary-rapid` 1.1.0. `trinary-tweak` and
`trinary-workspace-backup` are out of scope.

## Why

Three Anthropic engineering posts describe how the Claude Code team builds and
checks code with agents today. Much of trinary's structure was written to patch
weaknesses of earlier models, and the posts now treat that kind of structure as
an anti-pattern: it costs tokens and time without improving results on current
models.

- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
  (Lance Martin, 2026-12-08). Harness structure that helped older models
  over-constrains newer ones. On Anthropic's toy support-desk benchmark, a
  reviewer on every tool call raised cost per ticket 89%, a mandated specialist
  sub-agent 55%, and a re-check after every refund 23%, with no accuracy gain.
  Advice: give goal, reasons and completion criteria; run one check on
  finished work; avoid fixed roles that mirror an org chart; keep required
  approvals and hard limits.
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)
  (Osmani, Westlee Lunt, Wang, 2026-10-15). AI review on every PR, findings
  tagged Important / Nit / Pre-existing, human review tiered by risk set from
  the change, not the author. Agent-reviews-agent loops do not converge on
  their own: they cap rounds at 3, re-review only the new diff after the first
  passes, flag a bug class instead of one line, and never repeat a posted
  finding. Passing after one round went from 65% to 78%.
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
  (Osmani, 2026-11-16). Verification means running the change end to end.
  "Changes can't modify their own checks": checks are read from the base
  branch. Every commit is stamped with how it was verified ("none" is valid).
  Escalate to a human after 3 failed rounds. Do not stack reviewers; tune
  the one you have. Prune rules on a routine.

A write-up for the blog, with figures:
`/notes/2026-12-14-unhobbling-trinary-agents` on inotives.github.io.

## Evidence from this repo's own records

From `trinary-workspace/features/` (IP-0002 and IP-0003, October 2026):

| Measure | Value |
| --- | --- |
| Tasks | 7 |
| Handoff files | 34: 18 project-manager (53%), 8 worker, 8 reviewer |
| Words of workflow records | 16,824 (about 2,400 per task) |
| Tasks approved on the first review | 6 of 7 |
| Task that needed rework | IP-0003 T-0001 (scaffold and templates for trinary-rapid): 3 blocking findings, all spec gaps that later tasks built on |
| `trinary-agents` SKILL.md | 5,293 words; 68 uses of "never / do not / only" |
| `trinary-rapid` SKILL.md | 3,172 words; 31 uses of "never / do not / only" |
| Rapid runs (RF-0001, RF-0002) | Both `RESULT: DELIVERED`, both `review: self-verified` |

Reading: per-task review mostly confirmed good work, and paid off once, on the
task that set the pattern for the rest. That argues for review by risk, not for
removing review. The sample is small and all of it is work on this repo.

## Anti-patterns found

| # | Anti-pattern | Where (1.2.0 / 1.1.0) |
| --- | --- | --- |
| A1 | Review at every step | agents step 5: a reviewer subagent for every completed task |
| A2 | Redundant verification | agents step 5: reviewer "treats the worker's 'Checks run' as claims" and re-runs them; rapid step 7 asks the same |
| A3 | Fixed roles, forced delegation | agents: PM / worker / reviewer for every task; "Dispatch only one task at a time, even when multiple tasks are ready" (Operating rules) |
| A4 | Prescribed process | agents: 7 task statuses, 5 feature statuses, 4 handoff templates, 5-branch loop in step 6, dashboard regenerated after every status change |
| A5 | Rules without reasons | 68 / 31 "never / do not / only"; many give no reason, so a newer model cannot tell when they stop applying |
| A6 | Checks the change can edit | acceptance checks live in the plan README on the same branch the implementer commits to |
| A7 | Format rigidity | rapid step 8: report renderer validates exact section names, order and table columns |

## Keep

These match what Anthropic still does, or are the human's choices rather than
model crutches:

- Plan approval before project files change; explicit human acceptance at the
  end. ("Keep required approvals.")
- No push, merge, or acceptance without the human's explicit request.
- One fresh-context review of the finished work. The anti-pattern is reviewing
  every step, not reviewing.
- Never describing self-verified work as independently reviewed (the
  `review: independent | self-verified | skipped` stamp is exactly the
  verification post's commit stamp).
- The 3-round cap before escalating to the human (already in agents step 6).
- Durable records that let a fresh session resume.
- The backlog.
- One question at a time in the interview: this is the human's preference.
  Shorten its description to the goal and the reason, not the mechanics.
- Harness independence (repo `AGENTS.md`). Claude Code features such as hooks
  or `/goal` may be mentioned only as optional adapters.

## Proposed changes: trinary-agents (major version, 2.0.0)

1. **One review per feature, sized by risk.** (A1)
   - Replace the per-task reviewer with one fresh-context review of the whole
     feature diff before acceptance.
   - Per-task review only for tasks the plan marks as risky: auth, CI
     workflows, migrations, release or install scripts, and the first task
     that sets a pattern others build on (the T-0001 case above).
   - Findings tagged `Important`, `Nit`, or `Pre-existing`. Only `Important`
     blocks. `Pre-existing` goes to the backlog.
   - After the first round, re-review only the diff since the last review and
     do not repeat a finding already raised. Keep the 3-round cap; at the cap
     the reviewer asks the human to reconsider the approach.
2. **Verify once, with checks the work cannot edit.** (A2, A6)
   - The plan's acceptance checks become one runnable verify command (or a
     short list of commands), written into the plan and fixed at the plan
     commit.
   - The reviewer reads checks from the plan commit (`git show
     <plan-sha>:<path>`), not from the working branch. A change to a check is
     a plan change and needs human approval.
   - Prefer checks that run the feature end to end over unit tests alone.
   - The implementer runs the verify command once at the end; the reviewer
     reads its output and reruns only what it doubts, saying which.
3. **Drop the org chart.** (A3)
   - The main agent implements by default, as in rapid.
   - Delegate a task when it needs its own context window, or run ready tasks
     in parallel when they touch different files. State this as the reason,
     not as a rule.
   - "Project manager" becomes the main agent's bookkeeping, not a role with
     its own handoffs.
4. **One progress log instead of handoff files.** (A4)
   - Keep the feature README (plan) and the task list with `depends_on`.
   - Replace per-role handoff files with one append-only `progress.md` per
     feature: dated entries for task done (what changed, checks), review
     result, blocker and human response.
   - Collapse task statuses to `todo`, `doing`, `done`, `blocked`. Keep feature
     statuses aligned with rapid.
   - Generate the dashboard on demand (and at acceptance), not after every
     status change. `generate_dashboard.py` and its tests need updating for the
     new statuses and the progress log.
   - Resuming reads the plan, task list, progress log and `git log`.
5. **Rewrite SKILL.md as goals, reasons and done-criteria.** (A5)
   - Target under 2,000 words.
   - Every hard rule that stays carries its reason in one clause.
   - Move templates to `references/` so the main file holds the workflow only.

## Proposed changes: trinary-rapid (minor or major, decide with the human)

1. **Review when the change needs it.** Low-risk changes (docs, copy,
   config without behavior change) may finish with the verify command and
   `review: self-verified`. Code changes keep one independent review. The plan
   records which applies and why. (A1)
2. **Fix the verify command at the plan commit**, as in agents change 2. (A2, A6)
3. **Loosen the report validator** to what a reader uses: outcome line,
   acceptance-check results, review stamp, pending issues. Section order and
   exact table columns become warnings, not refusals. `render_report.py`,
   `references/report.md` and the tests change with it. (A7)
4. **Shorten the interview and fit-check text** to their goals. (A5)
5. Keep statuses and conventions aligned with agents (repo `AGENTS.md`).

## Repo changes that come with it

- `AGENTS.md` says "Preserve the project-manager, worker, and
  independent-review boundaries in workflow changes." Change 3 removes the
  fixed boundaries on purpose. Rewrite that line to what must hold: an
  independent reviewer for the finished work and for risky tasks, and no
  claim of independent review for self-verified work.
- README: workflow description, diagrams in `assets/` (`trinary-agents-workflow.svg`,
  `trinary-agents-decision-flow.svg`) and dashboard screenshot.
- `VERSION` and `CHANGELOG.md` for each changed skill (`validate-version-bumps`
  check). Agents is a breaking change to the workspace format: 2.0.0.
- Existing `trinary-workspace/features/` records stay as they are. Decide
  whether 2.0.0 can resume a 1.x feature or asks the human to finish it on 1.x.

## Measure before and after

The unhobbling post's last advice is to evaluate your own harness, comparing
score and cost. Before merging:

1. Pick one small, real feature (3 to 5 tasks) and run it on 1.2.0 and on the
   revamped version, from the same base commit.
2. Record per run: tokens (or cost), wall-clock time, subagents launched,
   review rounds, findings by tag, words of workflow records, and whether the
   human acceptance check found a bug.
3. Do the same for one rapid run on 1.1.0 and the revamped rapid.
4. Keep the results in the PR description; the blog follow-up uses them.

## Suggested order of work

1. Decide the open questions below with the human.
2. trinary-agents: changes 1 and 2 (review and verify), with tests for any
   script change.
3. trinary-agents: changes 3 and 4 (roles, progress log, statuses, dashboard).
4. trinary-agents: change 5 (rewrite and trim), then the repo changes.
5. trinary-rapid: changes 1 to 4.
6. Measurement runs, then PR.

Consider running this through `trinary-agents` 1.2.0 itself: it doubles as the
"before" measurement.

## Decisions (2026-12-14, human)

- Risk list: the proposed default stands. Auth, CI workflows, migrations,
  release or install scripts, and the first task that sets a pattern always
  get per-task review; the plan may name more, with a reason.
- Parallel tasks: allowed by default when their files do not overlap.
- Progress log: one append-only `progress.md` per feature.
- Dashboard: dropped. `generate_dashboard.py`, its tests, reference and
  assets are removed; the plan, task list and progress log are the record.
- Versions: trinary-agents 2.0.0 and trinary-rapid 2.0.0.
- In-flight 1.x features: 2.0.0 detects the 1.x layout (`handoffs/`
  folders), leaves it untouched, and asks the human to finish it on 1.2.0 or
  start it again.
- Rapid's HTML report goes the same way as the dashboard: all final reports
  are Markdown. `render_report.py`, its tests, `references/report.md` and
  `assets/report/` are removed; this replaces rapid change 3 (loosening the
  validator). The `test-skills` check stays, as it is required by the
  ruleset, and runs any `skills/*/tests/` folder.
- Work order: done directly on this branch, one commit per step, stopping
  before the measurement runs and the PR.
