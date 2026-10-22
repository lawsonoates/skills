---
name: docket
description: Organize and retrieve local files for Linear issues with Docket. Use for issue-related notes, plans, research, attachments, or resuming work on an issue.
---

# Docket

Create issue files with Docket, then write to the returned absolute path.
When resuming work, list the issue's files first. Substitute the actual issue ID.

```sh
# Create an empty document, then write its contents to the returned path
bun run docket new ENG-123 plan.md

# Copy an existing file into the issue folder
bun run docket add ENG-123 /tmp/findings.md

# Resume an issue
bun run docket ls ENG-123 --json

# Locate a file or the issue folder
bun run docket path ENG-123 plan.md
bun run docket path ENG-123

# Search one issue or all issues
bun run docket search "retry policy" --issue ENG-123 --json
bun run docket search "retry policy" --json

# List stored issues
bun run docket ls --json
```

Files default to `~/Documents/issue-files`. Set `ISSUE_HOME` to override.
`new` and `add` refuse to overwrite existing files; choose a different filename
for separate work. Search matches fuzzy filenames and literal text.
