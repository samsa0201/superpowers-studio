# Studio workers: SDD implementers on cheap 9router models

Date: 2026-12-08. Status: approved design, awaiting plan.

## Goal

A fork of superpowers (this repo, branch `studio`, `upstream` = obra/superpowers) where
`subagent-driven-development` (SDD) hands its **implementer** dispatches to coding-agent
workers on cheap models served by 9router, while everything else stays as upstream ships it.
To the controller (Claude Code) a worker must feel like its own subagent: dispatch, get a
notification carrying the short status contract, resume it with a follow-up message.

Independent of studio v1 (`~/dev/studio`, `bin/team`): no box, no egress, no tailnet, no
dashboard. Nothing here imports v1 files; the needed pieces are rewritten small.

## Scope

In:
- Implementer dispatch in SDD (first dispatch, fix rounds 1-3 resume, rounds 4-5 fresh
  worker on a stronger model, the final-review fix wave).
- One worker script, its opencode config, a test, the tool-mapping notes.

Out (stay Claude `Agent` subagents, unchanged): SDD task reviewer, re-reviewer, final
reviewer; brainstorming / writing-plans reviewers; `requesting-code-review`;
`dispatching-parallel-agents`; `executing-plans`. Also out: sandboxing, browser QA,
parallel implementers (SDD forbids them anyway), token logging.

Workers run **unsandboxed on the host** as the user. The tool-mapping notes say so once.

## Design

### Fork layout (rebase-friendly)

| File | Change |
|---|---|
| `.claude-plugin/plugin.json` | name stays `superpowers` (skills cross-reference `superpowers:*`); version `7.0.2-studio.N` |
| `skills/using-superpowers/references/claude-code-tools.md` | append section "Implementers on 9router workers": what changes, the host-execution warning, pointer to the SDD reference |
| `skills/subagent-driven-development/SKILL.md` | one line in "1. Dispatch the implementer": on Claude Code read `references/workers.md` first |
| `skills/subagent-driven-development/references/workers.md` | new: how to dispatch / resume / escalate with `scripts/worker`, model tiers, outcomes |
| `skills/subagent-driven-development/scripts/worker` | new: the worker script (bash) |
| `skills/subagent-driven-development/scripts/opencode.json` | new: 9router provider, models, permissions |
| `skills/subagent-driven-development/scripts/worker-test` | new: test with a fake agent, no model |

Skill bodies are otherwise untouched (upstream rule: skills name actions, harness notes map
them). Installed as a local plugin; the marketplace `superpowers` plugin is disabled so skills
do not load twice.

### `scripts/worker`

```
worker run <name> <prompt-file> <report-file> [--model M] [--new] [--timeout S]
worker close <name>
worker ls
```

- `<name>`: the implementer identity SDD records (e.g. `impl-3`). Worker state is the tmux
  pane itself (options `@sdd-worker=<name>`, `@model`, `@dead`); no state files.
- `run`, no live pane for `<name>` (or `--new`, which closes the old one): split a tmux pane in the controller's window
  (`$TMUX_PANE`), tag it `@sdd-worker=<name>`, start `opencode -m 9r/<model>` in the repo's
  working tree with env `OPENCODE_CONFIG=<scripts>/opencode.json`,
  `OPENCODE_DISABLE_CLAUDE_CODE=1`, own XDG data dir under `~/.cache/superpowers-studio/`,
  `NINEROUTER_API_KEY` from the controller's environment (never written to disk or argv).
- `run`, live pane: send the prompt as a follow-up message (resume keeps the worker's context).
  A live pane with a different model is refused (`--new` or `close`).
- The prompt handed to the worker is a one-line pointer: "Read <prompt-file> and do it
  exactly." The prompt file is the SDD dispatch text plus a footer: write the full report
  to the report file, then write the short status contract (Status / commits / test line /
  concerns / report path) to `<report-file>.status`.
- Wait until `<report-file>.status` appears (exit 0, print it), or: pane gone/process exited
  (exit 2 `dead`), pane unchanged for `WORKER_IDLE` s (default 300, exit 3 `idle`), timeout
  (default 1800 s, exit 1 `timeout`). On non-zero outcomes print the last 40 pane lines.
- Preflight: tmux present and inside tmux, `NINEROUTER_API_KEY` set, 9router `/models`
  answers, opencode binary present (else print the pinned install line).
- The controller always runs `worker run` with Bash `run_in_background`: completion arrives
  as a notification whose output is the status contract, like a background subagent.

### Models (`references/workers.md`)

9router ids, by SDD tier: cheap = `fidt/deepseek-v4.1-flash` (default implementer),
stall fallback = `fidt/qwen3.8-flash`, stronger (fix rounds 4-5) = `fidt/deepseek/deepseek-v4-pro`
(probe first: it returned 403 on 2026-11-12), UI-heavy = `fidt/kCode`. A model must be in
`opencode.json` to be callable.

### Outcomes mapped to SDD

| worker outcome | SDD handling |
|---|---|
| exit 0 + Status DONE / DONE_WITH_CONCERNS / NEEDS_CONTEXT / BLOCKED | as `references/handling-reports.md` |
| `idle` / `dead` | read the printed pane tail and the report file; resume once with a nudge, else treat as BLOCKED |
| `timeout` | hung upstream: `worker close`, re-dispatch `--new` on the fallback model |

### opencode.json

Provider `9r` (OpenAI-compatible, base URL `http://127.0.0.1:20128/v1`, key from
`{env:NINEROUTER_API_KEY}`), the four models (image input on the two flash models),
permissions: edit/bash allowed with the v1 deny list (tmux, git push/remote/config, key env), no external skills. `.env` reads stay on opencode's default ask: a worker stuck on that prompt surfaces as `idle`.

## Testing

- `scripts/worker-test` (no model, private tmux server via `tmux -L`): `WORKER_AGENT_CMD`
  swaps opencode for a fake agent script. Cases: done (status printed, exit 0), resume reuses
  the pane, model mismatch refused, idle (exit 3 + tail), dead (exit 2), missing key refused.
- Smoke: a 2-task toy plan run end to end through SDD in a scratch repo with a real worker.

## Install

opencode pinned to `opencode-ai@1.18.35` (the version studio v1 runs), installed by the
preflight's printed line into `~/.cache/superpowers-studio/opencode`
(`npm i --prefix ~/.cache/superpowers-studio/opencode opencode-ai@1.18.35`); `WORKER_OPENCODE`
overrides the binary path.
