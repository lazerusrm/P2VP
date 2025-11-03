# TrackR Task Locks

**Purpose:** Coordinate work across multiple agents to prevent conflicts

**Last Updated:** 2025-11-03T00:00:00Z

---

## Lock Format

```
[TASK-ID] | [AGENT-NAME] | [START-TIME] | [EST-DURATION] | [STATUS]
```

**Status Values:**
- `IN_PROGRESS` - Currently being worked on
- `BLOCKED` - Work paused due to blocker (agent still owns lock)
- `COMPLETED` - Task finished successfully
- `FAILED` - Task abandoned/failed
- `EXPIRED` - Lock expired (can be claimed by any agent)

---

## Active Locks

FOUND-001 | Agent-Foundation | 2025-11-03T10:30:00Z | 2h | IN_PROGRESS

---

## Lock Expiry Rules

- Lock expires after: **START_TIME + (2 × EST_DURATION)**
- Example: 4h task locked at 10:00 expires at 18:00 (10:00 + 8h)
- Any agent may claim an expired lock
- Agent claiming expired lock MUST review existing work in `docs/progress/[TASK-ID].md`

---

## How to Lock a Task

**Before starting ANY work:**

1. Check this file to ensure task is not locked (or lock is expired)
2. Verify dependencies are complete (check WORK_QUEUE.md)
3. Add your lock entry:
   ```
   TASK-ID | Your-Agent-Name | 2025-11-03T14:30:00Z | 4h | IN_PROGRESS
   ```
4. Commit immediately: `git commit -m "Lock TASK-ID for work"`
5. Pull latest before locking to avoid race conditions

**While working:**
- Update `docs/progress/TASK-ID.md` every 30 minutes
- If blocked, change status to `BLOCKED` and document why

**When complete:**
1. Change status to `COMPLETED` with completion time:
   ```
   TASK-ID | Your-Agent-Name | 2025-11-03T18:45:00Z | 4h15m | COMPLETED
   ```
2. Commit: `git commit -m "[TASK-ID] Complete: description"`
3. Update WORK_QUEUE.md (change ⬜ to ✅)

**If abandoning:**
1. Change status to `FAILED` with reason in progress file
2. Create `docs/issues/TASK-ID.md` explaining the problem
3. Allow other agents to take over

---

## Completed Tasks

*Completed tasks will be moved here for reference*

---

## Example Lock Entry

```
FOUND-001 | Agent-Alpha-7 | 2025-11-03T10:00:00Z | 2h | IN_PROGRESS
```

This means:
- Agent-Alpha-7 is working on FOUND-001
- Started at 10:00 UTC
- Estimated 2 hours
- Lock expires at 14:00 UTC (10:00 + 4h)
- Currently in progress

---

## Conflict Resolution

If two agents lock simultaneously:
1. First commit to main branch wins
2. Second agent should `git pull`, see the conflict
3. Second agent unlocks and chooses different task
4. Use `git pull --rebase` before locking to minimize conflicts

---

## Lock History

Format: `TASK-ID | AGENT | COMPLETED-TIME | DURATION | NOTES`

*History will accumulate here as tasks complete*

