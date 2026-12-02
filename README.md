# Skills

Agent skills I use in my own work, one folder per skill.

The layout follows [mattpocock/skills](https://github.com/mattpocock/skills).

## Install

```bash
npx skills@latest add pid1x/skills --skill=<name>
```

## Layout

```text
skills/
├── engineering/     # daily code work
├── productivity/    # daily non-code workflow tools
├── misc/            # kept around but rarely used
├── in-progress/     # still being tried out
└── deprecated/      # no longer used
docs/
├── engineering/     # one page per engineering skill
└── productivity/    # one page per productivity skill
```

A skill lives at `skills/<bucket>/<skill-name>/SKILL.md`, with its reference files and scripts beside it. The rules for maintaining the repo are in [AGENTS.md](./AGENTS.md) (`CLAUDE.md` links there).

## Reference

The skills split on who can invoke them. **User-invoked** skills are reachable only when you type them. **Model-invoked** skills can be typed too, and the agent reaches for them on its own when the task fits.

### Engineering

Skills for daily code work.

**User-invoked**

None yet.

**Model-invoked**

- **[diagram](./skills/engineering/diagram/SKILL.md)**: Draw a diagram on tldraw.com through the tldraw MCP server and export it as a dark-mode picture for a PR, a ticket or a spec. [Docs](./docs/engineering/diagram.md)

### Productivity

Skills for daily non-code work.

**User-invoked**

None yet.

**Model-invoked**

None yet.
