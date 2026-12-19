# Project management conventions

## Objectives

Maintain a reliable overview of ongoing work across engineering, research, infrastructure,
leadership, and personal initiatives. The portfolio should make it easy to identify outcomes,
resume work after a pause, and communicate accomplishments without duplicating existing project
management systems.

## Tracking structure

The intended arrangement is:

| Location | Purpose |
| --- | --- |
| Public account-level Portfolio Project | High-level public initiatives, milestones, and progress |
| Private account-level Personal Operations Project | Comprehensive priorities, dependencies, and private work |
| Profile repository issues | Cross-cutting project records and public initiatives without another natural home |
| Individual project repositories | Implementation issues, research milestones, decisions, and technical documentation |
| Personal task system | Day-to-day actions and commitments that do not require repository tracking |

A suitable public issue may be linked to both Projects; it remains a single issue. A private
Project may additionally reference private issues. Do not duplicate detailed issue lists across
repositories or maintain a manually synchronized portfolio table when the Project can supply the
view. The profile README is intentionally curated rather than exhaustive.

The Projects and their fields are proposed here; their actual creation and configuration require
separate authorization.

## Project records

A project is an identifiable outcome requiring coordinated work, not merely a single task.
Create a portfolio-level record only when it provides a useful overview or captures an outcome
that is not already tracked adequately. Use or link the existing source of truth wherever
possible.

A project record should capture:

- Objective and scope, including what completion means.
- Current status and the most recent meaningful milestone.
- Immediate next action, if known.
- Dependencies or blockers, if relevant and appropriate to disclose.
- Links to supporting repositories, issues, documentation, or other evidence.

Use the following Markdown structure as a starting point for a public project issue:

```markdown
## Objective

## Current status and accomplishments

## Next milestone

## Dependencies or blockers

## References
```

Omit sections that are not relevant. Do not put private details into a public issue.

## Status and fields

Use a small set of statuses consistently:

| Status | Meaning |
| --- | --- |
| Backlog | Identified, but not currently scheduled or ready |
| Ready | Scope and next action are sufficiently clear to begin |
| In Progress | Receiving active attention |
| Waiting | Dependent on an expected response, decision, or external event |
| Blocked | Cannot proceed until a material obstacle is resolved |
| Done | The defined outcome has been achieved and verified |

An ongoing project may contain completed milestones. A paused project should not be labeled
In Progress merely because some implementation exists. If status is uncertain, acknowledge
that uncertainty and establish the next verification step rather than guessing.

Start with Status and Area. Add Priority and a target date only when they support decisions.
Keep the next action in the issue body instead of maintaining it in multiple locations. Useful
areas include Academic, Research, Infrastructure, Software, Leadership, Professional, and
Personal. Public views should not reveal sensitive priorities or obligations.

## Review and maintenance

Periodically review the active portfolio, preferably during an existing planning routine:

1. Confirm that listed projects remain relevant and their statuses reflect actual progress.
2. Record recent accomplishments and close only outcomes that are genuinely complete.
3. Identify the immediate next action or blocker for each project receiving attention.
4. Reconcile relevant existing repository issues before creating additional ones.
5. Recheck disclosure boundaries and make public changes only when worth communicating.

Useful Project views include the full portfolio, current focus, outstanding blockers, and
grouping by area. Start with manual review and add automation only when it solves an observed
problem. Keep the number of simultaneous active projects manageable.

## Public presentation

The README is an introduction for visitors. Feature representative projects and demonstrated
capabilities, link to public evidence, and describe in-progress work honestly. The public
Portfolio Project can provide the more detailed roadmap. Neither should claim completion,
test results, or capabilities that have not been established.

See the [portfolio information policy](portfolio-policy.md) before publication.
