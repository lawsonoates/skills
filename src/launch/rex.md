# Rex

Run `rex skill show` for CLI details. In the CLI a tab is a window and a pane is a block.

Tabs go in this session, the one holding `$REX_BLOCK`, so leave out `-s`. Use `-s <session>` only when the user names another session.

- *Open tab*: `rex window new "<label>" -c <dir> --focus=false --json -- <command>`. Save `.window_id` and `.block_ids[0]` as the agent's `<block>`. The label names the tab, so no rename is needed. Rex starts the command with the login shell's environment, so nvm's node is on PATH.
- *Wait*: run `rex capture -b <block> --trim` every few seconds until the agent's input box and header show. For an orb, wait for "In the Orb".
- *Send*: `rex send -b <block> '<text>' && rex send-key -b <block> enter`. `send` types the text without pressing Return.
- *Read*: `rex capture -b <block> --trim | tail -40`.
- *List tabs*: `rex window ls --json`. Each window has a `label`, a `window_id` and its `blocks[].block_id`.
- *Close tab*: `rex window close <window_id>`. This session's own tab is the window holding `$REX_BLOCK`.
