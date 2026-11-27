# Issue tracker: Local Markdown

Issues and specs for this repo live as Markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`.
- Specs live at `.scratch/<feature-slug>/spec.md`.
- Implementation tickets are separate files:
  `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`.
- Triage state is recorded as a `Status:` line near the top of each ticket.
  See `triage-labels.md` for the role strings.
- Append comments and conversation history under `## Comments`.

## Publishing and fetching

When a skill says “publish to the issue tracker”, create a file under
`.scratch/<feature-slug>/`, creating the directory if needed.

When fetching a ticket, read the file at the supplied path or locate it
by its issue number within the relevant feature.

## Wayfinding operations

- Map: `.scratch/<effort>/map.md`.
- Child tickets: `.scratch/<effort>/issues/NN-<slug>.md`.
- Record ticket type in a `Type:` line:
  `research`, `prototype`, `grilling`, or `task`.
- Record `Status: open`, `Status: claimed`, or `Status: resolved`.
- Blocking: use a `Blocked by: NN, NN` line. A ticket is unblocked when
  every listed ticket is resolved.
- Frontier: scan the effort's tickets for open, unblocked, unclaimed
  tickets; take the first by number.
- Claim: set `Status: claimed` and save before working.
- Resolve: append the resolution under `## Answer`, set
  `Status: resolved`, and add a named link with a one-line gist to the
  map's Decisions so far.
