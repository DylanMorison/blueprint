# blueprint

A Claude Code plugin that turns any codebase into a diagram-first course that rebuilds the project
from scratch, one problem at a time.

## Install

From GitHub:

```
/plugin marketplace add DylanMorison/blueprint
/plugin install blueprint@blueprint
```

Or load a local copy for one session:

```bash
claude --plugin-dir /path/to/blueprint
```

## Use

In the repo you want to learn:

```
/blueprint:course
/blueprint:course src/billing
/blueprint:course --outline-only
```

The course is written to `blueprint-course/` in that repo. Nothing is uploaded or published.

## Using it on private code

blueprint adds no network calls or tools of its own. Your code goes only where Claude Code already
sends it. Still, on code you don't own:

1. **Run it only through a Claude account approved for that code.**
2. **Start with `--outline-only`.** Check that the teaching order makes sense before it writes
   lectures.
3. **Keep normal permission prompts on** (not auto-accept), so you approve each file it writes.
   It is told to write only inside `blueprint-course/`, but that is an instruction, not a hard
   limit.
4. **Add `blueprint-course/` to `.gitignore`.** Lectures quote real code, so treat the course as
   being as confidential as the code itself.
5. **Update on purpose.** Look at what changed in this repo, then run
   `/plugin update blueprint@blueprint` and restart Claude Code.

## Status

Early (v0.1). See [docs/design.md](docs/design.md) for the method, pipeline and roadmap.

## License

MIT. See [LICENSE](LICENSE).
