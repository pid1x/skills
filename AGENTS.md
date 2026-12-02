Skills are organized into bucket folders under `skills/`:

- `engineering/`: daily code work
- `productivity/`: daily non-code workflow tools
- `misc/`: kept around but rarely used, not promoted
- `in-progress/`: still being tried out
- `deprecated/`: no longer used

A skill lives at `skills/<bucket>/<skill-name>/SKILL.md`. Its reference files and scripts sit in the same folder and are linked from `SKILL.md` with a note on when to read them.

Every skill in `engineering/` or `productivity/` (the **promoted** buckets) has an entry in the top-level `README.md`, with the skill name linked to its `SKILL.md`. Skills in `misc/`, `in-progress/` and `deprecated/` do not appear there.

Each bucket folder has a `README.md` that lists every skill in the bucket with a one-line description, the skill name linked to its `SKILL.md`. The promoted buckets' `README.md`s and the top-level `README.md` group entries into **User-invoked** and **Model-invoked**; the other buckets use a flat list.

Skills in the promoted buckets also have a human-facing docs page at `docs/<bucket>/<skill-name>.md`, without an H1. A page carries **What it does**, **When to reach for it**, **Common questions**, **It's working if** and **Where it fits**, plus **Prerequisites** when the skill needs something in place. Create or re-sync the page when you add, rename or change the behaviour of a promoted skill.

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true`, and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`) or model-invoked. Every skill carries an `agents/openai.yaml` beside its `SKILL.md` with `interface.display_name` and `interface.short_description`.

When you add, rename, move or change a skill, update every list, link and docs page it appears in.

Before you write or edit a `SKILL.md`, its reference files or this file, read the `writing-for-agents` skill (`~/Workspace/xentral/.claude/skills/writing-for-agents/SKILL.md`, plus `SKILL-MECHANICS.md` for a skill) and apply it.

Write prose without em-dashes: use a comma, colon, period or parentheses, whichever the sentence wants.
