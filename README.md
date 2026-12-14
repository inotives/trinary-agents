<p align="center">
  <img src="assets/trinary-agents.svg" alt="Trinary Agents mark" width="150">
</p>

<h1 align="center">trinary-agents</h1>

<p align="center">
  An agent-harness-agnostic workflow for planning and delivering feature work.
</p>

<p align="center">
  Human-approved plans, checks fixed up front, one independent review of the finished work, and a durable Markdown record.
</p>

<p align="center">
  <a href="skills/">Skills</a>
  ·
  <a href="https://github.com/inotives/trinary-agents/releases">Download releases</a>
  ·
  <a href="docs/skill-releases.md">Release and versioning policy</a>
  ·
  <a href="LICENSE.md">MIT License</a>
</p>

---

## What This Repository Contains

`trinary-agents` is a focused home for skills and supporting tools for
delivering feature work with agents under human approval: a plan the human
approves, checks fixed before the work starts, one independent review of the
finished work, and a record any session can resume from. The workflow uses
ordinary Markdown files so plans, tasks, and progress stay readable across
agent harnesses. It aims to work with Codex, Claude, Pi, OpenCode, and other
agents that provide delegation capabilities.

Harness-specific discovery or installation instructions can be added alongside
the core skills without making those integrations requirements of the workflow.

## Why This Project Exists

I created [AgentRig](https://github.com/inotives/agent-rig) to scaffold and run
multi-agent workflows using configurable agent profiles. It defaults to SQLite
for workflow state and also supports Markdown storage.

Even with that tooling, I found the initial setup could feel difficult, and
ad-hoc tasks could feel disconnected from the ongoing workflow. That experience
led me to express the tri-agent workflow as portable skills with plain Markdown
plans, task records, and progress logs. The goal is to make the workflow easier
to start and keep its activity visible in the project, without requiring a
dedicated runtime or database.

## Skill Model

Each skill lives in its own directory and can be copied independently:

```text
skills/
└── <skill-name>/
    ├── SKILL.md          # purpose, trigger, workflow, requirements, limits
    ├── VERSION           # independent SemVer version for this skill
    ├── CHANGELOG.md      # per-version notes used for GitHub Releases
    ├── assets/           # optional bundled resources
    ├── references/       # optional detail loaded only when needed
    ├── scripts/          # optional supporting tools
    └── tests/            # optional checks for supporting tools
```

`SKILL.md` is the source of truth for each skill. Add scripts and tests only
when a skill needs them; keep the core instructions portable and document any
runtime assumptions at the skill that introduces them. Each skill is released
and versioned independently. When a pull request changes a skill, increment
that skill's `VERSION`; GitHub checks this before allowing the merge. See the
[release policy](docs/skill-releases.md).

## Skills

| Skill | What it does |
| --- | --- |
| [Trinary Agents](skills/trinary-agents/SKILL.md) | Plan multi-task feature work, track dependencies, verify once against checks fixed at the plan commit, review the finished feature independently (and risky tasks on their own), and keep one progress log. |
| [Trinary Rapid](skills/trinary-rapid/SKILL.md) | Deliver a small, well-bounded feature or fix fast: a short interview, one plan approval with a fixed verify command, an independent review for code changes, a Markdown report, and a final human acceptance. |
| [Trinary Tweak](skills/trinary-tweak/SKILL.md) | Iterate on small, ad hoc changes such as UI polish: ask, check, give feedback, repeat, with a checkpoint per kept change and a session record and handoff at the end. |
| [Trinary Workspace Backup](skills/trinary-workspace-backup/SKILL.md) | Back up, verify, and restore `trinary-workspace/` through a connected Google Drive integration. |

Download the latest ZIP releases from the
[GitHub Releases](https://github.com/inotives/trinary-agents/releases) page.
Each release ZIP contains the skill folder at its root.

To install Trinary Agents in your project, run one of these from the project
root:

```sh
# Codex
npx skills add inotives/trinary-agents --skill trinary-agents --agent codex

# Claude Code (installs to .claude/skills/trinary-agents/)
npx skills add inotives/trinary-agents --skill trinary-agents --agent claude-code
```

To install Trinary Rapid, use the same commands with `--skill trinary-rapid`:

```sh
# Codex
npx skills add inotives/trinary-agents --skill trinary-rapid --agent codex

# Claude Code (installs to .claude/skills/trinary-rapid/)
npx skills add inotives/trinary-agents --skill trinary-rapid --agent claude-code
```

To install Trinary Tweak, use the same commands with `--skill trinary-tweak`:

```sh
# Codex
npx skills add inotives/trinary-agents --skill trinary-tweak --agent codex

# Claude Code (installs to .claude/skills/trinary-tweak/)
npx skills add inotives/trinary-agents --skill trinary-tweak --agent claude-code
```

For the Claude app (not Claude Code), download the skill ZIP from GitHub
Releases and upload it from **Customize → Skills**. See Anthropic's guide to
[using skills in Claude](https://support.claude.com/en/articles/12512180-use-skills).

Claude Code runs the reviewer as a separate sub-agent with fresh context
through its `Agent` tool, which satisfies the independent review.

## How the Workflow Works

![Trinary Agents workflow: the human approves the plan and tasks once; the plan commit fixes the checks, verify command and risky tasks; the main agent builds, with subagents for their own context or parallel work and per-task review for risky tasks; the verify command runs once from the plan commit; one fresh-context review covers the whole feature for at most three rounds; the human accepts. Records are the plan, tasks.md, progress.md and the backlog.](assets/trinary-agents-workflow.svg)

The human answers an interview, one question at a time, and approves the plan
and its task list once. The plan fixes the acceptance checks and a verify
command at the **plan commit**: the work cannot edit the checks that judge it,
and changing one is a plan change the human approves.

The main agent then builds the tasks in dependency order. It hands a task to a
subagent when the task needs its own context, or runs ready tasks in parallel
when they touch different files. Each finished task is committed with a
`Verified:` trailer naming what ran.

When every task is done, the verify command runs once, read from the plan
commit. One reviewer with fresh context then reviews the whole feature. Its
findings are tagged `Important` (blocks), `Nit`, or `Pre-existing` (goes to
the backlog); after the first round it sees only the new diff, and after three
rounds with Important findings left the human is asked whether to change the
approach. Tasks the plan marks as risky (auth or permissions, CI workflows,
migrations, release or install scripts, and the first task that sets a
pattern) also get their own review before dependent tasks start.

Why it works this way, and what changed from 1.x, is in
[Why 2.0](#why-20).

### Decision flow

Points marked **H** need the human. A blocked task waits for the human's
answer; work the answer cannot change may continue.

![Trinary Agents decision flow: a feature request or backlog item starts a branch; the agent interviews the human, writes the plan and tasks, and the human approves; the plan commit fixes the checks; the agent picks ready tasks, builds, checks and commits each, asks the human when blocked, and reviews risky tasks before dependents start; when all are done it verifies once from the plan commit, runs one feature review with up to three rounds, and asks the human to accept or request changes](assets/trinary-agents-decision-flow.svg)

### Backlog

The backlog holds ideas and bugs that are not part of an approved feature yet.
Each item is one Markdown file in
`trinary-workspace/backlog/BL-XXXX--<item-slug>.md` with a `type` of `idea` or
`bug`; the rules are in each skill's `SKILL.md` and the template in its
`references/backlog-item-template.md`.

- **Capture.** Items come from the human ("add this to the backlog"), from
  `Pre-existing` review findings, and from out-of-scope issues found while
  building or during acceptance. They never change the current feature's
  scope.
- **Discuss.** Ask to go through the backlog and the agent lists the
  `open` and `discussing` items. Pick one to shape; each discussion round is
  appended to the item with the human's input preserved.
- **Promote or drop.** Only the human chooses an item for the next feature. The
  agent starts a new feature branch, uses the item's notes to seed the
  plan interview, records the item as the plan's `origin`, and marks the item
  `promoted`. Items the human rejects are marked `dropped` with the reason.
  Items are never deleted.
- **Bugs.** A bug goes to the backlog only when it is outside the current
  work: a bug in the current change is a review finding, and one that
  stops the feature is a blocker. A bug item records reproduction steps and
  expected versus actual behavior. When promoted, the plan interview focuses
  on reproduction and impact, a small fix can be a single-task plan on a
  `fix/` branch, and acceptance must include a check that fails before the
  fix and passes after it.

Backlog changes are committed with the next workflow checkpoint on the current
branch, so items captured on an unmerged feature branch only appear on other
branches after it merges.

## Why 2.0

Trinary Agents 1.x and Trinary Rapid 1.x were built around what earlier
models needed: a project manager, a worker, and a reviewer for every task,
seven task statuses, four handoff templates, and many rules with no reason
given. Version 2.0 removes the structure that current models no longer
need, and keeps what is a human choice or a hard limit.

### What prompted it

Three Anthropic engineering posts describe how the Claude Code team builds
and checks code with agents today:

- [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)
  (December 2026). Structure that helped older models over-constrains newer
  ones. On Anthropic's toy support-desk benchmark, a reviewer on every tool
  call raised cost per ticket by 89% with no gain in accuracy. Give the goal, the reasons, and what
  "done" means; run one check on finished work; avoid fixed roles that
  mirror an org chart; keep required approvals and hard limits.
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/)
  (October 2026). Findings are tagged by severity. Agent-reviews-agent loops
  do not converge on their own: cap rounds at three, re-review only the new
  diff, flag a class of bug rather than one line, and never repeat a finding.
- [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)
  (November 2026). Verification means running the change end to end. A
  change cannot modify its own checks. Every commit says how it was
  verified, and "none" is a valid answer.

### What this repository's own records showed

The two Trinary Agents features run on this repository in October 2026 (7
tasks) produced 34 handoff files and 16,824 words of workflow records, about
2,400 words per task. 53% of the handoffs were the project manager recording
dispatches and status changes. Six of the seven tasks passed review on the
first try. The seventh, the scaffold that later tasks built on, had three
blocking findings, all gaps that would have spread into the tasks after it.

Review earned its keep once, on the task that set the pattern for the rest.
That argues for review sized by risk, not for no review.

### What changed, and why

| 1.x | 2.0 | Why |
| --- | --- | --- |
| A reviewer for every task | One review of the whole feature, plus per-task review for risky tasks | Per-task review mostly confirmed good work; the one real catch was a pattern-setting task, which 2.0 still reviews on its own. |
| The reviewer reran the worker's checks | The verify command runs once; the reviewer reads its output and reruns only what it doubts | Checks fixed in advance, with stamped results, remove the need to rerun everything on trust. |
| Checks lived in the plan on the working branch | Checks are fixed at the plan commit and read from there | A change that can edit its own checks can pass them without being right. |
| Project manager, worker, and reviewer roles | The main agent builds; subagents for their own context or parallel work | Handing every task to a fresh worker mostly repeats context the main agent already has. |
| One task at a time | Ready tasks may run in parallel when their files do not overlap | Waiting gained nothing when the tasks could not conflict. |
| Per-role handoff files, seven statuses, a dashboard | One `tasks.md`, one append-only `progress.md`, four statuses, Markdown reports only | Over half the records were bookkeeping; the plan, task list, and log are enough to resume. |
| Review findings without severity | `Important`, `Nit`, `Pre-existing`; only `Important` blocks; at most three rounds | Untagged findings do not converge; the cap sends a stuck approach back to the human. |
| Rapid: always one independent review | Independent for every code change; `self-verified` only for docs, copy, or configuration | A reviewer of a docs change mostly re-reads what the verify command proved; code always gets a second pair of eyes. |
| Rapid: an HTML report and a strict validator | A Markdown report the agent checks itself | Format validation cost turns without helping the reader. |
| 5,293 and 3,172 words; 68 and 31 uses of "never / do not / only" | Under 2,000 words each; every hard rule says why | Rules without reasons cannot tell a newer model when they stop applying. |

### What stayed

- Plan approval before any project file changes, and explicit human
  acceptance at the end: these are the human's decisions, not model crutches.
- No push, merge, or acceptance without the human asking.
- One fresh-context review of finished code, and never calling self-verified
  work independently reviewed.
- The three-round cap, durable records that let a new session resume, the
  backlog, and the one-question-at-a-time interview, which is how the human
  prefers to be asked.

### Caveats

The evidence is a small sample: two features, seven tasks, all on this
repository. Anthropic's figures describe its own systems. The plan is to run
the same small feature through 1.x and 2.0 and compare cost, time, review
rounds, and whether a bug reaches the human's acceptance check. The full
reasoning and the human's decisions are in
[the revamp plan](docs/revamp-plan-unhobbling.md), and a longer write-up is
[on the author's blog](https://inotives.github.io/notes/2026-12-14-unhobbling-trinary-agents).

### Upgrading from 1.x

Trinary Agents 2.0.0 changes the workspace format: task folders and per-role
handoff files are replaced by `tasks.md` and `progress.md`, and the dashboard
is removed. Features started on 1.x (folders with `tasks/*/handoffs/`) are not
converted; finish them on 1.2.0 or start them again.

Trinary Rapid 2.0.0 adds `## Verify` and `## Review` to the plan and drops
`report.html`. A rapid plan from 1.x is finished on 1.1.0, or the human
approves adding the two sections as a plan change.

## Trinary Rapid

Trinary Rapid is a lightweight companion to Trinary Agents for small,
well-bounded features and fixes. Use it when the change fits in about five steps
and does not span many modules: the agent interviews you one question at a
time, gets one plan approval with a verify command fixed at the plan commit,
implements the plan itself (with optional subagents for independent steps),
verifies once, writes a report, and asks the human to accept the result. The
plan says whether the change gets an independent review: every code change
does, refactors included; only docs, copy, or configuration with no behavior
change may finish `self-verified`, which the report states plainly. Use the
full Trinary Agents workflow for multi-module work, longer plans, interviews
that need more than about five questions, or dependency-tracked tasks. Rapid
recommends switching when one of those conditions applies; the human decides.

Each rapid feature lives in its own folder in the shared workspace:

```text
trinary-workspace/rapid/RF-XXXX--<slug>/
├── README.md     # the plan: scope, decisions, acceptance checks, step checklist
└── report.md     # the report, in Markdown, written from a template
```

The report's Outcome section opens with a single `RESULT:` line,
`RESULT: DELIVERED`, `RESULT: PARTIAL`, or `RESULT: NOT_DELIVERED`, followed
by acceptance check results, changes, findings, review, pending issues, and
completed steps. Each pending issue has a Type such as `bug:high` or
`idea:low`; out-of-scope pending issues go to the shared
`trinary-workspace/backlog/`.

Plan statuses match Trinary Agents feature plans: `Draft`, `Approved`,
`Implementing`, `Awaiting Human Acceptance`, and `Accepted`. The report's
status is `Awaiting Human Acceptance` until the human accepts. After the
report is committed, only the human's explicit acceptance sets `Accepted`,
recorded in a final acceptance commit; requested changes return the plan to
`Implementing`.

Reports are Markdown only; rapid 2.0.0 removed the HTML renderer. Before
presenting the report, the agent checks that the `RESULT:` line agrees with
the check results and that the review stamp matches what happened. When
`trinary-workspace/` is ignored by Git, rapid commits none of its records
(plan, report, backlog items) unless the human asks for specific files, such
as backlog items, to be committed; it commits the implementation files and
tells the human where the plan and report are. See the skill's
[`SKILL.md`](skills/trinary-rapid/SKILL.md).

## Trinary Tweak

Trinary Tweak is for interactive sessions of small, ad hoc changes, such as
UI polish, where the right result is found by looking at it: the human asks,
the agent makes the change, the human checks it and gives feedback, and the
loop repeats until the human moves on. There is no interview, plan approval,
or per-change review. Each kept change gets a checkpoint commit (never on the
default branch) so any approved state can be restored, and a dropped change
is undone without touching the human's own edits. A scope guard recommends
Trinary Rapid or Trinary Agents when a request touches the data model, APIs,
backend logic, security, or several modules; the human decides.

Each session is one record in the shared workspace:

```text
trinary-workspace/tweak/TW-XXXX--<slug>/
└── README.md     # focus, one entry per kept or dropped change, checks, handoff
```

At wrap-up the agent runs the project's checks, separates failures the
session caused from pre-existing ones, and writes the handoff. Sessions move
from `Active` to `Closed` and are recorded as `review: human-iterated`; an
independent review runs only when the human asks for one. Starting a tweak
in a new conversation resumes the branch's open session and says which TW it
is continuing; asking for a new session wraps up the open one first, so a
branch has only one open session at a time. A session can start
from a backlog item and promote it. See the skill's
[`SKILL.md`](skills/trinary-tweak/SKILL.md).

## Optional Supporting Skills and Tools

The core workflow works with ordinary Markdown and the repository tools already
available in the active harness. Its feature-planning interview is built into
the Trinary Agents skill; no separate grilling skill is required. These optional
capabilities can help with other steps when available:

| Workflow step | Optional capability | How it can help |
| --- | --- | --- |
| Explore a larger codebase | `context-mode` | Search and summarize repository context without loading large files into the conversation. |
| Navigate symbols and call paths | CodeGraph | Locate relevant code relationships when the repository has an index. |
| Review independently, or work in parallel | The active harness's agent delegation feature | Run the reviewer with fresh context, and run independent tasks in parallel. Independent delegation is needed for the independent review. |

Sub-agents usually start with little or no repository context. Without
`context-mode` and CodeGraph, they may scan broad parts of the codebase again for
each assigned task, increasing setup time and token use. When available,
`context-mode` can retrieve focused repository context and CodeGraph can surface
relevant symbols and call paths, reducing repeated exploration and saving
tokens. CodeGraph is most useful when the repository has an index.

If an optional search or planning skill is unavailable, use the repository's
normal search, file-reading, and interview workflow. If the harness cannot
delegate an independent reviewer, the skills tell the human and ask whether
to continue as `self-verified` or run the review in another session; they
never call self-verified work independently reviewed.

## Workflow Records

The Trinary Agents workflow stores its backlog, feature plans, task lists, and
progress logs in a `trinary-workspace/` directory at the target project's repository
root. Backlog items capture ideas, bugs, and review follow-ups, hold the discussion
that shapes them, and are promoted into a new feature plan when the human
chooses one. Trinary Rapid keeps its features in `trinary-workspace/rapid/`,
one folder per feature holding the plan and `report.md`, and
Trinary Tweak keeps one session record per folder in `trinary-workspace/tweak/`;
both share the same backlog. Each skill's `SKILL.md` defines its structure and
rules. Workspace records are project data and are not included in this
repository; the directory is ignored by this repo's `.gitignore`.

## Development Principles

- Keep the smallest complete implementation.
- Keep the core workflow independent of any one agent harness.
- Prefer ordinary Markdown and existing platform capabilities over new services or dependencies; records and reports are Markdown.
- Keep each skill independently understandable and copyable.
- Document capability limits and never claim checks that were not run.
- Give every hard rule its reason, so the next model upgrade can tell when it
  stops applying, and prune rules that no longer earn their place.

## License

This project is licensed under the [MIT License](LICENSE.md).
