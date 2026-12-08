---
name: yeet
description: "Run many Linear tickets at once in Rex: an inbox tab the user talks to, an orchestrator tab that launches and watches lanes, and one lane agent per ticket that opens the PR. No merges. Use for /yeet, /yeet inbox, /yeet orchestrator, /yeet subagent."
disable-model-invocation: true
---

# Yeet

Three kinds of agent, each a Claude Code session in its own Rex tab:

| Role         | Tab label                      | Talks to             | Read             |
|--------------|--------------------------------|----------------------|------------------|
| Inbox        | `inbox`                        | the user, orchestrator | [inbox.md](inbox.md) |
| Orchestrator | `orc`                          | inbox, lanes         | [orchestrator.md](orchestrator.md) |
| Lane         | `abc123 : <2 words>`         | orchestrator         | [subagent.md](subagent.md) |

The user talks only to the inbox. The inbox talks only to the orchestrator. Lanes talk only to the orchestrator.

Messages travel two ways:

- **Typed into a tab** with `rex send`: the inbox to the orchestrator, the orchestrator to a lane, a lane to the orchestrator.
- **The orchestrator log**, `~/.yeet/orc.log`: the orchestrator to the inbox. Nothing is ever typed into the inbox tab, because that is where the user types, and a message there reads as if the user wrote it.

## Start

Pick the role from the first word of the arguments, then read that role's file and follow it.

- `inbox`, `orchestrator` or `subagent`: take that role.
- No argument: bootstrap. This tab becomes the inbox. Rename it with `rex window rename inbox`, which renames the window holding `$REX_BLOCK`. Run `mkdir -p ~/.yeet && touch ~/.yeet/orc.log`. If no `orc` tab exists, open one in the repo root and start the orchestrator:
  ```sh
  rex window new orc -c "$(git rev-parse --show-toplevel)" --focus=false --json -- claude --model claude-opus-5-5 --effort high
  ```
  Wait for its prompt (see Typed messages), send `/yeet orchestrator`, then read [inbox.md](inbox.md).

Stop if `$REX_BLOCK` is unset: yeet needs Rex.

## Rules for every role

- Never merge a PR and never enable auto-merge. The user merges.
- Launch new work only when the user asks for it.
- Git author and committer are only `Lawson Oates <lawsonoates@gmail.com>`, gh as `lawsonoates`, no co-author trailers. Stop and ask if another identity would be used.
- No customer data, PII or credentials in messages, logs, screenshots, PR text, commits or fixtures. Tests and fixtures use synthetic data only.
- Production checks report counts only, never values.

## Typed messages

Used by the inbox, the orchestrator and lanes to reach the `orc` tab or a lane tab. Never used to reach the inbox.

Find a tab's block by its label:

```sh
block() { rex window ls --json | jq -r --arg l "$1" '.. | objects | select(has("window_id") and .label == $l) | .focused_block_id' | head -1; }
```

Send one message:

```sh
B=$(block orc)
rex send -b "$B" '[from inbox] <one line>' && sleep 1 && rex send-key -b "$B" enter
```

- One line, no newlines: a newline submits early. Use `;` or ` | ` to separate items.
- Start with `[from <sender>]`, where the sender is `inbox`, `orc` or the lane's agent name such as `abc123`. The prefix tells the receiver it did not come from the user.
- If the target's input box shows a greyed suggestion such as `Try "..."`, start the text with ` . ` so the suggestion is not taken.
- A busy agent queues the message and reads it when its turn ends. Do not resend.
- Read a tab with `rex capture -b "$B" --trim | grep -v '^\s*$' | tail -40`.

## Orchestrator log

The orchestrator reports to the inbox by appending one line per message to `~/.yeet/orc.log`:

```sh
yeet_log() { printf '%s %s\n' "$(date +%H:%M)" "$*" >> ~/.yeet/orc.log; }
yeet_log 'abc123 PR #123 opened | head 1a2b3c4d5e | CI pending | Not merging.'
```

- One line per entry: the inbox is notified line by line, so a multi-line entry arrives in pieces.
- The file is append-only. Never rewrite or truncate it while the inbox watches.
- The inbox reads it with the `Monitor` tool (see [inbox.md](inbox.md)).

## Message content

A message about a PR always names the PR number, head commit (10 chars), CI result, Codex state, open threads and what waits on the user.

Questions that need the user carry an id, `Q<n>`, assigned by the orchestrator, for example `Q3 abc123: ...` in the log. Answers quote the same id.
