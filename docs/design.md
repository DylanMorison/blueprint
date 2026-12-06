# Blueprint design

## Goal

Help a developer understand a codebase they did not write, including one that Claude Code wrote
for them, by teaching it the way a good project-based course does: rebuild it from nothing, one
felt problem at a time, with a diagram that grows alongside the code.

## Non-goals (for now)

- A tour or reference doc of the finished code. Plenty of tools do that.
- Video. Text with diagrams first; narration and video come later, if at all.
- Hosting or sharing. Output is local files.

## The method

1. **Start from the core.** The smallest version that does something real.
2. **Problem before solution.** Every lecture opens with what breaks or is missing.
3. **Naive first, when it teaches.** Show the obvious approach and where it fails.
4. **One growing diagram.** A single master diagram; each lecture reveals and highlights its part.
5. **Runnable at every step.** Each lecture ends at code that works.

## Pipeline

| Phase | Output | Notes |
|---|---|---|
| 1. Survey | `00-survey.md` | What it does, stack, entry points, main parts, data flow |
| 2. Core | top of `outline.md` | The smallest working slice; becomes Section 1 |
| 3. Teaching path | `outline.md` | Lectures with problem, adds, depends on, diagram change. **Human approves here.** |
| 4. Master diagram | `diagram.md` | Mermaid, stable node ids, `classDef new` for highlights |
| 5. Lectures | `NN-MM-slug.md` | Problem, where we are, naive, real (cited), try it, recap |
| 6. Checkpoints | git branches | Not built yet |

Each phase writes a file the next phase reads, so phases can later run as separate agents or move
into an Agent SDK app without changing their contracts.

## Open questions

1. **Is the teaching order good?** The biggest risk. A generated order may read like a reshuffled
   file listing. Only reading a real run will tell. Possible fixes: a separate critic pass on the
   outline, or generating two orders and comparing them.
2. **Runnable checkpoints.** How do we reduce the finished code to "what exists after lecture 3"?
   Options: carve it down in a scratch worktree per lecture, or write simplified stand-ins. Carving
   keeps the code real but is hard; stand-ins are easier but drift from the real code.
3. **Diagram format.** Mermaid is easy to write and renders in most viewers, but layouts get messy
   past about 25 nodes. Hand-placed SVG looks better but costs more per lecture.
4. **Big repos.** Courses need a scope. Probably always ask for, or suggest, a focus area when the
   repo is large.
5. **How to judge a course.** Readers' comprehension is the real measure. A cheap proxy: questions
   about the code that someone who read the course should be able to answer. `claude plugin eval`
   could run those.
6. **Narration.** A TTS-friendly variant of each lecture, like the `/textbook` skill's style.

## Roadmap

- **v0.1 (now):** scaffold. The skill describes all phases; checkpoints are notes only.
- **v0.2:** first prototype run, one section on one codebase. Judge the teaching order and revise
  the skill.
- **v0.3:** an outline critic pass, plus a course viewer (a single local HTML page rendering the
  lectures and diagram).
- **v0.4:** runnable checkpoints.
- **Later:** narration; possibly a standalone app.
