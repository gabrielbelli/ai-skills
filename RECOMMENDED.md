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

## attention-span

**By** [Alex Greenshpun](https://github.com/alexgreensh) ·
[`alexgreensh/attention-span`](https://github.com/alexgreensh/attention-span)

Output styles rather than skills, so they change how Claude talks to you and
leave how it codes alone. The flagship, `Attention-kind`, puts the answer in
the first line, marks each point with `→` and bolds the words you need, so
reading only the bold still gives you the whole answer. `Spartan` is the same
shape with the warmth removed. `Rundown` is a TL;DR plus a status checklist,
for standups and progress updates.

What sets it apart is the benchmark. Twelve coding tasks with hidden test
suites pass at the same rate with the style on and off, and output comes out
about 43% shorter. No LLM judge is involved, and the harness is in the repo.

Overlaps `i-have-adhd` above. That one is a skill kept on by hooks; this is a
native output style picked in `/config`. Running both stacks two rulesets on
every reply, so pick one as the default.

```bash
/plugin marketplace add alexgreensh/attention-span
/plugin install attention-span
```

Then choose a style under `/config` → *Output style*. The plugin also adds
`/attention-kind`, `/spartan`, `/rundown` and `/tldr` as user-invoked skills
that cost no context until called. AGPL-3.0.

## no-slop

**By** [Sascha Becker](https://github.com/saschb2b) ·
[`saschb2b/skills`](https://github.com/saschb2b/skills/blob/main/skills/productivity/no-slop/SKILL.md)
· [the post behind it](https://www.saschb2b.com/blog/aircraft-manual-anti-slop)

The same job as `unslop`, done from an established standard rather than a
list of banned words. It runs ASD-STE100 Simplified Technical English, the
controlled language the aerospace industry standardised in 1986 so that
maintenance manuals survived a non-native reader, plus the mechanics it
adopts from the Microsoft Writing Style Guide. The author measured both
approaches: a banned-word list cut slop by 3%, this system by 74%.

Where it earns its keep is the order of work. It goes top down — restructure
the document, then the paragraphs, then the sentences, then the word-level
tells — on the argument that polishing sentences inside a structure that is
itself slop is wasted effort. It also ships `slop-lint.mjs`, a read-only Node
linter that scores violations per 100 words, so a rewrite can be measured
against the draft it replaced rather than argued about.

Overlaps `unslop` heavily. Keeping both means two sets of rules firing on the
same writing task, and they disagree on contractions and em dashes. `unslop`
still covers putting voice back in, which this one leaves alone.

```bash
npx skills@latest add saschb2b/skills --skill no-slop
```

The wider repo carries twenty-odd others, `comment-stinky` and `test-stinky`
among them.

## apple-design

**By** [Emil Kowalski](https://github.com/emilkowalski) ·
[`emilkowalski/skills`](https://github.com/emilkowalski/skills/blob/main/skills/apple-design/SKILL.md)

Apple's interface and motion thinking translated to the web platform, drawn
mainly from *Designing Fluid Interfaces* (WWDC 2018). Springs rather than
duration-and-easing, gestures that stay interruptible mid-flight, momentum
that respects where a finger actually left the screen, and the material and
typography rules underneath. It is specific about values, which is the part
an agent otherwise guesses.

Worth having because agents have no taste in motion by default. They reach
for `ease-in` on an enter animation, or a solid border where a semi-
transparent shadow belongs, and the errors compound quietly across an
interface.

```bash
npx skills@latest add emilkowalski/skills
```

That installs the set. It is mostly motion craft: `animate` for building one
from scratch, `review-animations` for judging one, `animation-vocabulary` for
naming the effect you can only describe.
