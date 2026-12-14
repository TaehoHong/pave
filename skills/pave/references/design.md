# Design

## Contents

- [Purpose](#purpose)
- [Steps](#steps)
- [UML Design Views](#uml-design-views)
- [Decision Triage](#decision-triage)
- [Evidence Gate](#evidence-gate)
- [Extensibility Gate](#extensibility-gate)
- [Decision Ledger](#decision-ledger)
- [Interview Progress Gate](#interview-progress-gate)
- [Design Quality Gate](#design-quality-gate)
- [Blocked Conditions](#blocked-conditions)

## Purpose

Turn a behavior-changing request into a small, explicit design before code or
test edits.

## Steps

1. Inspect the current project, relevant docs, recent changes, and established
   patterns before proposing a solution.
2. Confirm the request's purpose, constraints, and observable success criteria.
3. Split independent subsystems and classify each as `in-scope`,
   `preserve-current-behavior`, `extension-boundary`, `deferred`,
   `out-of-scope`, or `blocked`. Continue useful work on an independent
   in-scope subsystem when another subsystem is blocked.
4. Apply the Decision Triage, Evidence, Extensibility, Decision Ledger, and
   Interview Progress gates below before asking questions.
5. When materially different approaches exist, present the smallest viable
   options with trade-offs and a recommendation. Do not invent alternatives
   for a mechanical change with one obvious path.
6. For work that crosses a module or system boundary, name the entry point,
   existing shared owner of each rule, files and symbols, data or control flow,
   error location, and verification strategy. Keep this proportional; a
   mechanical local change does not need a program-design ceremony.
   Apply the UML Design Views guidance to make architecture and process flows
   visible during logic design whenever it helps the user review them.
7. For a user-visible surface, resolve the project's design system from durable
   design policy, repo design artifacts, or the nearest canonical component.
   Name that source and design against its existing components, tokens,
   variants, and states instead of inventing a parallel pattern.
8. Remove speculative features and unrelated refactors.
9. Get approval for the behavior and implementation boundary before code or
   test edits. A short design is enough for a small change.

## UML Design Views

Proactively use UML during logic design whenever a visual view helps explain
architecture or a process; do not wait for the user to request a diagram.
Show the relevant views alongside the design before implementation approval.

| What the user needs to review | UML view |
| --- | --- |
| Module responsibilities, dependencies, and system boundaries | Component |
| Calls, participants, ordering, and data exchanges | Sequence |
| Processing steps, branches, parallel work, and failure paths | Activity |
| Lifecycle states and allowed transitions | State |
| Domain structures and relationships | Class |

Choose the views needed to clarify the current logic and use concrete names
from the design or repo. Include relevant failure paths and label proposed
changes so they are distinguishable from existing behavior. Render diagrams
with Mermaid where supported, or the repo's established UML tooling, and
briefly explain the key relationships or decisions. Keep diagrams consistent
with the current design when it changes. A diagram supplements the written
contract and acceptance criteria; DDL review still requires the actual SQL.

## Decision Triage

Ask the user only when all of these are true:

- the decision is inside the current product slice;
- it materially changes observable behavior, UX, security, privacy, data
  lifecycle, compatibility, rollout, cost, or acceptance;
- the answer is owned by the user rather than established by evidence; and
- preserving current behavior, an explicit requirement, or a reversible
  low-risk implementation choice cannot resolve it safely.

Do not ask the user to choose technical facts, restate an explicit requirement,
or approve routine implementation details. Exact copy, identifier formatting,
internal naming, and equivalent error representation are agent-owned unless
they affect a public contract, user experience, security, data, or an explicit
policy. Record consequential assumptions in the design and proceed.

Writing, modifying, or executing DDL or a database schema migration is always
a material user-owned decision. Record its exact scope, effects, and rollback
in the design; the later implementation gate owns its distinct approval.

A recommendation is a proposal, not a settled user decision. Do not call a
design confirmed while an in-scope, material `recommended-unconfirmed`
decision remains. Ask the user or explicitly defer the affected behavior.

## Evidence Gate

Label material facts and decisions by source:

- `user-confirmed`: the user owns and explicitly settled the policy or
  behavior;
- `repo-evidenced`: current code, tests, or durable repo policy establishes it;
- `externally-evidenced`: an authoritative external specification, provider
  capability, law, standard, or current platform contract establishes it;
- `agent-assumed`: a reversible, low-risk implementation choice made within
  the approved behavior;
- `recommended-unconfirmed`: a material user-owned choice still awaiting a
  decision.

Verify external integration capabilities from authoritative sources before
using them to shape the design. External facts are constraints, not user
preferences; do not ask the user to confirm whether a provider or platform
supports a capability.

Apply the same evidence standard to technical premises from the user or agent.
When an unverified premise could materially change the recommendation, reuse
evidence that could disprove it or run the smallest check that could. If the
premise remains unresolved, identify the affected decision and defer any
recommendation that depends on it.

## Extensibility Gate

Do not equate all forward-looking design with scope creep. Keep an
`extension-boundary` in the current design when at least one of these applies:

- the user explicitly requires multiple providers, variants, clients, or
  follow-on integrations;
- durable roadmap or repo evidence requires the extension;
- deferring the boundary would likely break a public API, persisted schema,
  identifier, or ownership model later; or
- the boundary is a small current cost that avoids material evidence-backed
  rework.

For each extension boundary, state the evidence, current cost, avoided rework,
and the behavior that remains deferred. Do not implement unused providers,
future workflows, speculative abstractions, or per-variant policies merely
because the boundary allows them later.

## Decision Ledger

Maintain one current ledger for material design decisions. Each entry records:

- stable ID and question;
- scope owner;
- source label;
- status: `active`, `superseded`, or `deferred`;
- selected behavior and evidence;
- replacement ID when superseded.

After any scope change, correction, or new external fact, reconcile the ledger
before asking another question. Never silently keep contradictory confirmed
decisions active.

## Interview Progress Gate

Before the first question, show the compact scope map and the complete known
list of blocking decisions. Ask only blocking decisions from that list. Follow
repo or user policy on one-at-a-time versus grouped questions; otherwise group
only tightly coupled decisions.

After each answer, update the ledger and state the remaining blocking decision
count. If new questions expand the initial list, explain the newly discovered
evidence and revisit scope instead of allowing an open-ended interview.

The interview is complete when every in-scope material user-owned decision is
`active` or explicitly `deferred`. Present the design and plan immediately;
do not continue asking about agent-owned details.

A response that selects an option or answers a design question settles that
decision only. Read-only discovery needs no implementation approval, and a
goal update does not authorize writes. Surface the resulting implementation
boundary and plan before the standard workflow requests approval.

When a read-only turn ends with a material user decision still pending, ask the
question normally and stop. Carry workflow state in the conversation or an
explicit repo-local plan when one exists. Do not emit hidden comments or
machine-readable sentinels in the response.

## Design Quality Gate

- Each unit has one clear responsibility and boundary.
- Existing project conventions are followed unless the requested work requires
  a targeted change.
- User-visible surfaces reuse the project's resolved design system: existing
  components, tokens, variants, states, and accessibility baseline. Every
  deviation is a recorded material user-owned decision, not a silent choice.
- Dependencies and ownership are visible.
- Edge cases, failure behavior, and acceptance criteria are concrete.
- Required extension boundaries are justified without prebuilding deferred
  behavior.
- The ledger has no contradictory active decisions.

## Blocked Conditions

- Success criteria can be interpreted in materially different ways.
- A material user-owned product, security, data, compatibility, or rollout
  decision is missing.
- The request is too broad for one independently verifiable implementation.
