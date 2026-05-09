# High-risk command patterns

These patterns trigger `error: "high_risk_blocked"` in `run_command` and
`sudo_run` unless the call passes `confirm_high_risk=true`.

You MUST get explicit user confirmation before passing the flag.

## Patterns

| Pattern | Why blocked |
|---|---|
| `rm -rf /` (or `rm -rf /<anything>`) | Recursive root-level delete. |
| `dd if=... of=/dev/...` | Raw block device write — wipes disks. |
| `mkfs.*` | Filesystem create — destroys partition contents. |
| Fork bomb (`:(){ :|:& };:`) | Resource exhaustion. |
| `chmod ... /` | Recursive permission change on root. |
| `> /dev/sd[a-z]` | Write to raw block device. |
| `shutdown` / `reboot` / `halt` | System power control. |

## Confirmation flow

When a high-risk pattern is matched:

1. The tool returns `{error: "high_risk_blocked", matched_pattern: "...", hint: "..."}`.
2. State the intent in plain language to the user. Example:
   "I want to run `reboot` on 10.0.0.5 because the kernel was just upgraded.
    This will disconnect any active SSH sessions for ~30 seconds. Confirm?"
3. Wait for explicit "yes" / "go ahead" / equivalent.
4. Re-call the tool with `confirm_high_risk=true`.

## Patterns NOT in the list (still careful)

These don't auto-block but warrant the same intent-statement habit:

- `git push --force` (irreversible on remote refs)
- `psql -c "DROP TABLE ..."` (data loss)
- `iptables -F` (network connectivity loss)
- `passwd <user>` (lock-out risk)

For any operation whose failure mode is "data loss" or "remote unreachable",
behave as if the pattern were on the list.
