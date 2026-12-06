# Handoff comparison and source audit

Reviewed December 5, 2026 (America/Chicago). Baseline: main commit dc136b5bf6c40860add230363cb1baa7d9f30f56. Local index.html Git blob d78bf05951008a96b7ab17c96287785b0f169a17 matches GitHub's current index.html blob exactly.

## Already implemented

- Self-contained HTML with embedded graphics; no external application dependencies or build step.
- Program Overview is the fallback/default section; weekly sections shown independently through hash navigation.
- Overview plus eight dedicated thumbnails with approved 2027 dates; February 15 excluded.
- Dates/times and field availability: Fields 1–3 for Weeks 1–5, Fields 2–3 for Weeks 6–8; correct field diagrams retained.
- Primary Week 1–8 session titles and exact approved developmental focuses.
- English Squares terminology throughout website source.
- Separate weekly Opening (0–5) paragraphs removed; opening rows remain in every weekly timeline and Overview.
- All eight weekly activity assignments and timings match the handoff's curriculum table; total remains 90 minutes.
- Weekly thumbnails show field counts/time and scroll to Baseline session at a glance.
- Club concepts, attacking/defensive lists, approved embedded images, print handlers/styles and responsive CSS retained.

The immediate approved change list in AGENTS.md section 26 is complete. No duplicate implementation needed.

## Differences and outstanding work

See PENDING.md for review findings and decisions awaiting Sean. Notable confirmed text mismatch: Pass and Pressure in Weeks 3–4 carries a Standard/Weeks 1–2 caption. Later technical activities and several Battle Boxes explicitly retain unconfirmed setup/rules/graphics. Those placeholders must not be independently finalized. Some existing detailed suggestions (rondo scoring, throw-in delivery and Week 6 recovering defender) need comparison with Sean's intended version; no automatic corrections made.

## Technical and documentation risks

- main is unprotected and GitHub Pages auto-deploys from main/root. Do not push/merge there without explicit deployment authorization, even documentation.
- Existing README publishing instructions permitted direct main commits and omitted the separate approval gate. Replacement guidance is prepared only on docs/project-handoff.
- Root repository previously held only .nojekyll, README.md and index.html. The complete handoff and supporting documentation are new development-branch files.
- Public repository/Pages content is public; keep player records and confidential administration out of commits. The supplied handoff is being stored as requested.
- Self-contained source is large (~1.65 MB), so tightly scoped edits and comparisons reduce accidental asset corruption.
- Hash selection, print events and embedded-asset behavior need regression checks when changing navigation/architecture.
- Contrast and actual Safari/iPhone coverage require follow-up. No accessibility compliance claim is made.

## What was actually checked in this audit

Read repository metadata, root contents, current main ref and README; matched the local HTML to GitHub's blob SHA; inspected source across all eight weekly titles, exact focuses, dates, times, activity assignments, timeline tables, field availability and unresolved activity text. Read the complete supplied handoff. No website files changed.

Earlier work in this same chat included real browser checks using desktop/mobile viewport sizes, screenshots, graphics loading and live-page checks. This documentation audit did not rerun browser, Safari, physical-device or print tests. Do not treat source inspection as new browser verification.

## Review status

Documentation is on docs/project-handoff for review. Production main and the live website remain unchanged. Merge/deployment requires Sean's explicit authorization.
