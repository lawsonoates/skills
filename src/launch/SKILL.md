---
name: launch
description: "Launch one herdr agent tab per Linear issue to implement it and open a PR, no merge. Claude Code with Opus 5.5 or Fable 5.2 at a chosen effort, in a local worktree (default) or on an Amp orb, or Amp on an orb with GPT 6.1 Sol. Also closes tabs whose PRs merged. Use for /launch, 'do same for <issue urls>', 'launch agents for these issues', 'close tabs with merged prs'."
disable-model-invocation: true
---

# Launch

Read the Herdr app guide first (`~/.config/herdr-app/AGENTS.md`) for CLI details.

Input: Linear issue URLs, an optional choice `[amp] <model> [effort]`, and extra per-issue instructions. Needs Herdr: check `test -n "${HC_TERMINAL_ID:-}"`. Tabs go in this session's own space by default: `<space>` is the `herdr.space` label from `hc get $HC_TERMINAL_ID`. Never take it from `herdr-app ls`, which lists every space. Use another space only when the user names one. Launch issues in parallel where possible.

## Choice

`[amp] <model> [effort]`, for example `amp fable xhigh`, `opus max` or `amp opus`. With no choice, use local `opus high`. Words such as "orb" in the request mean `amp`.

| Model   | Model ID           | Header name        |
|---------|--------------------|--------------------|
| `opus`  | `claude-opus-5-5`  | claude opus 5.5    |
| `fable` | `claude-fable-5-2` | claude fable 5.2   |
| `sol`   | (Amp only)         | sol-high           |

- `opus` and `fable` run the Claude Code harness, locally or on an orb. `amp sol` runs Amp's own harness with GPT-6.1 Sol.
- On an orb, run Claude models only through `-m external-agent:claude-code`, which bills the Claude plan. Never run a Claude model through a built-in Amp mode or a plugin mode, which bills Amp credits.
- Effort: `low`, `medium`, `high` (default), `xhigh` or `max`. On an orb the header shows `low`, `medium`, `high`, `extra high` or `max`. `amp sol` is fixed at high effort with Fast serving and ignores the effort word.
- Old names: `claude` means `opus`, and `amp claude` means `amp opus`.
- A version in the request, such as "fable 5.2" or "opus 5.5", must match the model ID. Stop and say so if it does not.

## Fable

Claude Fable models do not have zero-data-retention guarantees (see the Agent conduct rules in the repo `AGENTS.md`). Before launching `fable`, read the issue. If the work needs customer data, PII or credentials, such as a ticket RCA, a log dig or a backfill run against a database, do not launch it on Fable. Say why and offer `opus` instead.

## Names

Ticket `OPT-12345` gives:
- tab label `opt12345 : <2 word description>`, e.g. `opt12345 : date remove`
- agent name `opt12345`
- branch `lawsonoates/opt-12345-<kebab-of-title>`
- worktree `/Users/lawsonoates/support-opt-12345` (local only)

## Local Claude Code (default)

1. `git fetch -q origin main && git worktree add -q -b <branch> <worktree> origin/main`. Never `scripts/worktree/new.sh`.
2. `hc run --bg --no-parent --name <agent> --cwd <worktree> --label herdr.space=<space> -- claude --model <model-id> --effort <effort>`. Herdr gives it a new tab in `<space>`.
3. Take the id of the tab holding terminal `<agent>` from `herdr-app ls`, then `herdr-app do tab.rename --id <tab> --name "<label>"`.

## Amp on an orb

Orbs run in a remote clone at `/home/user/workspace/repo` and cannot see local folders. Make no worktree.

1. Start the agent, then rename its tab as in local step 3:
   - `amp opus` or `amp fable`: `hc run --bg --no-parent --name <agent> --cwd /Users/lawsonoates/support --label herdr.space=<space> -- amp --executor orb -m external-agent:claude-code --features model:<model-id>,effort:<effort>`. Header shows "claude code · <header name> · <effort label> effort".
   - `amp sol`: the same `hc run` with `-- amp --executor orb -m sol-high`. Header shows "sol-high", and "↯sol-high" once the prompt is sent, because the mode always runs Fast.
2. Check the header before sending the prompt. It must show "In the Orb" and the model and effort asked for. An unknown `-m` falls back to `medium`, and Amp quietly drops an effort level a model does not support to the nearest one it does. If the header differs, stop and say so.
3. The prompt says: work in this orb checkout, fetch origin, create `<branch>` off `origin/main` here. Orb git defaults to `Amp <amp@ampcode.com>`, so the prompt must also say to run `git config user.name "Lawson Oates"` and `git config user.email "lawsonoates@gmail.com"` before the first commit.

## Prompt

`hc wait <agent>` until it is ready, then `hc send <agent> "<text>"`. The text contains:
- Implement <ticket> "<title>": <url>. Read the issue first. Branch and location as above.
- The user's extra instructions, verbatim.
- Commit, push and open a PR that links the issue and fills `.github/pull_request_template.md` with human confirmation unchecked. Conventional Commits with `[TICKET]` prefix. Open it ready for review, not as a draft. Do NOT merge, do NOT enable auto-merge.
- If the change touches UI, add before and after screenshots of the affected screens to the PR description.
- Author: only `Lawson Oates <lawsonoates@gmail.com>` for author and committer, gh as lawsonoates, no co-author trailers. Stop and ask if any other identity would be used.
- pnpm may rewrite `pnpm-lock.yaml`. Restore it and never commit unrelated lockfile churn.
- Name sibling issues launched in the same batch and say to stay in scope.
- Exploration issues: write an uncommitted `<TICKET>-report.md` at the repo root, with no implementation, commit or PR.

After launch, read each agent (`hc read <agent> --lines 40`) and confirm the agent is working, not waiting on a question.

## Close merged tabs

For each tab in the space (from `herdr-app ls`), find the PR(s) from its branch (`gh pr list --head <branch> --state all --json number,state`, or from the agent's screen). Close with `herdr-app do tab.close --id <tab> --confirmed true` only when every PR is MERGED. Leave open, closed-unmerged and unknown tabs, and never close this session's own tab (the `herdr.tab` label from `hc get $HC_TERMINAL_ID`). Keep worktrees.
