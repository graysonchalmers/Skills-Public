# Release notes — Outsource-Intake v1.6

## What changed

**Role-boundary split: art bible vs. production.** Outsource-Intake is the delivery-authority record — scope/change policy, contacts, review process, commercial terms, milestones. Art-Brief is the style-authority record (the art bible). The only coupling point is `brief_ref`: when an art-brief document exists for the ask, intake cites it, reuses its decisions with provenance, and never re-derives, re-interviews, or silently overrides them. "No brief on file" is a visible gap with a handoff offer, not an invitation to improvise art direction.

**Brief of record in the sheet.** The recap and full Asset Request Sheet gain an "Art brief of record" line (`brief_ref` + version/date, or Unresolved). Conflicts against the brief route back to its register instead of resolving in the sheet.

**Source-linked rendering contract.** The intake loads a compact source/decision register before the first extraction summary, recap, or sheet assembly. Every condensed claim renders from a register atom with an inline ID and source key.

**Separate reviewer and approver.** A named reviewer does not establish procedural approval authority. Style authority is recorded separately from the approval owner, even when the same person holds both. File drop destination is not a feedback channel.

**Missing ≠ nonexistent.** "Not supplied" stays "not supplied" — it never becomes "none exist" or "out of scope" without an explicit source. A prior call establishes contact, not prior engagement or vetting. An existing partner claim from the user is attributed input; an assistant inference of a relationship is Proposed.

**Optional, not mandatory.** Phase templates are offered as Proposed when useful, not silently applied. An empty process is Unresolved, not a requirement to invent gates. Criticality inferred from context is Proposed, not a settled priority.

**Mini-sheet is a separate route.** Internal, single-asset, low-stakes asks get a compact ≤250-word core with at most five questions total and one readiness line — no Stage A/B/C ceremony, no phase template. The full six-role contact appendix and compact source register sit outside the cap.

**Adaptive frontier interview.** Normal mode now registers supplied facts first, asks only 2–4 consequential questions from the current decision frontier, recomputes after each answer, and records a source-linked interview trace. Sparse requests get deeper questioning; dense requests stay quiet. Debug remains immediate and question-free. The mini route remains capped at five total questions.

**Semantic example chips.** Public cards keep dark-neutral surfaces while using restrained muted accents for Borrow/Avoid/Target and Critical/Important/Nice-to-have. Color communicates role or priority, not approval status.

**Debug is request-scoped.** Debug previews use placeholder tokens or clearly synthetic Example values. The override ends with the request; the next request returns to normal gates. Synthetic fixture values stay Proposed, never Confirmed or Ready.

## Behavioral evidence

11/11 synthetic cases passed independent review against the specific failures from the prior run. See `scratch/art-intake-release/run5-REVIEW.md` for the per-case evidence table. This is one synthetic run per case, not a measured reliability rate.

## Earlier versions

**v1.5** — source-linked register before recap and assembly; semantic clause
comparison; missing evidence no longer rendered as nonexistence; distinct
reviewer/approver roles; optional evidenced gates; separate 250-word mini route
with five-question total cap and complete source/contact appendices.

**v1.4** — explicit request-scoped debug artifacts with placeholders; six-role
contact appendix; opt-in lookup without procurement interrogation; lightweight
curated comparisons; action-state/hedge preservation; sourced numeric reasons;
proposals allowed in replies without promises; inclusion is not a change order.

**v1.3** — condensation-layer fixes from headless-rig findings:
sendable-message contract for recipient-ready replies (no invented dates,
scope answers, or process promises); proportional mini-sheet for trivial
internal asks; first-round question cap; relationship claims (existing
partner) require documented prior engagement, not a single call.

**v1.2:** adds the shared engagement-class/provenance contract and GRIP
Quote / Run / Commit ladder; expands technical, feedback, and commercial
capture; distinguishes approved references from completed production phases.
Vendor lookup, criticality-scaled vetting, template confirmation, and explicit
confirmation before the full sheet remain. Existing examples are historical
illustrations, not authority to skip v1.2 fields or promote assumptions.

## Verification cases

Verify with scenarios, checking recap and full-sheet behavior separately. Also
exercise `references/debug-and-contacts.md`'s debug/contact/action cases and
`references/curated-comparisons.md`'s comp-versus-inspected-reference boundaries;
retain actual outputs for independent review, not the generator's self-grade.
Structural checks alone do not prove behavior.

Additional cases:
- Dense 12-icon ask with approved exemplars: reuse IDs and approval scope;
  do not infer Volume with QA overhead from count or mark the batch complete.
- Bare hero creature ask: propose class/phases; flag missing bar/spec/process;
  preserve paid-test/light-vetting behavior, then wait for recap confirmation.
- Self-governing exploration: creative options remain Proposed, unknown
  engine budgets remain Unresolved, readiness is only for the settled phase.
- Brief-driven work with exceptions: preserve the confirmed bar and exceptions;
  do not silently substitute observed reference details as requirements.
- Volume with QA overhead but no review capacity: flag Run gaps despite
  approved exemplars. Class alone must not select gates or lower risk.
- "Go ahead" after P1/P2: assemble a draft but keep both Proposed. "Accept P1"
  promotes only P1 with that source; a forwarded statement proves neither
  approval authority nor partner agreement by itself.
- Existing SOW or internal work: reuse applicable evidenced terms, require
  N/A rationale, and retain unknown pause/payment/rights decisions as gaps.
- art-brief round trip: class/status/source, reference IDs, and open decisions
  survive; no re-interview of captured answers. Missing paths remain placeholders
  and gaps, not a reason to refuse the draft or claim Ready.
- Trivial internal ask ("model a crate by Friday"): mini-sheet, ≤5 questions,
  collapsed readiness, and a reply that invents no schedule or capacity
  commitments on the user's behalf.
