# blueprint

A Claude Code plugin that turns any codebase into a diagram-first course that **rebuilds the
project from scratch**, one problem at a time. Run it in a repo as `/blueprint:course`.

The teaching method: start from the smallest working core, open every lecture with the problem
before the solution, show the naive version and where it breaks, keep one master diagram that grows
lecture by lecture, and end each lecture at runnable code.

## Decisions (2026-12-05)

- **Form: a Claude Code plugin**, built here and installed elsewhere from its git repo. It may move
  into a standalone Agent SDK app later, so keep the pipeline phases cleanly separable.
- **Name: `blueprint`.** Command: `/blueprint:course`.
- **Generic method, no branding.** The method is inspired by diagram-first video courses, but
  nothing in the plugin or its output names or imitates a specific instructor or course brand.
- **Output is local files only** (`blueprint-course/` in the target repo). The plugin never
  publishes or uploads course content, because it will run on employer code.

## Personal vs. work boundary

This repo is public. Dylan also uses the plugin at work, on a separate computer, but it is built
here, on a personal machine.
- Nothing from any employer goes in this repo: no code, names, conventions, examples, or course
  output. Work-specific guidance belongs in the work repo's own `CLAUDE.md`.
- Test here only on Dylan's own projects and open-source repos.
- At work it runs only through the employer's approved Claude setup, never a personal account.

## Layout

- `.claude-plugin/plugin.json`: plugin manifest. Bump `version` on each release.
- `.claude-plugin/marketplace.json`: lets this repo be added as its own marketplace.
- `skills/course/SKILL.md`: the `/blueprint:course` pipeline.
- `docs/design.md`: the pipeline design, open questions, and roadmap.

## Working on it

- Load the local copy without installing: `claude --plugin-dir ~/projects/blueprint`
- Validate manifests and skills: `claude plugin validate ~/projects/blueprint`
- When the skill's behavior changes, test it on a real repo and read the output; the quality of
  the teaching order is the thing to judge, and only reading it shows that.

## Status

v0.1.1: survey, core, outline (with a stop for approval), master diagram, and lectures are written
as instructions. Runnable checkpoints are not built. MIT licensed.

Prototype runs (2026-12-06, outline-only, on a copy of StoicPower): v0.1.0 produced a 36-lecture
outline with crammed lectures, no planned naive versions and unchecked citations. v0.1.1 added one
idea per lecture, a naive-version line, a short path of at most about 12 lectures, dependency-first
ordering and a citation check; the rerun gave a 12-lecture short path, and 10 of 10 spot-checked
citations were right. Known gap: in a sandboxed run the citation check falls back to checking by
hand; a small bundled script that prints each cited line would make it mechanical. Published at
github.com/DylanMorison/blueprint (public) and installed from there on the work computer. The first
real runs will happen at work: bring back only general lessons about the method (what the outline
got wrong, what read badly), never work code or course text.
