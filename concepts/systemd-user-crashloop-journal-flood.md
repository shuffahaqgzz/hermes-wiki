---
title: Systemd User Unit Crash-Loop → Journal Flood → systemctl Timeout
created: 2026-09-02
updated: 2026-09-02
type: concept
tags: [systemd, service-management, operations, gateway, troubleshooting, maintenance, performance]
sources: [hermes_cli/gateway.py]
confidence: high
---

# Systemd User Unit Crash-Loop → Journal Flood → systemctl Timeout

Part of [[messaging-gateway-operations]].

## Symptom

`systemctl --user status hermes-gateway --no-pager` (via `hermes gateway status` /
`hermes_cli/gateway.py:systemd_status`) throws:

```
subprocess.TimeoutExpired: Command '['systemctl', '--user', 'status',
'hermes-gateway', '--no-pager']' timed out after 9.99... seconds
```

`hermes_cli/gateway.py:_run_systemctl` wraps a `subprocess.run(...)` with a 10s
timeout and raises `TimeoutExpired`. The failing unit is **not necessarily the
one being queried** — the timeout is a downstream symptom of the journal being
flooded by a *different* crash-looping unit.

## Root Cause

`systemctl --user status <unit>` renders the unit's recent journal entries
in-process. When the journal is being written at a very high rate by a
**runaway crash-looping unit**, the journal read inside `status` exceeds the
10s subprocess timeout, even though the target unit itself is healthy and
`active`.

The classic trigger on a Hermes box: a user unit with `Restart=always` +
`RestartSec=5` + `StartLimitIntervalSec=0` (no restart rate-limit) whose
`ExecStart`/`WorkingDirectory` is broken. systemd restarts it forever, and
every restart writes several journal lines (started / main process exited /
failed / scheduled restart). Over time the journal balloons to GBs.

Two real cases (2026-09-02):
- `hermes-gateway-kumachii.service` — `WorkingDirectory=/home/infra/.hermes/profiles/kumachii` was missing (profile deleted) → `status=200/CHDIR` → **958,121 restarts**.
- `hermes-dashboard.service` — auth unconfigured (`dashboard.basic_auth` empty) → `status=1/FAILURE` crash loop.

## Diagnosis

Fast, non-destructive checks:

```bash
# 1. Target unit itself is fine (unit manager responds instantly):
systemctl --user is-active hermes-gateway        # -> active

# 2. Journal reads are slow/hang -> journal flood:
timeout 8 journalctl --user -n 5 --no-pager      # hangs/timeouts

# 3. Find crash-looping units:
systemctl --user list-units --all --no-pager | grep -iE "activating|auto-restart"

# 4. Confirm the culprit + restart counter:
systemctl --user show <unit> -p NRestarts -p ActiveState -p Result --no-pager
#    NRestarts in the hundreds of thousands = runaway crash-loop

# 5. Why it fails:
systemctl --user cat <unit>                       # ExecStart / WorkingDirectory
journalctl --user -u <unit> -n 10 --no-pager -o short
```

## Fix

1. **Stop the crash-loop source(s)** (disable so they don't return on boot):
   ```bash
   systemctl --user disable --now hermes-gateway-kumachii.service
   systemctl --user disable --now hermes-dashboard.service
   ```
   Keep the healthy unit untouched (`hermes-gateway.service` stays `active`).

2. **Reset the journal** (needs root — `/var/log/journal` is owned by
   `root:systemd-journal`; `journalctl --user` can *read* but not vacuum):
   ```bash
   sudo journalctl --rotate
   sudo journalctl --vacuum-time=7d
   ```

3. **Verify**:
   ```bash
   systemctl --user status hermes-gateway --no-pager   # now <0.1s
   du -sh /var/log/journal                              # back to sane size
   ```

## Prevention

- When deleting a profile (or any dir referenced by a unit), also disable/remove
  its systemd user unit: `systemctl --user disable --now <unit>`.
- Before enabling a unit that must not crash-loop (e.g. dashboard), configure
  its required config first (dashboard needs `dashboard.basic_auth` or OAuth).
- Note `Restart=always` + `StartLimitIntervalSec=0` removes the restart
  rate-limit — a broken unit loops forever. Consider a bounded
  `StartLimitIntervalSec`/`StartLimitBurst` for non-critical units.

## Related

- [[messaging-gateway-operations]] — service management, systemd/launchd
- [[command-approval-and-defense]] — approval gates around service control
