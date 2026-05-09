# Workflow: service status / restart

## Triggers

- "is X running on <host>"
- "restart <service> on <host>"
- "status of <service>"
- "<service> is broken"

## Steps

1. **Confirm sudo scope before restarting**
   - Call `describe_host`. Verify `sudo.scope` includes `systemctl`.
   - If not, you can only do read-only checks (`run_command "systemctl status"`).

2. **Read-only first**
   - `run_command "systemctl status <name> --no-pager"` — exit 0 = active.
   - `run_command "systemctl is-active <name>"` — terse answer.
   - `run_command "journalctl -u <name> -n 50 --no-pager"` — recent log.

3. **Restart only after read-only check**
   - State to user: "Service X is in state Y. Want me to restart?"
   - On user yes: `sudo_run "systemctl restart <name>"`.
   - Re-check status afterward.

4. **Post-restart verify**
   - `run_command "systemctl is-active <name>"` — confirm active.
   - `tail_log path=/var/log/<name>.log follow=true until={"match":"started|listening", "timeout_s":15}`
     if you want to wait for the service to log readiness.

## Pitfalls

- Forgetting `--no-pager` on `systemctl status` / `journalctl` will leave the command waiting in a pager — appears as a hang.
- Restarting a service with active connections may drop user requests; warn the user when restarting on a prod-like host (check sidecar `purpose`).
- `sudo_run "systemctl restart x"` will be rejected if `systemctl` is not in `sudo.scope`. Don't try to work around this; tell the user the host config needs an update.
