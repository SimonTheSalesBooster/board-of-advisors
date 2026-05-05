# Ontology .. The Shared Vocabulary of the Board

The board is 15 advisors. Without a shared vocabulary they would each invent their own terms, write to their own files, and the cascade would fragment within a quarter.

The ontology is the contract. Every advisor reads and writes against the same entities, the same lifecycle, the same owners. New advisors plug in by binding to existing types. Old advisors get audited against drift.

This file is the source of truth. SKILL.md references it. Every advisor repo links back here.

---

## Core Entities

| Entity | Definition | Primary Writer | Readers |
|--------|-----------|----------------|---------|
| **Proposal** | A recommended action surfaced by any advisor, not yet approved | Any advisor | Coach, Founder |
| **Decision** | An approved Proposal, logged in Notion with date + owner | Coach (after Founder approval) | All |
| **ActionItem** | A discrete next step with owner + deadline | Any advisor | Coach, Founder |
| **OneThing** | The single highest-priority action for today | Coach (sole writer) | Founder |
| **Agreement** | 3+ advisors aligned on a direction (Strong / Clear / Emerging) | Coach (computes) | All |
| **Conflict** | Two or more advisors disagreeing, requires Founder | Coach (computes) | Founder |
| **Approval** | Founder's explicit yes/no/modify on a Proposal | Founder | All |
| **Member** | Person in the CRM (lead, prospect, customer, alumnus) | Anthony, Uri | All |
| **Deal** | A sales-pipeline opportunity with stage + value | Anthony | All |
| **Experiment** | A testable hypothesis with success criteria + duration | Andrea | All |
| **Trade** | An options or equity position with rationale | Edge, Tim | Founder |
| **HealthSession** | A Whoop-tagged training or recovery block | Ben | Founder |
| **MeetingTranscript** | A Granola-captured call | Anthony | All |
| **BoardMeetingFile** | The daily Obsidian log, append-only | Each advisor in sequence | All |
| **Cascade** | The morning sequence (06:45 .. 10:45) | System | All |
| **Persona** | One advisor's character, voice, methodology | System | All |
| **Methodology** | A named framework (Rumelt kernel, Abraham 8, Iannarino 10 commitments..) | Persona owner | All |
| **ChannelPost** | A Discord message tied to one channel + entity | Coach | Founder |
| **KnowledgeNote** | Obsidian note tied to one or more entities | Any advisor | All |

---

## Lifecycle

```
Proposal -> [Approval] -> Decision -> ActionItem* -> Done
                       \-> Rejected
                       \-> Modified -> new Proposal
```

Rules:
- A Decision can only exist downstream of a Proposal + Approval.
- An ActionItem must be tied to a Decision (no orphan tasks).
- An OneThing is selected from the open ActionItem set each morning.
- A Conflict blocks consensus until Founder resolves.

---

## Ownership Rules

1. Each entity has exactly **one Primary Writer**. Multiple writers create drift.
2. Coach is the only writer of OneThing, Agreement, Conflict, Decision (post-approval), and ChannelPost.
3. Any advisor may **propose** (create a Proposal). Only Coach may **enact** (turn it into a Decision after Approval).
4. Read access is universal. The cascade depends on every advisor reading every prior advisor's output.

---

## Naming Conventions

- Entities: PascalCase singular (`Proposal`, not `proposals`)
- States: lowercase verbs (`proposed`, `approved`, `rejected`, `done`)
- Channels: `#one-thing`, `#board`, `#decisions`, `#certification`, `#licensing`
- File slugs: `kebab-case`
- Notion DB names match entity names exactly

---

## Relationships

- `Proposal --proposed_by--> Persona`
- `Proposal --approved_by--> Founder` (becomes Decision)
- `Decision --decomposes_into--> ActionItem*`
- `ActionItem --owned_by--> Persona | Founder`
- `OneThing --selected_from--> ActionItem`
- `Deal --has_member--> Member`
- `Experiment --tests--> Proposal | Deal | Member-segment`
- `MeetingTranscript --references--> Member | Deal`
- `Persona --uses--> Methodology*`
- `Persona --writes--> BoardMeetingFile`
- `BoardMeetingFile --instance_of--> Cascade`
- `ChannelPost --summarizes--> BoardMeetingFile | Decision | OneThing`

---

## Why This Compounds

Without an ontology each advisor invents their own labels. "Lead" means three different things. "Action item" lives in five places. The founder's daily report becomes a translation tax.

With an ontology each advisor's output is the next advisor's typed input. Anthony writes a `Deal`, Uri reads it as a `Deal`, Jay proposes against it as a `Deal`. The cascade compounds instead of leaks.

This is what makes the board a **business that improves itself**: shared vocabulary -> shared memory -> shared learning.

---

## Adding a New Entity

1. Open a Proposal in `#decisions` with: name, definition, primary writer, readers, lifecycle.
2. Boris audits for overlap with existing entities (no synonyms).
3. Founder approves.
4. Update this file. Update SKILL.md if the entity touches the cascade.
5. Update the relevant advisor repos to bind to the new type.

---

## Audit Cadence

Boris runs an ontology audit weekly:
- Detects new terms in BoardMeetingFile not present in this doc
- Flags advisor outputs that violate ownership rules
- Proposes consolidation when two entities collapse into one

The ontology is the floor under the cascade. Drift here is the most expensive bug in the system.
