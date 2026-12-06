# Iowa United FC Coaching Academy

Permanent Iowa United FC coaching resource owned by Sean Huston, Technical Director.

Live site: https://huston345.github.io/iufc-coaching-academy/

## Standing instructions

Read [AGENTS.md](AGENTS.md) before work. Discussion does not authorize edits. Implementation does not authorize deployment. Sean must explicitly approve production deployment. Do not push or merge into `main` without that authorization: GitHub Pages automatically deploys it, including documentation-only commits.

## Implementation

The root `index.html` is a self-contained HTML manual with embedded graphics, inline CSS and JavaScript. `.nojekyll` serves it without Jekyll transformation. There is no package installation or build step. Preserve offline behavior, print styles, existing assets and navigation.

Production currently uses GitHub Pages, `main`, `/ (root)`, and the default HTTPS github.io domain. No paid services or custom domain are required.

## Development and review

1. Read the standing guidance, approved curriculum and pending decisions.
2. Inspect the current source and create a development branch from current `main`.
3. Implement only Sean's approved scope. Do not invent unresolved rules or diagrams.
4. Preview with an available local static HTTP server; open its localhost URL in a browser. No application build is required.
5. Compare unrelated activity text, graphics and timings with the base version.
6. Verify Overview and Weeks 1–8, dates, field reservations, 90-minute schedule, graphics, links, baseline-summary scrolling, mobile overflow and console errors. Report actual browser/device coverage. Test Safari/iPhone when available; viewport emulation alone is not Safari testing.
7. Present the result for review. A draft pull request is suitable. Do not merge or deploy until Sean explicitly authorizes it.

## Publishing after explicit approval

Merge the reviewed branch into `main` only after deployment authorization. Alternatively, upload the approved `index.html` to the root on `main` only when that direct publication was expressly approved. Wait for the matching Pages build/deployment to succeed; open the live site and verify the deployed content and affected interactions. Record approval, commit, tests and deployment in CHANGELOG.md. A change requested after review needs its own appropriate verification.

To restore an earlier version, prepare a known-good file from GitHub History on a development branch, review/test it, and obtain explicit approval before publishing the rollback. Keep owner/repository unchanged to preserve the public URL.

## Documentation

- [AGENTS.md](AGENTS.md): Sean's complete standing handoff and approval workflow.
- [CURRICULUM.md](CURRICULUM.md): approved schedule and curriculum reference.
- [PENDING.md](PENDING.md): unresolved decisions and review findings; not implementation authorization.
- [CHANGELOG.md](CHANGELOG.md): known implemented changes and documentation history.
- [AUDIT.md](AUDIT.md): current source review, evidence and test limits.

Documentation on a development branch is not yet part of production `main`. Merging even documentation triggers Pages and requires Sean's explicit authorization under AGENTS.md.
