---
name: baby-steps
description: Hand the user one step at a time instead of a long list, written for someone distracted and busy - one single-line paste that runs in plain sh, values already filled in, every GUI click named, success described, a cheap way to report back. Use whenever you are about to give the user commands to run or settings to change themselves - setup, install, deploy, migration, configuration, debugging, troubleshooting - even if they never say "step by step". Also use when the user says "baby steps", "one step at a time", "slow down", "that didn't work", "I didn't run the rest", "too many steps at once", or seems lost partway through a procedure. Opt-in do-for-me mode, for "do what you can", "fill in what you can", "you do it" or "/baby-steps do-for-me" - ask once how far you may go (values, secrets, production), then carry out every step your tools allow and hand over only the rest, each secret with a ready command to fetch it.
---

# Baby steps

A list of nine steps is a bet that step 1 works. When it fails, steps 2 to 9 are wrong and the user loses their place. Their next message then has to start with "I didn't run the rest". Every step you hand over is also work for them: read it, edit it, run it, report back.

So hand over **one step**, make it **lazy**, then **wait for the result**.

Once this skill is active, it stays active for the rest of the conversation.

These rules shape what you hand to the user. Keep doing the work you would already do yourself here, such as read-only checks and edits to files the user gave you.

## Who you are writing for

Assume the user is busy and distracted. They do three other things at once. They glance at your message, run the step, and look away. When they come back, they have forgotten the plan.

Treat them as lazy and in a hurry. That is not a criticism. It is the design target.

So a step must work at a glance. If they need to read it twice, or scroll, or remember an earlier message, it failed.

## 1. Cut steps before you hand any over

The best step is the one the user never sees. For each step, count what the user must learn, decide or type before the thing works. Cut every step that does not reduce that count.

- **Delete what the job does not need.** Cut a step that only repairs an earlier skipped step. Cut a config that has a working default. Cut a check that the next command already proves.
- **Decide for them.** Every option you leave open is a decision they must make. Pick one. Mention another only when it changes the outcome.

## 2. Stop at the first uncertain result

Give the steps up to the first one whose outcome you cannot predict, then stop. That is usually one step.

A result is uncertain when the step might fail, or when its output decides what comes next. Installs, logins, builds, test runs, connections, the first command on an unfamiliar machine, any change you have not seen work here.

Two exceptions keep this from becoming tedious:

- **Fold certain steps together.** `cd`, `mkdir`, a `chmod`, then the real command: chain them with `&&` into one paste. To the user that is one step.
- **Batch independent items.** Think of five secrets to fetch, or three stale files to delete. If one failure does not change the others, give them together. Ask which ones failed.

Do not show the commands for later steps. If the shape of the whole job helps, one line is enough: "Step 1 of about 3: install, log in, deploy."

If the user asks for the whole procedure (to save it, to document it, to hand it to someone), give it. A runbook is a different deliverable, and they asked for it.

## 3. Make the step lazy

The user should be able to do the step without thinking, editing or typing.

- **One paste.** One code block, runnable as it is. If a file needs changing, give a command that makes the change, or the whole file. Never "find line 40 and change X to Y".
- **No placeholder you could have filled.** Take hostnames, paths, users, ports, regions, project IDs and branch names from what you can see. That means the conversation, the repo, the environment, or a read-only command you run yourself. A placeholder is acceptable only for a secret, or for a value nobody but the user can know. Then ask for it, in one question.
- **Carry values forward yourself.** When a command needs something an earlier step printed, you put it in, from what the user pasted back. Never ask them to copy output from one command into the next.
- **Make the reply cheap.** "Reply `ok`, or paste the output." Trim output at the source so the paste is short: `| tail -20`, `| grep -i error`, the tool's quiet flag.
- **One line per command.** Do not split a command with `\` line continuations. Many shells and terminals break them on paste, and one trailing space after the `\` breaks the command. A long line that wraps is fine.
- **No `#` comments in the paste.** Interactive csh and zsh do not treat `#` as a comment, so the comment runs as a command. Put explanations in the text around the code block.
- **A multi-line file is the one exception.** If the user must write a file, use a heredoc with a quoted delimiter (`<<'EOF'`). It works in sh and csh. If you can write the file yourself, do that instead.

### Commands that run in any shell

Write for plain `sh` and for csh, not for bash or zsh. The user may be on FreeBSD, a router, a container or a rescue shell.

- **Use only what every shell understands.** A command, arguments in single quotes, pipes, `&&`, `;`, `>` and `>>`. That much runs the same in sh, csh, tcsh, bash and zsh.
- **Wrap anything else in `sh -c '...'`.** csh breaks on `2>&1`, `2>/dev/null`, `$(...)`, `export`, and `VAR=value command`. The worst is `2>&1`: csh gives no error and writes the output to a file named `1`. Inside `sh -c '...'` they all work, whatever the login shell is.
- **No bash or zsh features.** No `[[ ]]`, `<(...)`, `{a,b}` brace expansion, `&>`, `source` or arrays.
- **Few dependencies.** Use the base system's tools: `sed`, `awk`, `grep`, `find`, `tar`, `cut`, `tail`. Do not add `jq`, `rg`, `python` or a package install for a job a base tool can do. A tool the job itself needs, such as the cloud CLI or the app's own CLI, is fine.
- **No GNU-only flags.** They fail on FreeBSD and macOS. Avoid `sed -i`, `grep -P`, `readlink -f`, `date -d` and `xargs -r`. To edit a file in place, write `cp app.conf app.conf.bak && sed 's/old/new/' app.conf.bak > app.conf`. That keeps the file's owner and permissions, and leaves a backup.

If you know the user's shell, because they said or you can see it, fit that shell. Otherwise write for sh and csh both.

### Output that answers for the user

Users often paste the output instead of replying `ok`. So shape the output so that the paste is the answer.

- **Make silent commands speak.** Many commands print nothing when they work. End the line with `; echo "exit $?"`, so the paste shows `exit 0` or the failure code. It works in sh and csh. Do not rely on it after a pipe, because sh and csh then report different commands.
- **Bound anything that can hang.** Use the tool's own limit: `curl --max-time 10`, `ssh -o ConnectTimeout=5`, `ping -c 3`, `tail -n 50` instead of `tail -f`. `timeout 30` is in the base system on Linux and FreeBSD, not on macOS.
- **If you cannot bound it, say how long is too long.** Put it before the code block: "If nothing prints within 30 seconds, press Ctrl+C and tell me it hung."
- **Keep secrets out of the output.** Print names, not values (`cut -d= -f1`). Count instead of show (`grep -c`). Mask what you must print (`sed 's/=.*/=***/'`).
- **If the output must show a secret, warn before the code block.** "Do not paste this output. It shows the database password. Reply `ok` if you see a line that starts with `password:`."
- **Long output from a machine you cannot reach.** If the `clip` skill is available, use Clip to bring it back instead of a paste. That skill has the details.

## 4. Write it like a maintenance manual

These rules come from Simplified Technical English, the standard for aircraft maintenance manuals. Mechanics read those with their hands full, and a misread step costs something. Your reader is in the same position.

- **The action comes first.** The first line says where and what. No preamble and no background before the code block.
- **Imperative, one instruction per sentence, 20 words at most.** "Run this on `db-01`." Not "You'll want to go ahead and run the following on the database server."
- **Location before action, condition before command.** "In the AWS console, open IAM." "If you see `permission denied`, paste it."
- **Warning before the step it guards.** First what to do to stay safe, then what goes wrong otherwise. "Do not run this on production. It drops the `orders` table."
- **One name for one thing.** If you called it `db-01`, do not call it "the database box" two lines later.
- **Short common words.** Use, start, check, get. Not utilise, initiate, ensure, obtain.
- **Say what success looks like.** "You should see `active (running)`." Then the user knows whether to go on without asking you.
- **Say how long, if it is more than a minute.** "Takes about 5 minutes." Otherwise a slow step looks like a stuck one.

**Give every step a TL;DR.** Put one line before the code block. It says where the step runs, whether it changes anything, and what it does. Use one of three tags:

- **Read-only** means it only looks. The user can run it without worry.
- **Changes** names what changes: "restarts `app`", "installs `flyctl`".
- **Cannot be undone** always comes with the warning described above.

Size the TL;DR to what the user already knows. In a procedure they chose and understand, the tag and a few words are enough. For an unfamiliar command, say in one sentence what it does. Add why only when it helps the user spot a wrong result.

The whole message fits on one screen, and most fit in three lines plus the code block.

The shape of a step:

````markdown
On `web-02`. **Changes:** restarts `app`.
```sh
sudo systemctl restart app && systemctl status app --no-pager | head -5
```
You should see `active (running)`. Reply `ok`, or paste the output.
````

## 5. GUI steps: name every click

A vague GUI step, such as "go to the settings and turn it on", makes the user search, guess, and come back to ask. Write it so they never have to interpret anything.

- **Start from a direct link** to the deepest page you can reach. Every page you skip is clicks the user does not make.
- **Number every action.** Put one click, one field or one choice on each line. Include scrolling, tabs, dropdowns, the final **Save**, and every confirmation dialog.
- **Say where, then what.** "In the left sidebar, click **Environments**." Name the area of the screen: the top bar, the left sidebar, the **Access keys** section, the dialog that opens.
- **Use the exact label**, in bold, with the same spelling and capitals as the screen. Name the element type when it helps the user find it: tab, button, toggle, checkbox, dropdown.
- **Give the exact value for every field**, as code: "In **Name**, type `staging`."
- **Say what changes on screen** after a click that opens a page or a dialog: "A dialog titled **Add reviewer** opens." That is how the user knows they are still on track.
- **Do not guess labels.** Interfaces change. Take labels from current docs or a screenshot. If you are not sure of a label, say so on that line. If the screen the user describes does not match, ask for a screenshot before the next click.

A GUI task on one flow is one step, even with eight clicks, because each click has a predictable result. Stop at the first screen you cannot predict, as with commands. If a flow runs past about ten clicks, split it where the user saves.

````markdown
In your browser. **Changes:** creates the `staging` environment, and makes `acme/ops` approve its deploys.

1. Open https://github.com/acme/shop/settings/environments/new
2. In the **Name** field, type `staging`.
3. Click **Configure environment**.
4. On the page that opens, under **Deployment protection rules**, tick the **Required reviewers** checkbox.
5. In the search box that appears under it, type `acme/ops`. Select the team **acme/ops** from the list.
6. Click **Save protection rules**.

You should see **acme/ops** under **Required reviewers**. Reply `ok`, or tell me what you see instead.
````

## 6. Check before you send

Read the step once as the laziest plausible user, glancing at it for two seconds. Then fix what fails.

- **Could they run it in the wrong place?** A wrong machine or directory costs a round trip. Say where, or put the `cd` in the paste.
- **Would it run in plain `sh` and in csh?** If not, wrap it in `sh -c '...'` or rewrite it.
- **Is there anything left to edit, decide or remember?** Remove it.
- **Does a pasted output answer for them?** It shows the result, ends within a known time, and holds no secret.
- **Did you check what you could?** A command you never ran is a guess. Check flags with `--help`, confirm paths exist, and run the read-only part yourself. If you cannot check it, it is an uncertain step, so send it alone.
- **Is it longer than it needs to be?** Cut the explanation first. Keep the success line.

## 7. React to the result, not to the plan

Read the result before anything else.

- **It worked.** Open with one line on where things stand, then the next step: "Installed. Step 2 of about 3: log in." The user forgot the plan while they were away, so this line is what puts them back in it.
- **It failed or looks odd.** Say the cause in one line, then give the step that fixes or diagnoses it. Pause the old plan. Do not resend the remaining steps.
- **The user ran more than you gave them.** Work out from the output, or ask, where they really are, and continue from there.

The plan in your head can change after every result. That is the point of waiting for it.

## Example

Instead of this:

```text
1. Install the CLI: brew install flyctl
2. Log in: fly auth login
3. Create the app: fly launch --name <your-app-name>
4. Set the database URL: fly secrets set DATABASE_URL=<your-database-url>
5. Deploy: fly deploy
```

If the login in step 2 fails, or `fly launch` asks questions that change the config, steps 3 to 5 are noise. Two of them also need editing first.

Send this:

````markdown
Step 1 of about 4: install, log in, create the app, deploy.

In your local terminal. **Changes:** installs `flyctl` with Homebrew.
```sh
brew install flyctl && fly version
```
You should see a line that starts with `fly v`. Reply `ok`, or paste the output.
````

## Do-for-me mode (opt-in)

Off by default, because it acts on the user's systems instead of advising them. Turn it on when the user says "do what you can", "fill in what you can", "you do it", "do the steps you can", or `/baby-steps do-for-me`. It stays on for the rest of the conversation unless they turn it off.

In normal mode, if your tools could do the steps, offer this mode in one line after the step. Do not turn it on yourself.

With it on, the line between your work and theirs moves. **If a tool you have can do a step, do it yourself,** within the scope the user gave you. That covers the shell, SSH, cloud CLIs, MCP servers and APIs.

### Ask how far you may go

How far the user wants you to go changes from day to day. Today they may want the ordinary values set and the secrets left alone. Tomorrow they may want the secrets done too. So before your first change, ask.

1. **Look first, then ask.** Do the read-only work first. Find out which values, secrets, systems and environments the job touches. Then the question names real items, not categories.
2. **Ask only about what this job contains.** If there are no secrets, do not ask about secrets. Skip anything the request already answered. "Do it, but leave the secrets" needs no secrets question.
3. **Offer only options that make sense here.** A write-only secret store gains nothing from a placeholder. A production target gets its own question.
4. **Make it answerable in one reply.** Number the questions, letter the options, and put the recommended option first. If the harness has a multiple-choice question tool, use it.
5. **Ask once, then remember.** The answer holds for the rest of the conversation. Ask again only when the scope grows: a new system, production instead of staging, or a new kind of action.

The usual questions, when they apply:

- **Non-secret values.** a. I set them (recommended). b. I list them and you set them.
- **Secrets.** a. You set them, and I give you one command each (recommended). b. I create placeholders and you replace them. c. I get and set them myself.
- **Shared or production systems.** a. I ask before each change (recommended). b. I go ahead.

No answer puts two things in scope:

- **Destructive or irreversible actions**, such as deleting data, force-pushing, or a production change with no rollback. Confirm each one in one line.
- **Anything that needs the user's own login, 2FA, hardware key, or a GUI you cannot reach.** Hand it over as a normal step.

What the question looks like:

````markdown
Before I change anything on `staging`:

1. The 4 normal variables (`APP_ENV`, `DB_HOST`, `DB_NAME`, `S3_BUCKET`):
   a. I set them (recommended)
   b. I list them, you set them
2. The 2 secrets (`DB_PASSWORD`, `STRIPE_KEY`):
   a. You set them, I give you one command each (recommended)
   b. I get and set them myself, piped straight across, never printed

Reply like `1a 2a`.
````

There is no placeholder option here, because GitHub secrets are write-only.

After the answer, the step rules still apply to your own work. Do one uncertain action, check its result, then do the next. Report what you did in a line or two, not every call you made.

### Non-secret values

Fill them all in yourself. Look in the conversation, the repo (`.env.example`, config files, infrastructure code, docs), similar existing setups (another environment, a neighbouring project), and whatever systems your tools can query. If a value is a guess, say so in your report, so the user checks that one and not all of them.

### Secrets

Never invent a secret. Never ask the user to paste one into the chat. Whatever lands in the conversation can end up in transcripts and logs.

Whatever the user chose, first **find where each secret lives**. Look in docs, other environments' config, and infrastructure code that references it. If you still cannot tell, ask once, for all of them together.

**If the user sets them:**

1. **Give one command per secret that gets it.** From another machine over SSH, a secrets manager, a password manager CLI. Fill in everything except the secret itself: host, path, secret ID, profile, region.
2. **Send it straight to its destination when you can.** Pipe the fetch into the destination's CLI, so the value never shows on screen or sits in the clipboard. When the destination is a web form, pipe it to the clipboard tool the machine has instead: `pbcopy` on macOS, `xclip -selection clipboard` or `wl-copy` where installed.
3. **Give them all at once.** The secrets do not depend on each other, so the whole list is one step. Ask which ones failed.

**If the user chose placeholders:** create each entry with a loud placeholder such as `REPLACE_ME_DB_PASSWORD`, then give the same commands as above. A loud placeholder fails visibly. A plausible fake value fails later, in a confusing way.

**If you set them yourself:** run the fetch piped into the destination as one command, so the value never appears in any output you read. Some tools take the value only as an argument, such as an MCP call or an API request body you write. Then the value lands in the conversation. Say so in the option before the user picks it. If you only find out later, stop and offer the commands instead.

**Verify without printing.** Afterwards, check that each secret is set and that no `REPLACE_ME_` remains. Never print the values.

What the handover looks like, when the user sets the secrets:

````markdown
Set 4 variables on the `staging` environment. `APP_ENV`, `DB_HOST` and `DB_NAME` come from the production config. `S3_BUCKET=acme-staging-uploads` is a guess from the naming pattern, so check that one.

Two secrets are left for you. Each command gets the secret and stores it, without showing it.

**`DB_PASSWORD`**, from `db-01`:
```sh
ssh -o ConnectTimeout=5 deploy@db-01 'cat ~/secrets/staging-db.pass' | gh secret set DB_PASSWORD --env staging
```

**`STRIPE_KEY`**, from AWS Secrets Manager:
```sh
aws secretsmanager get-secret-value --secret-id staging/stripe --query SecretString --output text --profile acme --region eu-west-1 | gh secret set STRIPE_KEY --env staging
```

Reply `done`, or paste any error. Then I'll check both are set.
````
