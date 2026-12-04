# Clip commands

Everything below assumes the setup block from `SKILL.md` ran in the same shell. `HOST` is the user's server. The source of truth is `README.md` and `docs/api.md` in the Clip repository. Read those when this file and the function disagree.

## Links

The part after `#` never reaches the server, because browsers and curl do not send it.

| Link | What it is | Who should hold it |
|---|---|---|
| `HOST/e#R.K` | Read link. Reads an L1 or L2 upload, or a drop when the second part is long | The readers |
| `HOST/d#W.K` | Edit link. Replaces the content behind the same read link. It also holds the key | The owner only |
| `HOST/d#W` | Delete link. Deletes for everyone | The owner only |
| `HOST/e#W.P` (short second part) | Drop write link. Writes once, sealed to the drop's public key | The machine that sends |
| `HOST/e#R.K` (130-character second part) | Drop read link | Only the side that made the drop |
| `HOST/c#...` | Channel link. The same form for send and read; the command decides the role | The two ends |
| `HOST/m/R.K/name` | Embed. Opens in curl, a browser or a chat preview. The server can read it | Anyone the user shares it with |

`clip READLINK FILE` refuses with `clip: bad link`: a read link never writes. `clip EDITLINK` (read) gets `not found`: read with the read link.

## Levels

| Level | Send with | The server can read it |
|---|---|---|
| L1, client-encrypted | `clip FILE`, the browser page at `HOST/e` | Never, for `clip` readers. A browser reader trusts the page the server sends |
| L2, server-encrypted | `curl -T`, `curl -F`, `clip -s` | Only while the upload runs |
| L3, embed | `clip -m`, `curl -T FILE HOST/m/` | On every view |
| Sealed drop | `clip 'DROPWRITELINK' FILE` | Never |
| Channel | `clip -c` | Never, with the function. Nothing is stored |

The README calls L1 "client-encrypted (unreviewed)": the format has had no independent review. Say so if the user asks whether to trust it with data that matters.

## Send

```sh
clip -t 1d report.pdf                 # one file
clip -t 1d project                    # a folder, sent as project.tar
clip -t 1d a.txt 'b c.png' notes      # several, sent as files.tar (full function)
some-command | clip -t 1h -           # stdin
clip -q -t 1h report.pdf              # read link only, no edit or delete link
clip -n 1 -t 1d secret.txt            # one download, then gone; no edit link
clip -s -t 1d report.pdf              # L2
clip -m -t 1d screenshot.png          # L3, for a chat preview
clip --qr -t 1h report.pdf            # QR of the read link under it, drawn locally
```

Flags go before the file or link. Put `--` first for a file whose name starts with `-`.

| Flag | Path form | Meaning |
|---|---|---|
| `-t 1h` | `/t=1h/` | Lifetime: minutes, or `m`, `h`, `d`, `w`. The server sets the default and the maximum |
| `-n 1` | `/n=1/` | Download limit, 1 to 100000. No edit link |
| `-q` | `/q/` | Short output. With the function, no edit or delete link |
| `-s` | `/s/` | L2 |
| `-m` | `/m/` | L3, embed. Default 24 h. No download limit |
| `--qr` | `/qr/` | QR code of the read link. Full function only |
| `-w 30` | `/w=30/` | Wait up to 30 s for a first write or a peer |
| `-i 30` | none | With `-` only: send what came in after 30 s with no input. Full function only |
| `-p NAME` | none | Local profile, below |
| none | `/v/` | Volatile: memory only, lost on restart, if the operator turned it on. curl only |

### Bare curl

For a machine without the function or without `openssl`. All of these are L2 unless the path says `/m/`:

```sh
curl -T report.pdf https://HOST/t=1d/
curl -F file=@report.pdf https://HOST/t=1d/n=2/
curl -F file=@a.txt -F file=@b.png https://HOST
tar cf - topic | curl -T - https://HOST/topic.tar
curl -T report.pdf https://HOST/v/        # volatile
```

- Options go in the path. A query string such as `?time=10m` is refused with `400 query`.
- `curl` on an `/e#` link gets `400 needs_client`. The link needs the function or a browser.
- `curl -u :R -o file.clip https://HOST/e` fetches the ciphertext, where `R` is the part between `#` and `.`.
- On Windows, type `curl.exe` in full, because PowerShell's `curl` is another command.

### Profiles

A profile is a local defaults file at `~/.config/clip/NAME`. The function parses it and never sources it.

```text
time=7d
downloads=1
quiet=1
```

Use it with `clip -p NAME FILE`, or set `CLIP_PROFILE=NAME`. A profile cannot set the level, the host or a secret. Flags on the command line win. The lite function has no profiles.

## Read

```sh
clip 'LINK' >file                    # save it
clip 'LINK' | less                   # look at text
clip -w 50 'LINK' >file              # wait up to 50 s for it to be written
mkdir staging && clip 'LINK' | tar -xf - -C staging    # a folder or files.tar
```

- The function checks every record before it writes any output, so a damaged or cut stream gives an error and no data.
- The name goes to stderr as `name: NAME`.
- `clip: warning: N refused writes` means someone with the write key tried to write again. It can be a retry after a lost reply, or a second party. Tell the user.
- A read needs free temporary space as large as the file. Set `TMPDIR` to a larger disk if `/tmp` is small.
- A browser opens any `/e#` link: text shows as text, images and video play, PDFs get **View PDF**, `.md` and `.tar` open in the note viewer.

## Replace and delete

```sh
clip 'EDITLINK' new.md               # replace; the read link stays the same
printf 'v2\n' | clip 'EDITLINK' -
```

- The browser opens an edit link as an editor, with **Publish**, **Watch for changes** and **Delete this upload…**.
- If someone else replaced it first, the write is refused and nothing is overwritten.

Delete in a browser: open the delete link and press **Delete permanently**. From a shell, without the key in history or `ps`:

```sh
curl -K- -X DELETE https://HOST/e
```

Then the user types `user = ":W"` (the part after `/d#`) and presses Ctrl-D. When Claude runs it, read the delete link from a private file and write the config line to curl's stdin:

```sh
w=$(sed -n 's/^delete: *//p' upload.err) && w=${w#*/d#}
printf 'user = ":%s"\n' "$w" | curl -sS -K- -X DELETE https://HOST/e
```

The answer is `[+] Deleted.` A delete removes the file and its metadata. Chat apps keep their own copy of an embed preview.

## Drops

A drop is a one-way mailbox with a read link known before anything is written. Its main use is remote output, so the full procedure is in `references/remote.md`.

```sh
clip -d >drop.links                  # read: LINK, write: LINK
clip -t 1h 'WRITELINK' file          # the other side writes once
clip -w 50 "$(sed -n 's/^read: //p' drop.links)"
```

- The first write sets the lifetime. A second write gets `clip: already written, perhaps by an earlier attempt`.
- A drop can be read again until it expires. It has no delete link.
- `clip 'WRITELINK'` with no file is refused: a drop write needs `FILE` or `-`.

## Channels

A channel streams from one shell to another and stores nothing. By default it carries at most 1 GiB and lasts at most one hour.

Receiver first:

```sh
clip -c new >ch.links                                      # send: LINK, read: LINK
tar cf - project | clip -c 'SENDLINK' -                    # the sending machine
clip -c 'READLINK' | tar -xf - -C staging                  # the receiving machine
```

Sender first:

```sh
tar cf - project | clip -c new - >ch.links &               # prints read: LINK, then waits for a reader
clip -c "$(sed -n 's/^read: //p' ch.links)" | tar -xf - -C staging    # the receiving machine
```

The sender blocks until a reader comes, so in a Bash tool call start it in the background and read `ch.links` once it has a line.

- The sender waits for a reader as long as it takes and loses nothing. The server waits 50 s per try, and the function tries again.
- A reader that runs first and gets `clip: no sender came, run it again` can run again.
- `clip: the sender stopped before the end. Everything that arrived is above.` means the output is verified but incomplete.
- `clip: bad stream` means a record failed its check. Use none of the output.
- A proxy that buffers request bodies, such as Cloudflare's, holds all channel data until the sender ends. Then nothing is live. Use a drop there.
- Never use a bare `curl` channel: it is not encrypted.

## Cancel a send

With the full function, a script can cancel any send it started in the background:

```sh
clip 'WRITELINK' big.tar & pid=$!
sleep 60; kill "$pid"; wait "$pid" 2>/dev/null
```

Use `kill` or `kill -s KILL`, not `kill -s INT`. In mksh, use `kill -s KILL`. Nothing is stored, so the link can be written again.

## Full and lite function

| File | Use on | Has |
|---|---|---|
| `client/clip.sh`, full | The user's own machines | Everything |
| `client/clip-lite.sh`, lite, at most 8 KiB | A remote machine, pasted into its shell after reading | Read, one upload with `-s -m -t -n -q`, drop and edit writes, channel send and read |

The lite function has no `-d`, `clip -c new`, profiles, `--qr`, `-i`, multi-file upload or progress line. Make drops and channels on the user's machine; the remote side only writes or reads.

Check a copy before pasting it:

```sh
cd client && shasum -a 256 -c clip.sh.sha256 clip-lite.sh.sha256      # macOS, BSD
cd client && sha256sum -c clip.sh.sha256 clip-lite.sh.sha256          # Linux
```

## Messages

| Message | Meaning |
|---|---|
| `clip: not found, expired, not written yet, or an edit link` | Nothing there yet, it expired, or an edit link was used to read |
| `clip: bad link` | Not a `/e#`, `/d#` or `/c#` link, or a read link used to write |
| `clip: flags go before LINK or FILE` | Move the flags in front |
| `clip: already written, perhaps by an earlier attempt` | A drop's second write. Ask the user who wrote first |
| `clip: no openssl, nothing sent: curl -T FILE HOST` | This machine cannot encrypt. The printed command is L2 |
| `clip: failed, status 410` | The operator took it down |
| `[-] Too large. Limit: LIMIT.` | Over the server's size limit |
| `[-] Too many requests. Wait and try again.` | Rate limit |
| `[-] Query strings are not read.` | Options go in the path |

## Operate

Only when the user is the operator. Read the Clip README first.

- Server: `CLIP_PUBLIC_URL=https://clip.example.com docker compose -f deploy/compose.yaml up -d --build`, behind the proxy files in `deploy/`. Check with `curl https://HOST/healthz`, which answers `ok`.
- Relay with no runtime: `clip-server --relay https://HOST`. Scripts: `relay/clip_relay.py`, `relay/clip_relay.ps1`. A relay stores nothing and forwards to one upstream.
- Takedown: `docker compose -f deploy/compose.yaml exec clip /clip-server takedown`, then paste the link at the hidden prompt.
- Other operator commands are in `docs/api.md` section 15.
