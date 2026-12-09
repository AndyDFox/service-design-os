# Service Design OS

Store service design work as linked, evidence-backed records, so service maps, canvases and opportunity backlogs become a living part of the service, not one-off decks.

**Status:** a method and documentation, not software. Concept stage, data model v0.3.
**Author:** Andy Fox

## The problem

Service design work (research findings, journeys, backstage processes, opportunities) usually ends up in Miro boards, PDFs and slide decks. These take a lot of effort to build and update, go out of date fast and are hard to build on. The service keeps changing, but its design evidence stays frozen.

## The approach

- Store the work as a knowledgebase - **linked records**: one Markdown file per record, with structured fields at the top. Alternatively this could be driven from Sharepoint Lists.
- People do the analysis, with or without AI. **People decide what's true.**
- An app pulls the records together into **living outputs** such as service maps and opportunity backlogs. Apps can be created manually, using Claude Code, or using a MS Power App.
- The files live in the **client's or consultancy's own environment**: SharePoint, Google Drive, a Git repo or a shared drive.
- The knowledgebase and service model can be integrated into a service codebase once a digital service / tool is developed.
- The client / service team can use and update it after the consultant leaves.

More detail: [docs/idea.md](docs/idea.md)

## The data model in one minute

Four layers, plus scenarios for current and future state:

| Layer | Question it answers | Main records |
| --- | --- | --- |
| Evidence | What do we know, and how? | Source, Evidence, Insight |
| Frontstage | Who is it for, and what do they go through? | Persona, Need, Journey, Stage, Step, Touchpoint |
| Backstage | What makes it happen? | System, Team, Process, Policy, Organisation |
| Problem to response | What are we doing about it? | Pain point, Opportunity, Assumption, Solution, Metric |
| Scenarios | Is this how it works today, or how it could work? | Scenario |

- Every claim traces **back to evidence** and **forward to action**: pain point → opportunity → solution → metric.
- **Journey steps** are the anchor most records attach to.
- **Future scenarios** hold only what changes, linked to the current records they replace.

Full specification: [docs/data-model.md](docs/data-model.md)

## What a record looks like

```markdown
---
id: PP-014
type: pain_point
title: Customer chases claim status by phone
status: validated
scenarios: [SCN-01]
severity: 4
persona: [PER-01]
step: STEP-07
evidence: [EV-03, EV-11]
causes: [SYS-02, TM-03]
created_by: ai:transcript-synthesis
reviewed_by: product-owner
created: 2026-11-16
updated: 2026-12-09
schema_version: "0.3"
---
Claimants ring repeatedly to check whether the loss adjuster has been booked.
```

## Key rules

- Nothing is validated without a link to evidence. Future records link to evidence or an assumption.
- AI creates and edits **drafts only**. A person promotes a record to validated.
- Nothing is deleted. Records are retired with a reason.
- **No personal data.** Participants are codes (P07). Contacts are roles, never names.

## Repository structure

```
docs/
  idea.md            The problem, method and intended outcomes
  data-model.md      Full data model specification (v0.3)
templates/           One template per record type
examples/
  fernleigh-home-insurance/   A fictional worked example, stored as real records
.github/
  copilot-instructions.md     Rules for AI assistants creating or editing records
CHANGELOG.md
LICENSE.md
```

## Using it

1. Create a `records/` folder in your own environment.
2. For each new record, copy the matching file from `templates/` into `records/<folder>/<ID>.md`.
3. Fill in the fields. Link to other records by ID, for example `EV-03`.
4. Point your AI assistant (Copilot, Claude or similar) at the folder and at `docs/data-model.md`.

## Open decisions

See the end of [docs/data-model.md](docs/data-model.md#open-decisions).

## Licence

[CC BY 4.0](LICENSE.md). You can use and adapt this method, including commercially, as long as you credit the source.

All organisations, people and data in the examples are fictional.
