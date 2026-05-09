# Workflow: high CPU / load diagnostics (no PTY)

## Triggers

- "the box is slow"
- "what's eating CPU"
- "load average is high"

## Steps

1. **Snapshot of load**
   - `run_command "uptime"` — load averages (1, 5, 15 min).
   - `run_command "nproc"` — divide load by this for per-core load.
   - Load > nproc × 1.5 ≈ saturation; investigate.

2. **Top CPU consumers**
   - `list_processes filter=` (no filter, full list).
     Sort the result client-side by `cpu_pct` desc.
   - Or: `run_command "ps -eo pid,user,pcpu,pmem,comm --sort=-pcpu | head -15"`.

3. **Per-process drill-in**
   - For PID X: `run_command "cat /proc/X/status | grep -E 'Name|State|Threads'"`.
   - Stack: `run_command "cat /proc/X/stack"` (root-readable; may need `sudo_run`).
   - Open files: `run_command "ls /proc/X/fd | wc -l"` (FD count).

4. **Sampling over time**
   - For sustained issues, sample twice 30 s apart:
     `run_command "ps -eo pid,pcpu,comm --sort=-pcpu | head -10"`
     wait, repeat — see if the same process stays at the top.

## Pitfalls

- DO NOT call `top` via `run_command` — it requires a PTY and will hang. Use `ps` instead.
- DO NOT call `htop`, `glances`, etc. for the same reason.
- High load with low CPU usage suggests I/O wait — check `run_command "iostat -x 1 3"` (if `sysstat` is installed) or `run_command "vmstat 1 3"`.
