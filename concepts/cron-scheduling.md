---
title: Cron Scheduling and Automated Workflows
created: 2026-04-07
updated: 2026-06-13
type: concept
tags: [architecture, cron, automation, scheduling]
sources: [hermes-agent source code analysis 2026-04-07]
confidence: high

---

# Cron Scheduling and Automated Workflows

## Design Principles

Hermes has built-in Cron scheduler, supporting **natural language scheduled tasks**, can automatically execute repetitive work and push results to any platform.

## Cron Tool

The `cronjob` tool provides a unified interface for managing scheduled tasks via actions: `create`, `list`, `update`, `pause`, `resume`, and `remove`.

Each task accepts a natural language or cron expression schedule, a prompt describing the work, and an optional delivery target for pushing results.

See [[cron-scheduling-implementation]] for full tool signature and internals.

## Scheduler

The scheduler uses a **module-level function** architecture (not class), driven by Gateway calling `tick()` every 60 seconds. It loads jobs from `jobs.json`, checks which are due, and executes them by spinning up a dedicated Agent instance.

See [[cron-scheduling-implementation]] for full scheduler code and task data structure.

## Usage Examples

```python
# Create daily report task
cronjob(
    action="create",
    name="daily-report",
    prompt="Generate today's work summary report, including completed tasks, todos and tomorrow's plan",
    schedule="0 18 * * *",  # Daily at 18:00
    deliver="telegram",
)

# Create hourly check task
cronjob(
    action="create",
    name="hourly-check",
    prompt="Check server status, send alert if abnormal",
    schedule="every 1h",
    deliver="origin",
)

# Create one-time task
cronjob(
    action="create",
    name="backup-database",
    prompt="Backup database and upload to cloud storage",
    schedule="2026-04-08T02:00:00",  # ISO time
    deliver="local",
)
```

## Gateway Integration

```bash
# Start Gateway (includes scheduler)
hermes gateway start

# Gateway calls scheduler.tick() every 60 seconds
# Scheduler has no independent event loop, driven by Gateway
```

## Advantages Analysis

### Comparison with Other Agent Frameworks

| Feature | Hermes | Claude Code | Cursor |
|------|--------|-------------|--------|
| Built-in scheduler | ✅ | ❌ | ❌ |
| Natural language scheduling | ✅ | ❌ | ❌ |
| Multi-platform delivery | ✅ 14 platforms | ❌ | ❌ |
| Cron expressions | ✅ | ❌ | ❌ |
| Relative time | ✅ "30m", "every 2h" | ❌ | ❌ |
| Task management | ✅ CLI/Gateway | ❌ | ❌ |

## Related Pages

- [[cron-scheduling-implementation]] — Full implementation details (tool, scheduler, delivery)
- [[messaging-gateway-architecture]] — Gateway drives scheduler tick() loop
- [[hook-system-architecture]] — Gateway event hooks and Cron task collaboration
- [[gateway-session-management]] — Session origin for Cron delivery routing
