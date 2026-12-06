# Herdr

Read the Herdr app guide first (`~/.config/herdr-app/AGENTS.md`) for CLI details.

Tabs go in this session's own space by default: `<space>` is the `herdr.space` label from `hc get $HC_TERMINAL_ID`. Never take it from `herdr-app ls`, which lists every space. Use another space only when the user names one.

- *Open tab*: `hc run --bg --no-parent --name <agent> --cwd <dir> --label herdr.space=<space> -- env PATH="$PATH" <command>`. Herdr gives it a new tab in `<space>`. The Herdr server's PATH lacks nvm's node, so pass this session's PATH or the repo hooks fail with `node: command not found`. Then take the id of the tab holding terminal `<agent>` from `herdr-app ls` and run `herdr-app do tab.rename --id <tab> --name "<label>"`.
- *Wait*: `hc wait <agent>`.
- *Send*: `hc send <agent> "<text>"`.
- *Read*: `hc read <agent> --lines 40`.
- *List tabs*: the tabs in `<space>` from `herdr-app ls`.
- *Close tab*: `herdr-app do tab.close --id <tab> --confirmed true`. This session's own tab is the `herdr.tab` label from `hc get $HC_TERMINAL_ID`.
