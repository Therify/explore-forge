# ADR NNNN: Short noun phrase naming the decision

- Status: Proposed
- Date: YYYY-MM-DD
- Deciders: Warren Sadler
- Supersedes: ADR NNNN decision N (leave out when none)
- Superseded by: (leave out until a later ADR supersedes this one)
- Cites: ADR NNNN; reference documents

## Context

Describe the forces acting on this decision: technical, project, and organizational. State them neutrally and name the tensions between them. Write full sentences in paragraphs, as a note to a future developer who has not seen the discussion. Cite the sources that were read, with versions or dates.

## Decision

State the decision in active voice, in full sentences, beginning "We will". One ADR holds one decision, or a decision and the others that cannot be separated from it.

Keep code to the fragment that makes the decision unambiguous. Examples belong in the canonical sketch (`claude/kit-todo-sketch.md`). Point to the section that shows the decision applied.

## Consequences

List every result of the decision after it is applied: positive, negative, and neutral. Name each existing ADR, document, or sketch section that this decision requires to change, and say whether the change is a supersession or an in-place edit of a living document.

## Evidence

State what was read or run: sources with pins, dates, and findings documents in `reference/`. State what was not checked. List each name, signature, or behavior used in this ADR that is unconfirmed.

## Open questions

List questions this decision leaves unanswered. A later ADR resolves each one by number. A question is never answered by editing this ADR.

---

## How to use this template

- Number ADRs in sequence. A number is never reused, and a file is never deleted.
- After an ADR is accepted, only the Status, Superseded by, and Date lines change. To change the decision, write a new ADR that names what it supersedes, and add the Superseded by line to the old one.
- A new ADR supersedes by decision number. A partly superseded ADR is marked "Superseded in part by ADR NNNN decision N".
- Keep each ADR to one or two pages. If it grows past that, it holds more than one decision, and the decisions are split into separate ADRs.
- Living documents (`claude/FORGE.md`, the sketch, `reference/`) are edited in place so they describe the current state. They carry no revision tables.
- Write no em-dashes, no conjecture, and no internal commentary.
