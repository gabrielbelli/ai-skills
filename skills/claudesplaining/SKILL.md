---
name: claudesplaining
description: Use when the user wants something explained properly and kept in the vault - an architecture decision, a plan you just produced, a git merge or diff, an incident, an error, a design trade-off. Triggers include "claudesplain this", "explain this decision", "write this up", "document this plan", "what does this merge actually do", or any request to turn work-in-progress into a reference note. Produces one dense, scannable Obsidian note. Do not use for quick inline answers the user did not ask to keep.
---

# Claudesplaining

Turn a subject into **one dense reference note** in the Obsidian vault: everything the reader needs, arranged so they can eye-scan it in under a minute and then drop into only the parts they choose.

> **Note on Obsidian.** I use this with [Obsidian](https://obsidian.md), so the skill routes its
> output into my vault. The vault is not the point — the *note format* is, and that part is
> storage-agnostic. If you keep notes somewhere else, drop the `obsidian` dependency and the
> folder routing in Step 1, and have the model write the note wherever you want: a plain
> Markdown file, a wiki page, a PR description, a Confluence page. Step 2 onwards is unchanged.

This extends the `obsidian` skill. Use the `obsidian` CLI for all vault reads and writes, and follow its folder taxonomy and filename conventions. Read that skill first if you have not already.

There is also a shell command, `claudesplaining`, for one-shot use from the terminal or Stream Deck. It shares this format but has no vault routing and no forms. This skill is the richer path: it can read the repo, the diff, the plan and the existing notes before writing.

## Step 1: classify the subject

This decides the folder and whether a form is required.

| Subject | Type | Folder | Form |
|---|---|---|---|
| A plan awaiting go-ahead | plan | `Plans/` | **required** |
| A choice between options, not yet made | decision | `Plans/` | **required** |
| An architecture decision | decision | `Plans/` | **required** |
| A git merge, diff or PR | decision | `Plans/` | **required** |
| A decision already made, being recorded | decision-record | `Plans/` | required, pre-ticked |
| A mechanism or concept with nothing to approve | explainer | `claudesplaining/` | none |
| An incident, error or failure | explainer | `claudesplaining/` | none |
| A retrospective on finished work | lesson | `Lessons Learned/` | none |

**Default to `Plans/`.** Anything with a call to make is a plan or a decision, and architecture and merges nearly always are. `claudesplaining/` is only for notes where there is genuinely nothing to approve: how a thing works, what an error meant, what a concept is.

If the subject is genuinely both (a decision that also needs a lot of background), it is still a decision. File it in `Plans/` and put the background in the foldable Detail callouts.

Confirm the folder with `obsidian folders` before writing. If nothing fits, ask rather than inventing a folder.

## Step 2: gather before writing

Never write from the prompt alone when more is available:

- **A merge or diff:** read the actual diff, the touched files, and the commit messages. Name real files, functions and line counts.
- **A plan:** read the code it would change, so the steps and risks are concrete.
- **An incident:** read the logs, the unit files, the config. Quote the real error string.
- **Anything:** `obsidian search query="..."` for existing notes on the subject, and link them with `[[wikilinks]]` rather than repeating them.

## Step 3: write the note

### Density rules, all binding

- No paragraph longer than **2 sentences**.
- No section longer than **12 lines** before the next header.
- Never restate anything. Say it once, where it belongs.
- Cut every sentence carrying no information. No framing, no "it is important to note".
- Prose is the **last resort**, after tables, lists and diagrams have failed.
- Target **100 to 150 lines**. Longer means you are explaining instead of mapping.
- No emoji. Never use the character `—`.

### Structure, in this order

1. `# Title` on the first line, matching the filename. Short, specific, no trailing punctuation.
2. One **bold sentence** answering the whole thing. If the reader stops here, they have the gist.
3. `## In 30 seconds` - 3 to 5 one-line bullets carrying the entire substance.
4. **The form**, if the type requires one. It goes here, high, not at the bottom. See below.
5. `## Vocabulary` - table of every term the subject assumes: `Term | What it is | Why it matters`. This retires the jargon so nothing below has to stop and define anything.
6. `## How it works` - one `mermaid` block, then one-line numbered steps. Use `flowchart TD` or `sequenceDiagram`; keep node labels short and quote any label containing punctuation.
7. `## Detail` - the deep material, each topic in its own **foldable** callout so it stays collapsed until wanted. Three to six of them. Worked examples, real commands, edge cases and derivations live here.
8. `## Trade-offs` - table comparing the options, one row each, then a single bold line naming the recommendation.
9. `## Gotchas` - table: `Trap | Why it happens | Avoid it`.
10. `## Next` - one concrete action, one line.

The foldable callout syntax is a `-` after the type. Without it the callout renders expanded and the whole design fails:

```markdown
> [!info]- Anatomy of a hand-written mount unit
> The detail, still in short paragraphs, tables or code.
```

### Frontmatter

Explainers and lessons:

```yaml
---
created: 2026-08-11
type: explainer
---
```

Plans and decisions add the tracking fields:

```yaml
---
created: 2026-08-11
type: decision          # or plan, decision-record
status: awaiting-approval
---
```

Set `status: approved` or `status: rejected` only when the user says so, never pre-emptively.

## The form (plans and decisions only)

Tickable options, each with its own comment line, followed by a free comments block. Checkboxes surface in `obsidian tasks todo`, so an un-approved plan stays visible across the vault.

```markdown
## Decision form

- [ ] **Approve** - systemd dependency *(recommended)*
    - comment:
- [ ] **Approve** - udev rule instead
    - comment:
- [ ] **Reject** - keep the retry wrapper
    - comment:
- [ ] **Needs more info** - see Open questions below
    - comment:

## Comments

>

## Open questions

| Question | Why it blocks | Who answers |
|---|---|---|
```

Rules for the form:

- One row per **real** option. Never pad with a straw man.
- Match the options to the subject. An architecture decision offers the candidate designs. A merge offers **Merge**, **Request changes** (say which), and **Do not merge** (say why).
- Mark exactly one `*(recommended)*`, and make sure the `## Trade-offs` table justifies it.
- Always include a **Reject** option and a **Needs more info** option.
- For a `plan`, add a second block of tickable steps under `## Steps`, one line each, so the user can tick progress as work lands.
- For a `decision-record`, pre-tick the chosen option and fill its comment with the reason.
- Leave every `comment:` empty. It is the user's space.
- Read the `## Comments` block and any filled `comment:` lines on a later pass, and treat what is there as instructions.

## Step 4: file it

Match the filename style already used in the target folder. List a few first:

```bash
obsidian files folder="Plans"
```

`Plans/` and `Lessons Learned/` use Title Case with spaces. `claudesplaining/` uses lowercase-with-hyphens. The H1 must match the filename without the extension.

Write with the CLI, then tell the user the path and, for plans and decisions, that it is **awaiting their tick**:

```bash
obsidian create path="Plans/Move NVMe-oF Off The Retry Wrapper.md" content="..."
```

If the Obsidian app is closed the CLI will fail. Fall back to Write at the path from `obsidian vault info=path`.

## Quality bar

Before returning, check:

1. Could the reader **scan the whole note in under a minute** with the callouts collapsed?
2. Is every term in `## Vocabulary`, so nothing below stops to define anything?
3. Does the mermaid diagram show something the prose does not?
4. Is there **any** paragraph over 2 sentences? Cut it into a table or bullets.
5. If it is a plan or decision, is the form near the top, with a real Reject option?
