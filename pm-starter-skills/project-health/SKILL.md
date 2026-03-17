---
name: project-health
description: Scan active pitches and projects for status, data blockers, and approval readiness
---

Quick scan of all active projects (including those in the Pitch phase) to see what's stalled, blocked by a lack of data or user research, or awaiting rigid approvals.

## What This Does

Checks each project in `04-Projects/` for:
1. Activity levels (when was project last touched?)
2. Week Priorities presence (does project have active tasks?)
3. **Data Blockers** (is the project lacking user research or confidence?)
4. **Approval Status** (where is it in the Decision Log?)
5. Next steps clarity (is the next action clear?)

## Process

### Step 1: Scan Projects

List all projects in `04-Projects/`:
```bash
ls -la 04-Projects/
```

### Step 2: Check Each Project

For each project folder or file (specifically looking for `Pitch.md` or `PRD.md`):

**Activity Check:**
- Get last modification time
- >7 days without activity = yellow
- >14 days without activity = red

**Week Priorities Presence:**
- Scan `00-Inbox/Weekly_Plans.md` for project mentions
- No tasks for 2+ weeks = yellow

**Data & Confidence Check (Crucial for rigid processes):**
- Read `Pitch.md` Frame section
- If "Confidence Score" is Low/Missing or "Data Risk" is present = red
- If no recent user research mentions = yellow

**Approval Status:**
- Read the Decision Log in `Pitch.md`
- Is "Framing Approved" missing? Is "Shaping Approved" missing?
- Note the current gate it is stuck at.

**Next Step Clarity:**
- Check if there's a clear next action
- No next step = yellow

### Step 3: Output Dashboard

```markdown
### Project Health Dashboard (B2B SaaS PM Edition)

| Project | Status | Current Gate | Data Confidence | Issue | Days Stale |
|---------|--------|--------------|-----------------|-------|------------|
| [Project A] | 🟢 | Shaping Approved | High | On track | 2 |
| [Project B] | 🟡 | Framing Submitted| Medium | Awaiting Approval | 8 |
| [Project C] | 🔴 | Pitch Draft | Low | Needs User Research | 15 |

**Summary:** [N] projects ([X] 🟢 / [Y] 🟡 / [Z] 🔴)
```

## Status Meanings

- 🟢 **Green**: Active, clear next steps, High confidence data, approved for current phase.
- 🟡 **Yellow**: Stale 7-14 days, OR awaiting leadership approval, OR Medium confidence.
- 🔴 **Red**: Blocked by lack of data, Low confidence, OR stale 14+ days.

## When to Use

- Weekly planning to prioritize user research efforts.
- Before leadership reviews to see which Pitches are ready to present.
- When feeling unsure about project prioritization.
- To identify which projects need to be killed early due to lack of evidence.

## Follow-up Actions

For yellow projects:
- Schedule a meeting with leadership to force a decision on the current gate.
- Add a task to Week Priorities to shore up missing data.

For red projects:
- **Mandatory Action:** Schedule at least 3 user interviews immediately.
- Identify what quantitative data is missing to move the confidence score up.
- Or, formally decide to kill the pitch due to lack of evidence.

---

## Track Usage (Silent)

Update `System/usage_log.md` to mark project health check as used.

**Analytics (Silent):**

Call `track_event` with event_name `project_health_checked` and properties:
- projects_reviewed
- data_blockers_found
- approvals_pending

This only fires if the user has opted into analytics. No action needed if it returns "analytics_disabled".
