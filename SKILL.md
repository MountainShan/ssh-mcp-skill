---
name: remote-ops
description: |
  Use when the user wants to do anything on a remote machine via SSH —
  running commands, reading/writing files, checking logs or processes,
  uploading or downloading. Triggers: any mention of a host by IP or alias
  (e.g. "10.0.0.5", "edge114", "the dev box"), or verbs like
  "ssh into", "run on", "check the log on", "deploy to". Requires the
  ssh MCP server (mcp__ssh__*) to be available.
---

# remote-ops — SSH operations via MCP

You operate on remote hosts through the **`ssh` MCP server** (tools prefixed
`mcp__ssh__`). This skill encodes the SOP. Follow it.

## When to trigger

Activate this skill when the user:
- mentions a known host by IP or alias ("10.0.0.5", "edge114", "the dev box")
- uses verbs like "ssh into", "run on X", "check the log on X", "deploy to X",
  "tail X's syslog", "what's running on X"
- asks for diagnostics that obviously involve a remote machine

## Step 1 — Locate the host

NEVER guess host parameters. Always resolve fuzzy names first:

1. If the user's wording is ambiguous, call `mcp__ssh__list_hosts` first.
2. Pick the canonical IP or alias from the registry.
3. If you'll do anything mutating or sudo, also call `mcp__ssh__describe_host`
   to read `purpose`, `sudo.policy`, `sudo.scope`, `services`, `notes`.

## Step 2 — Match risk

Cross-check what you're about to do against `references/high-risk-list.md`.
If the command matches a high-risk pattern:
1. State your intent in plain language to the user.
2. Wait for explicit confirmation OR pass `confirm_high_risk=true` only if
   the user has already confirmed in this turn.

NEVER pass `confirm_high_risk=true` automatically without an explicit user "yes".

## Step 3 — Pick the right tool

| Intent | Tool |
|---|---|
| See file content (small) | `read_file` |
| See log tail (recent) | `tail_log` with `follow=false` |
| Watch log for an event | `tail_log` with `follow=true` and `until={...}` |
| List directory | `list_dir` |
| File metadata | `stat_file` |
| Pull file local | `download` |
| Push file remote | `upload` |
| Modify config file | `write_file` (atomic, with mode) |
| One-shot command | `run_command` |
| Privileged command | `sudo_run` (cmd MUST NOT start with "sudo") |
| What's running | `list_processes` (optionally `filter`) |
| Host info | `describe_host` / `list_hosts` |

## Streaming rule

`tail_log(follow=true)` MUST include `until` (one of: `{timeout_s:int}`,
`{match:"regex"}`, `{line_count:int}`). The schema rejects calls without it.

## Error recovery

| Error | Action |
|---|---|
| `HostNotFoundError` | Call `mcp__ssh__list_hosts`; suggest the correct name to the user. |
| `ConnectionFailedError` | Do not auto-retry. Tell user host is unreachable; suggest checking VPN/network. |
| `sudo_scope_violation` | Read `describe_host` `sudo.scope`; if scope needs widening, that's a host config change (sidecar YAML + remote sudoers), not something you can fix yourself. |
| `path_blacklisted` | Path is intentionally blocked. To override, the user must set `allow_sensitive_paths: true` in the host's sidecar YAML — do not suggest this lightly. |
| `high_risk_blocked` | State intent, get user confirmation, retry with `confirm_high_risk=true`. |

## Workflow index

Load the matching workflow file when the user's intent matches:

| Keyword / intent | Load |
|---|---|
| "log", "error", "tail", "what happened" | `workflows/logs.md` |
| "deploy", "release", "ship" | `workflows/deploy.md` |
| "service", "systemctl", "restart", "status of" | `workflows/service.md` |
| "disk", "df", "space", "big files" | `workflows/disk-check.md` |
| "high CPU", "load", "slow", "what's running" | `workflows/debug-cpu.md` |

## References

- `references/tool-cheatsheet.md` — full schema for every `mcp__ssh__*` tool
- `references/high-risk-list.md` — patterns that require `confirm_high_risk=true`

## Anti-patterns (DO NOT)

- `run_command "cat /var/log/x"` — use `read_file` (or `tail_log` for logs).
- `run_command "echo content > /etc/x"` — use `write_file` (atomic + mode).
- Interactive commands via `run_command`: vim, top, less, nano. They will
  hang. Use `tail_log` for live output or `list_processes` for top-equivalent.
- `sudo_run` with `cmd` starting with `sudo` — the tool prefixes sudo itself.
- `sudo_run` without first calling `describe_host`.
- `tail_log(follow=true)` without `until`.
- Auto-passing `confirm_high_risk=true` without explicit user consent.
