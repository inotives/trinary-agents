# Project guidance

## About this project

`trinary-agents` is a focused collection of skills for delivering feature work
with agents through human-approved plans, checks fixed at the plan commit,
dependency-aware tasks, one independent review of the finished work, and a
durable Markdown record. The core workflow is designed
to work across agent harnesses such as Codex, Claude, Pi, and OpenCode. Keep its
instructions independent of any one vendor, CLI, or runtime.

The skills are:

- [`skills/trinary-agents/SKILL.md`](skills/trinary-agents/SKILL.md): the core
  workflow for multi-task features: one plan approval, a verify command fixed
  at the plan commit, the main agent building with subagents when useful, one
  feature review plus per-task review for risky tasks, and a progress log. Its
  templates and reviewer brief are in `skills/trinary-agents/references/`; it
  has no scripts or tests.
- [`skills/trinary-rapid/SKILL.md`](skills/trinary-rapid/SKILL.md): a
  lightweight companion for small features with one plan approval, a fixed
  verify command, an independent review for code changes, a Markdown report,
  and human acceptance. Its templates and reviewer brief are in
  `skills/trinary-rapid/references/`; it has no scripts or tests.
- [`skills/trinary-tweak/SKILL.md`](skills/trinary-tweak/SKILL.md): an
  interactive companion for small, ad hoc changes such as UI polish: the human
  iterates with the agent change by change, with no plan or per-change review,
  and the session ends with a record and handoff. Its session and backlog
  item templates are in `skills/trinary-tweak/references/`; it has no scripts
  or tests.
- [`skills/trinary-workspace-backup/SKILL.md`](skills/trinary-workspace-backup/SKILL.md):
  backs up and restores `trinary-workspace/` through a connected Google Drive
  integration.

The README describes the project layout and principles, and
[`docs/skill-releases.md`](docs/skill-releases.md) the release process.

## Working in this repository

- Read the relevant skill and supporting files before changing them.
- When changing a skill, increment its `VERSION` using SemVer. Pull requests
  that change skill files must include that bump; GitHub enforces this with
  the `validate-version-bumps` status check. Describe user-facing changes
  under a matching `## <version>` heading in the skill's `CHANGELOG.md`; that
  section becomes the release notes.
- Keep each skill self-contained, easy to copy, and clear about its trigger,
  workflow, requirements, and limitations.
- When adding a skill, also add it to the publish matrix in
  `.github/workflows/publish-skills.yml`, the `SKILLS` tuple in
  `.github/scripts/validate_skill_versions.py`, `docs/skill-releases.md`, and
  the README skills table and install examples.
- If a skill has tests, keep them in `skills/<skill>/tests/` and run them with
  `python3 -m unittest discover -s skills/<skill>/tests`; the `test-skills`
  check runs every such folder.
- Workflow records and reports are Markdown. Do not add generated HTML
  dashboards or reports.
- Keep `trinary-rapid` statuses and conventions aligned with
  `trinary-agents`; change both deliberately when one changes.
- Prefer ordinary Markdown and existing platform capabilities. Do not add a
  harness-specific dependency to the core workflow; document optional adapters
  separately.
- Workflow changes must keep an independent reviewer, with fresh context, for
  finished code changes and for the tasks a plan marks as risky, and must keep
  checks fixed at the plan commit. A plan may choose `self-verified` only for
  docs, copy, or configuration with no behavior change, with its reason. Never
  claim independent review when the same agent did the implementation: the
  review stamp is how the human sizes their own review.
- Give every hard rule in a skill its reason in one clause, so a later model
  can tell when it stops applying.
- Update affected documentation and focused checks when behavior changes. Run
  only checks relevant to the change, and report exactly what ran.
- Keep changes scoped to the request. Do not commit, push, or publish unless
  explicitly asked.
