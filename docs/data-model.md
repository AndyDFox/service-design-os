# Service Design OS: data model v0.3

## Purpose and principles

The model holds everything continuous discovery work for a service produces as linked records, so any claim can be traced back to evidence and forward to action. It is storage-agnostic: each record is one plain-text Markdown file, with structured fields at the top and free text below, so it runs in SharePoint, Google Drive, a Git repo or a file share. The files are the source of truth; any index or cache the app builds can be rebuilt from them.

1. **Evidence first.** Nothing is validated without a link to at least one evidence item.
2. **Front to back.** Backstage parts (systems, teams, processes, policies) are first-class records, not lane text.
3. **Reusable, not copied.** A persona, system or pain point exists once and is linked from many journeys.
4. **Separate observation from interpretation.** Evidence is what was seen or said; insights, problems and opportunities are interpretations.
5. **Safe for non-experts.** Required fields, statuses and templates guide a product owner; AI creates drafts only.
6. **Grows over time.** Records are added and retired, never silently overwritten. History lives in the platform's version control.
7. **Small core, optional extensions.** Eighteen core entities cover most engagements; six optional ones (organisation, contact, relationship, process, policy, goal) are switched on per client.
8. **Current and future side by side.** One current scenario and any number of future scenarios share the same records. A future scenario holds only what changes.

## Changes in v0.3

- **Current and future state:** new core entity, Scenario. There is one current scenario and any number of future scenarios (an emerging vision, options, the agreed future). See "Scenarios: current and future state".
- **Future scenarios store only what changes:** new or different records, with `replaces` links to the current records they supersede. Everything else carries over from current.
- **Future records from day one:** a future record must link to evidence or an assumption, so Assumption is now core.
- **Common fields:** every record gains `scenarios`, plus optional `replaces` and `introduced_by` (a solution).
- **Journey:** the `state` field is replaced by scenario membership; "scenario or trigger" is now just "trigger".
- **Phase:** recorded on the scenario as "phase raised in", not built into the structure, because phase names vary by client.

## Changes in v0.2

- **Storage format:** records are Markdown files with structured fields at the top (YAML frontmatter), not JSON. Many roles (user researchers, product owners, business analysts, service designers, delivery managers) will read and edit the records, and prose fields such as quotes and problem statements are easier to work with as plain text.
- **Editing routes:** app forms first, AI for bulk changes, direct file editing as a fallback. See "Storage and editing".
- **Validation:** files edited directly are checked on the next health check.
- **Templates:** one template file per entity type.

## Overview

The model has four layers. Evidence sits underneath everything; the problem-to-response chain runs left to right and is anchored to journey steps above and backstage causes below.

**Every decision traces back to evidence**

```mermaid
flowchart TB
  subgraph FS["Frontstage: who and where"]
    direction LR
    persona[Persona]
    need[Need]
    journey[Journey] --> stage[Stage] --> step["<b>Step</b>"] --> stepexp[Step experience]
    touchpoint[Touchpoint]
  end

  subgraph EV["Evidence: what we know"]
    direction LR
    source[Source] --> evidence["<b>Evidence</b>"] --> insight[Insight]
  end

  subgraph PR["Problem to response: what we do"]
    direction LR
    pain[Pain point] --> opp[Opportunity] --> assumption[Assumption] --> solution[Solution] --> metric[Metric]
  end

  subgraph BS["Backstage: what makes it happen"]
    direction LR
    system[System]
    team[Team]
    process[Process]
    policy[Policy]
    org[Organisation] --> contact[Contact]
    relationship[Relationship]
  end

  FS ~~~ EV
  EV -- evidences --> PR
  PR <-- causes --- BS

  classDef opt stroke-dasharray: 4 3
  classDef main stroke-width:2px
  class process,policy,org,contact,relationship opt
  class evidence main
```

*Pain points, evidence and solutions all attach to a journey step. Dashed boxes are optional. Evidence and insights evidence pain points; backstage records cause them.*

Read it bottom to top for why something is a problem, and left to right for what is being done about it.

## Frontstage entities

These describe who the service is for and what they go through. Journeys are built from stages and steps; everything else attaches to a step.

| Entity | What it is | Key fields | Core? |
| --- | --- | --- | --- |
| Persona | A need-based segment, not a demographic | name, summary, goals, context, behaviours, segment size | Core |
| Need | What a persona is trying to achieve, in their words (JTBD style) | statement ("When… I want… so I can…"), type (functional, emotional, social), importance | Core |
| Journey | An end-to-end experience for one or more personas | name, level (L0, L1, L2), trigger, scenarios, parent journey, owner, headline metric | Core |
| Stage | A major phase of a journey | name, order, purpose | Core |
| Step | A single moment inside a stage; the anchor for most records | name, order, route (main or a named alternative), next steps (for branches), attachments | Core |
| Step experience | What one persona does and feels at one step | step, persona, action, thoughts, emotion score (-2 to +2) | Core (shown only when a journey has two or more personas) |
| Touchpoint | Where the persona meets the service at a step | name, channel (web, app, phone, branch, letter, email), type (digital, human, physical evidence), owner team | Core |

A journey level follows: L0 lifecycle, L1 macro journey, L2 micro journey. A step can link to a child journey to drill down. Steps on an alternative route (for example, claim declined) carry the route name; the main route is the default. The journey owner is the role or team responsible for keeping it current after handover.

## Evidence entities

Evidence is the foundation: every interpretation above it must point back here.

| Entity | What it is | Key fields | Core? |
| --- | --- | --- | --- |
| Source | Where evidence came from | type (interview, survey, analytics, call log, complaint, workshop, desk research, stakeholder), date, method, sample size, owner, location of raw data, contains personal data (yes/no) | Core |
| Evidence | One observation, quote or data point taken from a source | type (quote, observation, data point), text or value, source, step, persona, participant code (never a name) | Core |
| Insight | An interpretation that explains a pattern across evidence | statement, type (finding, behaviour, motivation, gain), confidence (low, medium, high), evidence links (at least two for medium or high) | Core |

**Confidence rule:** low = one source or assumption; medium = two or more evidence items; high = two or more source types agree (for example interviews and analytics).

**Staleness rule:** an insight whose newest evidence is older than 12 months is flagged for review. The threshold is set per client.

## Backstage entities

Backstage records explain why the frontstage behaves as it does, and they are reused across every journey.

| Entity | What it is | Key fields | Core? |
| --- | --- | --- | --- |
| System | A technology the service depends on | name, type (CRM, policy admin, payments, website, telephony, booking tool), boundary (internal, external), owner team or owning organisation, vendor, data held, known constraints, lifecycle (live, replacing, retiring) | Core |
| Team | An internal group of people who deliver part of the service | name, function, size, decision rights | Core |
| Organisation | An external organisation that affects the core service | name, role (partner, supplier, broker, regulator, community, other provider), influence, interest | Optional (ecosystem module) |
| Contact | A role within an organisation (never a named person) | role, organisation, responsibilities | Optional (ecosystem module) |
| Relationship | A link between two backstage records, for ecosystem maps | from, to (organisation, contact, team, system or process), type (money, information, service, dependency, regulation), direction, notes | Optional (ecosystem module) |
| Process | A sequence that supports a step | name, boundary (internal, external), owner team or owning organisation, trigger, systems used, SLA, manual or automated | Optional |
| Policy | A rule, regulation or business policy that shapes the service | name, boundary (internal, external), issuing organisation, source reference, constraint it creates | Optional |

With these in place you can ask questions across journeys, for example: which pain points involve the claims system, or which steps depend on a partner team.

**Ecosystem:** everything outside the core service that affects it. That means external organisations and their contacts, plus any system, process or policy whose boundary is external.

- **Stored precisely.** Each relationship links an external record to the internal team or system it actually touches, for example the loss adjuster's scheduling process sends visit dates by email to the claims team.
- **Viewed at two levels.** The ecosystem view can collapse every internal record into one core service node for leadership, or expand it to show where each link lands.
- **One data set.** The ecosystem view is a filter over the same records as the blueprint, so nothing is entered twice.
- **Contacts are optional.** They record roles only, never named individuals, so the model holds no personal data and does not date when people move on.

## Problem to response entities

This layer turns evidence into decisions, in a fixed order: pain point, then opportunity, then solution. Every opportunity must state the problem it solves and its evidence, which stops teams jumping from a quote to a feature.

| Entity | What it is | Key fields | Core? |
| --- | --- | --- | --- |
| Pain point | A specific friction a persona experiences at a step | description, severity (1 to 5), frequency, persona, step, causes (systems, teams, organisations, processes, policies), evidence links | Core |
| Opportunity | A problem worth solving: a problem statement plus a "How might we…" | problem statement ("\[Persona\] needs \[need\] because \[cause\], which leads to \[impact\]"), how might we, needs, pain points, impact on customer and business, confidence, scope (step, journey, cross-journey), value score, effort score, priority, status | Core |
| Assumption | A belief behind an opportunity or solution that has not been proven | statement, risk if wrong (high, medium, low), evidence strength, test plan, result | Core |
| Solution | A change or experiment that responds to an opportunity | name, type (feature, process change, policy change, content, experiment), opportunities, steps, systems affected, owner, delivery status, backlog reference (Jira, Azure DevOps) | Core |

**Prioritisation:** opportunities are scored on value (customer impact, business impact, strength of evidence) and effort. Weights are configurable per client, so the matrix matches how they already decide.

## Goals and metrics

Goals tie the work to what leadership already cares about; metrics show whether a solution worked.

| Entity | What it is | Key fields | Core? |
| --- | --- | --- | --- |
| Goal | An organisational outcome the work supports | statement, owner, time frame, strategic theme | Optional |
| Metric | A measure at journey or step level | name, type (customer, operational, financial), definition, baseline, target, current value, data source, date measured, journey or step | Core |

A metric can sit on a step (call volume at "report damage"), a journey (claim satisfaction) or a goal (cost to serve). Solutions link to the metrics they are expected to move, so impact can be checked after release.

## Scenarios: current and future state

A scenario is one version of the service: how it works today, or how it could or will work. Records belong to one or more scenarios.

| Entity | What it is | Key fields | Core? |
| --- | --- | --- | --- |
| Scenario | A version of the service, current or future | name, type (current, future), status (emerging, option, preferred, agreed, discarded), phase raised in, description, owner | Core |

**How it works**

- **One current scenario.** Everything learned about the service as it is today belongs here.
- **Any number of future scenarios.** An emerging vision, competing options, or the agreed future.
- **Future scenarios hold only what changes.** A future scenario contains the records that are new or different. A record that replaces a current one links to it with `replaces`. Everything else carries over from current, so a future view is current, plus additions, minus anything replaced.
- **Future records exist from day one.** A future record does not need a solution behind it (`introduced_by` is optional), but it must link to evidence or an assumption.
- **Moving into current.** When a change goes live, its records join the current scenario, and the records they replace are retired with the reason "replaced by" plus the new ID.
- **Discarded options are kept**, with status discarded and a reason, so the team can see why an option was not taken forward.

**How scenarios are used by phase** (phase names vary by client; this uses discovery, alpha, beta, live)

| Phase | Scenarios | Typical detail |
| --- | --- | --- |
| Discovery | One current; one emerging future, mostly assumption-based | High-level current and future journeys (L0, L1) |
| Alpha | Current plus two or three future options; one becomes preferred | Options compared on the same steps and metrics |
| Beta | Current plus one agreed future; others discarded | More granular future steps (L2), solutions linked to backlog items |
| Live | Shipped changes move into current; new futures start | Metrics show baseline against actual result |

Detail grows through the journey levels already in the model, so no extra mechanism is needed.

## Storage and editing

**File format.** One Markdown file per record, named by its ID (for example `PP-014.md`), in one folder per entity type (for example `pain-points/`).

- **Frontmatter** holds the common fields, short structured fields and links, written as plain IDs (`EV-03`), not tool-specific link syntax.
- **The body** holds long free text: quotes, statements, descriptions and notes.
- **No tool dependency.** Any text editor can open the files. JSON Schema can still validate the frontmatter, and a short script can convert records to JSON if a client needs it.

**Editing routes**, in order of preference:

| Route | Who | Guardrails |
| --- | --- | --- |
| App forms | Everyone, day to day | Fully enforced on save |
| AI (Claude, Copilot or similar) | Bulk changes and drafts from research | Enforced; AI writes drafts only |
| Editing the file directly | Fallback for confident users | Checked on the next health check |

**Templates.** Each entity type has a template file with every field and an example value. Anyone creating a record by hand starts from the template.

## ID prefixes and folders

Each entity type has a fixed ID prefix and folder. Templates for each are in [`templates/`](../templates).

| Entity | ID prefix | Folder | Core? |
| --- | --- | --- | --- |
| Persona | PER | `personas/` | Core |
| Need | NEED | `needs/` | Core |
| Journey | JRN | `journeys/` | Core |
| Stage | STG | `stages/` | Core |
| Step | STEP | `steps/` | Core |
| Step experience | SXP | `step-experiences/` | Core |
| Touchpoint | TP | `touchpoints/` | Core |
| Source | SRC | `sources/` | Core |
| Evidence | EV | `evidence/` | Core |
| Insight | INS | `insights/` | Core |
| System | SYS | `systems/` | Core |
| Team | TM | `teams/` | Core |
| Organisation | ORG | `organisations/` | Optional (ecosystem) |
| Contact | CON | `contacts/` | Optional (ecosystem) |
| Relationship | REL | `relationships/` | Optional (ecosystem) |
| Process | PRC | `processes/` | Optional |
| Policy | POL | `policies/` | Optional |
| Pain point | PP | `pain-points/` | Core |
| Opportunity | OPP | `opportunities/` | Core |
| Assumption | ASM | `assumptions/` | Core |
| Solution | SOL | `solutions/` | Core |
| Goal | GOAL | `goals/` | Optional |
| Metric | MET | `metrics/` | Core |
| Scenario | SCN | `scenarios/` | Core |

## Relationship rules

Each link is stored once, on the record listed in the first column, as a list of IDs. Required links are what the guardrails check.

| Record | Links to | How many | Required? |
| --- | --- | --- | --- |
| Need | Persona | 1 or more | Yes |
| Journey | Persona; parent journey; owner (role or team); headline metric | 1 or more; 0 or 1; 1; 0 or 1 | Persona and owner yes |
| Stage | Journey | 1 | Yes |
| Step | Stage; child journey; next steps | 1; 0 or 1; 0 or more | Stage yes |
| Step experience | Step; persona | 1; 1 | Yes |
| Touchpoint | Step; system; team | 1 or more each | Step yes |
| Evidence | Source; step; persona | 1; 0 or more; 0 or more | Source yes |
| Insight | Evidence; step; persona | 1 or more each | Evidence yes |
| Pain point | Step; persona; evidence or insight; cause (system, team, organisation, process, policy) | 1; 1 or more; 1 or more; 0 or more | Step, persona and evidence yes |
| Opportunity | Pain point; need | 1 or more each | Yes |
| Assumption | Opportunity, solution or future record | 1 or more | Yes |
| Any record | Scenario | 1 or more | Yes |
| Future record | Evidence or assumption; replaced record; introducing solution | 1 or more; 0 or more; 0 or 1 | Evidence or assumption yes |
| Solution | Opportunity; step; system; metric | 1 or more; 0 or more; 0 or more; 0 or more | Opportunity yes |
| Metric | Journey, step or goal | 1 | Yes |
| System, process, policy | Owning organisation | 0 or 1 | Yes when boundary is external |
| Organisation | Journey or step | 0 or more | No |
| Contact | Organisation | 1 | Yes |
| Relationship | From and to (organisation, contact, team, system or process) | 1 each | Yes |
| Opportunity, solution | Goal | 0 or more | No |

Reverse links (for example, all pain points caused by a system) are worked out by the app and AI, not stored, so they can never fall out of step.

## Common fields and guardrails

Every record carries the same envelope, so the app and AI can check, filter and audit anything the same way.

| Field | Purpose | Example |
| --- | --- | --- |
| id | Stable, readable identifier: type prefix plus number | PP-014 (pain point 14) |
| type | Entity type | pain\_point |
| title | Short name shown on cards | Customer chases claim status by phone |
| status | Draft, validated or retired | draft |
| created\_by | Person or AI, with the workflow used | ai:transcript-synthesis |
| reviewed\_by | Person who promoted it from draft | Product owner |
| created, updated | Dates | 2026-11-16 |
| tags | Free classification (channel, region, product) | phone, motor |
| scenarios | Scenarios the record belongs to | SCN-01 |
| replaces | Current records this future record supersedes (optional) | STEP-07 |
| introduced\_by | Solution that brings this future record in (optional) | SOL-02 |
| notes | Free text |  |
| schema\_version | Version of this data model | 0.3 |

**Guardrails the workspace app and AI both enforce**

- Required fields and required links must be filled before a record can be saved.
- AI can only create or edit records with status draft; a person promotes to validated.
- Nothing is deleted. Records are retired with a reason, and links to them stay visible.
- Evidence never holds names or contact details; participants use codes (P07).
- A health check flags orphans (records with no links), duplicates (similar titles), stale insights and unevidenced validated records.
- Files edited directly are validated on the next health check: unreadable frontmatter, missing required fields, broken links, and validated records with no reviewer.
- New records created by hand start from the entity's template.
- Every record belongs to at least one scenario, and there is exactly one current scenario.
- Future records must link to evidence or an assumption; the health check flags any that link to neither.
- When a future record moves into current, the records it replaces are retired with a reason, never deleted.
- Every change is written to a change log: who, when, what, and which workflow.

## Worked example: home insurance claim

One traced chain from a fictional insurer, Fernleigh Home Insurance. All content is invented to test the model.

| ID | Entity | Record |
| --- | --- | --- |
| SRC-01 | Source | 12 customer interviews, claimants with an escape of water claim, Oct 2026 |
| SRC-02 | Source | Contact centre call reasons, 3 months of data |
| EV-03 | Evidence | P07: "I rang four times just to find out if the loss adjuster had been booked." (SRC-01) |
| EV-11 | Evidence | 31% of claim calls are status chasing (SRC-02) |
| INS-02 | Insight | Claimants fill silence with phone calls; no update feels like no progress. Confidence: high (two source types) |
| PP-014 | Pain point | Customer chases claim status by phone. Step: wait for assessment. Severity 4. Cause: SYS-02, TM-03 |
| SYS-02 | System | Claims platform: holds status but has no customer-facing feed |
| TM-03 | Team | Loss adjusting partner: books visits outside the claims platform |
| NEED-04 | Need | When my home is damaged, I want to know what happens next, so I can plan around repairs |
| OPP-05 | Opportunity | Problem: claimants need to know what happens next because status is not shared, which leads to repeat calls and anxiety. How might we keep claimants informed without them having to ask? |
| SOL-02 | Solution | Proactive status updates by SMS at each claim milestone (experiment) |
| MET-04 | Metric | Status calls per claim: baseline 2.6, target 1.0 |
| SCN-01 | Scenario | Current claims service. Type: current |
| SCN-02 | Scenario | Proactive updates. Type: future. Status: emerging. Raised in discovery |
| ASM-01 | Assumption | Claimants will read and trust SMS updates. Risk if wrong: high |
| STEP-12 | Step | Get an SMS when the visit is booked. Scenario: SCN-02. Introduced by SOL-02. Rests on ASM-01 |

The same record as stored, one Markdown file per record (`PP-014.md`):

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
updated: 2026-12-07
schema_version: "0.3"
---
Claimants ring repeatedly to check whether the loss adjuster has been booked.
No update feels like no progress, so they fill the silence with phone calls.
```

## Open decisions

- [ ] Is an employee or staff journey modelled with the same entities, or does it need its own persona type?
- [ ] Do solutions stop at a backlog reference, or does the model track actions and projects too?
- [ ] Are touchpoints reusable records, or fields on a step?
- [ ] What is the default staleness threshold: 6 or 12 months?
- [ ] How are opportunity value and effort weighted by default?
- [ ] Which editing routes (app, AI, direct files) does each client environment support?
- [ ] Does every client environment allow the app to run, or is AI plus direct editing the minimum viable setup?
- [ ] Should a scenario have a horizon (for example next release against target state)? Parked: not needed yet.
- [ ] How should the app show merged current and future views so they are clear to non-experts?
