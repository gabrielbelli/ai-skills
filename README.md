# ai-skills

Agent skills I actually use, plus a short list of ones by other people that I
recommend. Written for [Claude Code](https://claude.ai/code), but a skill is
just a Markdown file with YAML frontmatter, so most agents that read `SKILL.md`
can use them.

## What's here

| Skill | What it does |
|---|---|
| [`kiss`](skills/kiss/SKILL.md) | Adversarial simplification pass over a repo, an architecture, or a piece of writing. Biased towards deletion. Fixes the obvious things itself and only escalates what needs a human opinion. |
| [`claudesplaining`](skills/claudesplaining/SKILL.md) | Turns work-in-progress — a plan, a diff, an incident, an error — into one dense reference note you can eye-scan in under a minute. |
| [`linear-views`](skills/linear-views/SKILL.md) | Drives Linear's custom views from the GraphQL API — issue and project views, pinned into sidebar folders, with subscriptions that ping you when something lands in one. Introspects and dry-runs against the live workspace instead of guessing the schema. |
| [`baby-steps`](skills/baby-steps/SKILL.md) | Stops the agent from handing you nine commands when step 1 might fail. One step at a time, ready to paste into plain `sh` or csh, with every GUI click named, written for someone busy doing something else. An opt-in mode asks how far it may go (values, secrets, production), then does every step its tools allow and hands you the rest, each secret with a command to fetch it. |
| [`clip`](skills/clip/SKILL.md) | Drives Clip, a zero-knowledge clipboard and file drop, from the terminal: sending and reading links, sharing Obsidian notes, and getting command output back from machines the agent cannot reach. A person runs every remote command, and the output comes back sealed and is read as untrusted data. |

`linear-views` needs a `LINEAR_API_KEY` in the environment. It covers issue views,
project views, pinning to the sidebar, sidebar folders and view subscriptions —
the whole surface, none of which Linear's MCP server exposes.

`claudesplaining` writes into an Obsidian vault because that is where my notes
live. The note format is the useful part and it is not tied to Obsidian; the
skill has a note at the top explaining what to drop if you keep notes elsewhere.

See [RECOMMENDED.md](RECOMMENDED.md) for skills by other people that I keep
installed.

## Install

Copy the folder you want into your skills directory.

```bash
git clone https://github.com/gabrielbelli/ai-skills.git
cp -r ai-skills/skills/kiss ~/.claude/skills/
```

Per-project instead of globally: use `.claude/skills/` inside the project.
Restart the agent afterwards — skills are scanned at startup.

For other agents, the equivalent paths are usually `.cursor/skills/`,
`.agents/skills/`, or whatever that tool documents. The `SKILL.md` file is the
same either way.

## Writing your own

Frontmatter needs `name` and `description`. The description is the whole
trigger mechanism — the agent reads it to decide whether to load the skill, so
write it as a list of situations and phrases the user might actually say, not
as a summary of what the skill contains.

```yaml
---
name: my-skill
description: Use when ... Triggers include "...", "...".
---
```

## Licence

BSD 2-Clause. See [LICENSE](LICENSE).

Skills listed in `RECOMMENDED.md` are other people's work under their own
licences — that file links out, it does not vendor them.
