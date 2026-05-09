# Workflow: disk usage diagnostics

## Triggers

- "is the disk full"
- "check disk space"
- "what's eating storage on <host>"

## Steps

1. **Filesystem-level overview**
   - `run_command "df -h --output=source,size,used,avail,pcent,target"`.
   - Look for `pcent >= 85%` — that's the problem mount.

2. **Drill into the busy mount**
   - `run_command "du -h --max-depth=1 /var | sort -rh | head -20"`
     (replace `/var` with the suspect mount).
   - `run_command "find <path> -type f -size +100M -exec ls -lh {} \;"`
     to surface big files.

3. **Common culprits**
   - `/var/log/journal` — journald can grow unbounded. Cap with
     `sudo_run "journalctl --vacuum-size=200M"` (only if `journalctl`
     is in `sudo.scope`).
   - `/var/cache/apt/archives` — apt cache. `sudo_run "apt-get clean"`.
   - Docker volumes / images — `run_command "docker system df"`,
     then `sudo_run "docker system prune -f"` if Docker scope allowed.

4. **Avoid destructive moves on logs**
   - Do NOT `rm -rf /var/log/*`. Rotate or vacuum.
   - For app logs, prefer `truncate -s 0 <path>` over `rm` so the
     running process keeps its file descriptor.

## Pitfalls

- `du` on `/` without bounds can take many minutes. Always `--max-depth` and target a mount.
- Removing files held open by a process won't free space until the process closes the FD. Use `lsof` to find culprits, or restart the service.
