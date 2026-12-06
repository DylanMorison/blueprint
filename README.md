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

## Status

Early (v0.1). See [docs/design.md](docs/design.md) for the method, pipeline and roadmap.

## License

MIT. See [LICENSE](LICENSE).
