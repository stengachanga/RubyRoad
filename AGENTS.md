# Agent instructions

## Context economy

- **GitHub reads:** use `gh` with `--json <fields>`, `--jq` and a limit (`-L 10`)
  instead of full MCP list/get responses (an unfiltered list of 30 PRs ≈159k tokens
  vs ≈2k with field selection). Use MCP for writes.
- **PR review:** start with `gh pr diff N --name-only`, then diff single files.
- **Large docs (>20 KB):** check headings (`rg -n '^#' file`) and read only the
  needed section.
- **Command output:** filter in the command (rg/jq/tail) and print only what decides
  the next step. Write big outputs to a file and print the path plus a short summary.
- **Subagents:** brief them with the goal and file paths, not pasted content. Ask for a
  ≤200-word summary and paths to full results; don't read full subagent transcripts.
- **Grok Bot agents:** also see the skill "Lean GitHub and context".
