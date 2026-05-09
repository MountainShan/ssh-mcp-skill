# Workflow: deploy artifact + restart service

## Triggers

- "deploy X to <host>"
- "push the new build"
- "ship this version"

## Steps

1. **Identify what to deploy**
   - Local artifact path (file, directory, or release tarball).
   - Remote target path (often `/opt/<app>/` or `~/<app>/`).
   - Service to restart afterward (if any).

2. **Pre-flight on the host**
   - `describe_host` to confirm purpose (don't accidentally deploy to a prod-like host without confirming).
   - `stat_file` on the existing artifact to see current version/timestamp.
   - If service-restart is needed, confirm `systemctl` is in `sudo.scope`.

3. **Upload**
   - Single file: `upload local=<path> remote=<path>`.
   - Directory: `upload local=<path> remote=<path> recursive=true`.
   - For atomic swap: upload to `<remote>.new`, then `run_command "mv <remote>.new <remote>"`.

4. **Restart service** (if applicable)
   - `sudo_run "systemctl restart <name>"`.
   - Verify with `run_command "systemctl is-active <name>"`.

5. **Smoke check**
   - `tail_log path=<service-log> follow=true until={"match":"started|ready|listening","timeout_s":30}`.
   - If readiness signal not seen, surface the log tail to the user.

## Pitfalls

- Uploading directly to `<remote>` (not `<remote>.new`) leaves an inconsistent state if the upload is interrupted. Prefer the `.new` + rename pattern for anything > 1 MB.
- Forgetting to restart the service after replacing its binary/config — the running process keeps the old version.
- Permissions: if the target path needs root ownership, you may need to `sudo_run "chown root:root <remote>"`. Confirm `chown` is in `sudo.scope` first.
