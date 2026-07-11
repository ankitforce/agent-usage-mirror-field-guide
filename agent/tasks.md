# Agent Tasks

## Summarize A Review Cycle

Input: one or more completed usage logs.

Output:

- Delegated tasks reviewed.
- Systems touched.
- Approval points found.
- Missing fields.
- One useful pattern.
- One risk pattern.
- One proposed rule change.

## Check A Single Usage Log

Flag a log if it is missing:

- Task.
- Owner.
- Data touched.
- Tools used.
- Output created.
- Approval points.
- Next rule.

## Draft A Rule Change

Use this shape:

`For [task type], the agent may [allowed action] only after [approval/evidence]. It must stop when [condition].`
