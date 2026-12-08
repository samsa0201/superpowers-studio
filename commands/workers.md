---
description: "Master switch for SDD implementers on 9router workers: on | off (no argument shows the mode)"
argument-hint: "[on|off]"
allowed-tools: Bash(bash:*)
---

Worker mode: !`bash "${CLAUDE_PLUGIN_ROOT}/skills/subagent-driven-development/scripts/worker" mode $ARGUMENTS 2>&1`

Tell your human partner the mode in one line: `on` = subagent-driven-development sends implementers to 9router workers in tmux panes; `off` = implementers are Claude `Agent` subagents (upstream behavior). Reviewers are Claude subagents either way. The switch is global (all projects) and applies from the next implementer dispatch.
