# Tool cheatsheet — `mcp__ssh__*`

Every tool has these shared properties:
- `host`: canonical IP or alias from `list_hosts` / sidecar `aliases`.
- All tools return a JSON object; check `error` field if present.

## Discovery

### `list_hosts` — list all registered hosts
Args: none
Returns: `{hosts: [{canonical, aliases, purpose, sudo_policy}]}`

### `describe_host` — full profile for one host
Args: `host`
Returns: `{canonical, aliases, ssh_params, meta}` where meta includes
`sudo.policy`, `sudo.scope`, `services`, `notes`, `purpose`, `os`.

## Exec

### `run_command` — non-interactive shell
Args: `host`, `cmd`, `cwd?`, `timeout?` (default 30s), `env?`,
      `confirm_high_risk?` (default false).
Returns: `{exit_code, stdout, stderr, duration_ms, truncated, kill_signal,
          high_risk_match?}` or `{error: "high_risk_blocked", ...}`.
Caps stdout+stderr at 64 KiB combined.

### `sudo_run` — privileged command (NOPASSWD)
Args: `host`, `cmd` (NO leading "sudo"), `cwd?`, `timeout?`.
Returns: same shape as `run_command`, or `{error: "sudo_scope_violation", ...}`.
Program token (after `env VAR=` prefixes) must be in host sidecar `sudo.scope`.

## Files

### `read_file` — fetch remote file content
Args: `host`, `path`, `max_bytes?` (default 65536), `acknowledge_sensitive?`.
Returns: `{content, size, truncated, sensitive_format_detected}`.
PEM-formatted content blocked unless `acknowledge_sensitive=true`.

### `write_file` — atomic remote write
Args: `host`, `path`, `content`, `mode?` (default 0o644), `overwrite?` (default true).
Returns: `{path, size, error}`.
Path blacklist enforced; writes to `<path>.ssh-mcp.tmp` then renames.

### `list_dir` — structured ls
Args: `host`, `path`, `glob?`.
Returns: `{path, entries: [{name, size, mode, mtime, uid, gid}]}`.

### `stat_file` — file metadata
Args: `host`, `path`.
Returns: `{path, size, mode, mtime, uid, gid}`.

## Transfer

### `upload` — local → remote (SFTP)
Args: `host`, `local`, `remote`, `recursive?`.
Returns: `{local, remote, size, error}`. Path blacklist enforced on remote.

### `download` — remote → local (SFTP)
Args: `host`, `remote`, `local`, `recursive?`.
Returns: `{remote, local, size, error}`. Auto-creates local parent dirs.

## Streaming

### `tail_log` — log tail with optional follow
Args: `host`, `path`, `lines?` (default 100), `follow?` (default false),
      `until` (REQUIRED when follow=true).
`until` shape: one of `{timeout_s: int}` | `{match: regex}` | `{line_count: int}`.
Returns: `{stop_reason, matched_line, lines_seen, tail, truncated}`.
Emits MCP progress notifications during follow.

## Process

### `list_processes` — structured ps
Args: `host`, `filter?` (substring match on command, or exact user match).
Returns: `{processes: [{user, pid, cpu_pct, mem_pct, rss_kb, stat, start, time, command}]}`.
