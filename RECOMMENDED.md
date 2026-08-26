# Recommended skills by other people

Not my work, not vendored here. These are skills I keep installed and would
point someone at. Each is under its own licence — follow the link and check.

## unslop

**By** [`cursor/plugins`](https://github.com/cursor/plugins) ·
[SKILL.md](https://github.com/cursor/plugins/blob/main/pstack/skills/unslop/SKILL.md)

Strips the tells that make text read as machine-written: the rule-of-three
lists, the "it's not just X, it's Y" construction, the hedging, the closing
paragraph that summarises what you just read. Then it puts voice back in,
which is the half most tools skip — writing with the AI patterns removed and
nothing added is just as recognisable, only flatter.

Its description ends with "Must always apply", so once installed it fires on
essentially any writing task rather than waiting to be called. Narrow the
description line if you want it on demand only.

```bash
mkdir -p ~/.claude/skills/unslop
curl -sSL https://raw.githubusercontent.com/cursor/plugins/main/pstack/skills/unslop/SKILL.md \
  -o ~/.claude/skills/unslop/SKILL.md
```

## i-have-adhd

**By** [ayghri](https://github.com/ayghri) ·
[`ayghri/i-have-adhd`](https://github.com/ayghri/i-have-adhd)

Reshapes agent output for a reader with a small working-memory budget: lead
with the next action instead of the preamble, number anything multi-step,
restate where you are every turn, no closing pleasantries. The framing I like
is that it treats "knowing the answer" and "doing the answer" as separate
problems and optimises for the second one.

Useful well beyond an ADHD diagnosis — it is a good default for any output you
are going to skim rather than read.

Ships as a plugin rather than a bare skill, so it comes with hooks that can
keep it on for every session instead of only when triggered.

```bash
/plugin marketplace add ayghri/i-have-adhd
/plugin install i-have-adhd
```

The always-on mode is opt-in during install and is toggled per session with
`stop adhd mode`.
