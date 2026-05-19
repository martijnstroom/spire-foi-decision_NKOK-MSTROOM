# Spire — NWO Faculty of Impact 2026 — Decision Tool

Working analysis of whether Spire should pursue NWO's Faculty of Impact 2026 grant. Internal decision tool, shared as a public web page for ease of access.

**Live view:** once GitHub Pages is enabled, this is served at
`https://<your-github-username>.github.io/spire-foi-decision/`

## What this is

A single-page interactive decision tool covering:

- Major Go / No-Go tiebreakers (revenue freeze, IP terms, UM contract construction)
- What FoI is, what it isn't, and the direct consequences of committing
- All open issues (strategic + procedural) with expandable detail
- Supervisor options (Brounen / Eichholtz / Kok with COI note)
- This week's decision sequence
- Expected active-time-per-stage table
- Mermaid Gantt timeline through to spin-out launch in 2029
- Effort · likelihood · benefit comparison vs. Take-off and Preparing for Tomorrow
- Application form structure + links to all official NWO documents

## Files

- `index.html` — the tool itself, self-contained except for the Mermaid CDN load for the timeline.

## Updating

Edit `index.html` locally, commit, push. GitHub Pages redeploys within ~1 minute.

## Notes

- Loads Mermaid from `cdn.jsdelivr.net` at runtime — needs internet to render the timeline.
- All other content is inline.
- Source working drafts (proposal sections, BOTTLENECKS register, GO/NO-GO assessment, CV, email drafts) live in the parent `NWO Grant/` folder and are **not** included in this public repo.
