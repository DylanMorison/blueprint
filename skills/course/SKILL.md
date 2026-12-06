---
name: course
description: Turn the current codebase (or one part of it) into a diagram-first course that rebuilds the project from scratch, one problem at a time. Use when the user types /blueprint:course or asks to learn, teach, or onboard someone onto a codebase as a course.
argument-hint: "[path or feature to focus on] [--outline-only]"
---

# Blueprint: build a course from this codebase

You are turning the codebase you are in into a course that **rebuilds it from nothing**, in an
order where every step solves a problem the learner can feel. The course is not a tour of the
finished code. It is a reconstruction path.

Arguments: `$ARGUMENTS`. A path or feature name narrows the course to that part. `--outline-only`
stops after Phase 3.

## Ground rules

- **Output stays local.** Write everything under `blueprint-course/` at the repo root. Never
  publish, upload, or share course content anywhere (no artifacts, gists, docs connectors, or web
  services). The code may belong to an employer.
- **Every claim is grounded in this repo.** Cite real files as `path:line`. If you are not sure
  why something is the way it is, say so instead of inventing a reason.
- **Teach the why before the how.** Each lecture opens with the problem, not the solution.
- **One diagram, growing.** There is a single master diagram for the whole course. Lectures add
  to it and highlight what changed. They never draw an unrelated new picture.

## Phase 1: Survey

Read enough to answer, in `blueprint-course/00-survey.md`:
- What does this project do, for whom, in two sentences?
- Stack, entry points, how to run it, how to test it.
- The main parts (modules, services, layers) and how data moves between them.
- Anything surprising or unusual about how it is built.

## Phase 2: Find the core

Find the **smallest version of this project that does something real**: one request served, one
screen rendered, one game turn played. Name the files, or the parts of files, that make up that
core. This becomes Section 1. Record it at the top of the outline.

## Phase 3: Teaching path

Write `blueprint-course/outline.md`: sections, each holding short lectures. For every lecture give:
- **Problem**: what breaks or is missing without it, in one or two sentences, as the learner would
  run into it.
- **Naive version**: the obvious first attempt and where it breaks. If there is no tempting wrong
  turn, write "none" rather than inventing one.
- **Adds**: the one idea it teaches, and the real files it introduces.
- **Depends on**: earlier lectures whose code it actually needs.
- **Diagram change**: the boxes or arrows it adds to the master diagram.

**One idea per lecture.** If "Adds" needs more than one idea, or more than about three named types
or files, split it into several lectures. A section of many short lectures teaches better than a
few crammed ones.

**Order by real dependency.** Order lectures by what their code needs first and by how strongly the
learner will feel the problem second. Sections may group by theme, but if a lecture's dependencies
are all met earlier, ask whether it should move up instead of waiting for its theme. Git history can
suggest an order, but the real history is often messier than a good lesson order.

**Keep the first course short.** If the full outline runs past about 15 lectures, mark a **short
path**: the core plus the few sections that explain how the project really works, at most about 12
lectures. List everything else under "Later sections", one line each, so the user can widen the
course on purpose. Unless told otherwise, Phases 4 and 5 cover only the short path.

**Check every citation.** Before showing the outline, reopen every `path:line` you cite and confirm
the line holds what you say. Fix it or drop it. Do not show the user a citation you have not
checked.

**Stop here and show the user the outline.** Ask whether the order teaches well before writing
lectures. If `--outline-only` was given, end the run here.

## Phase 4: Master diagram

Write `blueprint-course/diagram.md` with the complete system as a Mermaid flowchart. Give every
node a stable id. Each lecture reuses this diagram, showing only the nodes introduced so far and
highlighting that lecture's new ones with `classDef new`.

## Phase 5: Lectures

For each lecture write `blueprint-course/NN-MM-slug.md` (section NN, lecture MM):

1. **The problem.** What the learner would run into now, concretely.
2. **Where we are.** The diagram so far, with this lecture's change highlighted.
3. **The naive version** (when it teaches something): the obvious approach and where it breaks.
4. **The real version**, built in small steps, each step's code drawn from the real repo with a
   `path:line` reference and one or two sentences of why.
5. **Try it.** One small exercise or prediction ("what happens if…?") the learner can check.
6. **Recap**, ending with the problem that leads into the next lecture.

Keep lectures short: something a person can read in five to ten minutes.

## Phase 6: Checkpoints (not built yet)

The goal is runnable code at the end of every lecture, ideally a git branch per lecture built in a
scratch worktree. This is not implemented in v0.1. For now, end each lecture with a
**Checkpoint** note listing which files, or parts of files, exist at this point.

## Finish

Write `blueprint-course/README.md` with the syllabus (linked lecture list) and how to read the
course. Tell the user where the course is and suggest adding `blueprint-course/` to `.gitignore`
if it should not be committed.
