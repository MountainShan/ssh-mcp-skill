# Workflow: looking at logs / chasing errors

## Triggers

- "what's the latest error on X"
- "tail the syslog"
- "anything bad in <service> log"
- "show me the last N lines of X"
- "watch for errors"

## Steps

1. **Locate the log path**
   - Call `describe_host` first; check `services` and `notes` — the log
     may already be documented in the sidecar.
   - For systemd services, prefer `journalctl` (see step 3 alt).
   - Common paths: `/var/log/syslog`, `/var/log/<service>/`,
     `/var/log/messages`, `~/.local/share/<app>/log`.
   - If unsure, `list_dir host=X path=/var/log glob="*.log"` to enumerate.

2. **Pick the access mode**
   - Want recent context, no follow → `tail_log lines=200 follow=false`.
   - Want to watch for next event → `tail_log follow=true until={"match": "ERROR|FATAL", "timeout_s": 120}`.
   - Specific time window → `run_command "journalctl -u <service> --since '15 min ago' --no-pager"`.

3. **Summarise, don't dump**
   - Do not paste the full log back. Pick out the error lines, the
     timestamps, and a one-paragraph interpretation. Use `truncated`
     and `lines_seen` from the result to tell the user how much was
     captured.

## Common one-liners (via `run_command`)

- Last 50 errors today: `journalctl --since today -p err --no-pager | tail -50`
- Service status + recent journal: `systemctl status <service> --no-pager`
- Failed login attempts: `lastb -n 20`

## Pitfalls

- `cat /var/log/syslog` via `run_command` will likely truncate (>64 KiB output cap). Use `tail_log` instead.
- `tail -f` without `until` will hang forever. Schema rejects this; if you somehow get past it, the call will time out at the SSH layer.
