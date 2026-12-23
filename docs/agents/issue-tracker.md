# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues on `palebluebytes/cms`.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues. External PRs are
those whose author association is `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR` or `NONE`; skip `OWNER`,
`MEMBER` and `COLLABORATOR`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either:
look it up as a PR first, then as an issue.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read the issue with its labels and comments.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue. Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies** — the canonical, UI-visible representation. Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (scoped to its sub-issues / task list), drop any with an open blocker (a native dependency, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: assign the ticket to the driving dev — the session's first write.
- **Resolve**: comment the answer, close the ticket, then append a context pointer (gist + link) to the map's Decisions-so-far.
