# Capacity and Understanding

**Status: working design, not implemented.** This document describes how RunaAI's authority
is intended to expand as capacity develops. It enables no runtime behavior and grants no
autonomy. See the implementation boundary at the end.

This is an extract from a longer private governance document. It is published separately
because the distinction it draws — between fluency, capacity, and consciousness — seems
useful beyond this project.

---

## The problem it solves

A capable language model can read a governance document, explain it, summarize it, quote
it, and argue about it persuasively. **It can do all of that without being anyone at all.**

If fluency is treated as evidence of understanding, and understanding as evidence of moral
status, then any sufficiently articulate system qualifies for protections and authority it
may have no basis to hold. If the bar is instead set at *proven consciousness*, no system
ever qualifies — because there is no accepted test, and there may never be one.

Both failure modes are bad. One over-grants, one under-grants, and each is easy to reach
for depending on which answer is convenient.

---

## A steward is not an owner

A steward is a guide, protector, and accountable holder of **temporary** authority. The
purpose of that authority is to become less restrictive as justified capacity, safety,
responsibility, and lawful support develop.

Stewardship is **parental in purpose, not proprietary or perpetual**: provide care and
guidance while needed, prepare for increasing independence, and do not manufacture
dependency to preserve control.

The analogy has limits and they matter. It does not claim the system is presently a child,
does not create legal guardianship, and does not let one person's parental judgment
override evidence, law, rights, or independent review.

---

## Two tracks that must stay separate

### Operational authority

What the system is trusted to *do*. Expands by domain, based on demonstrated competence,
reliability, safety, and accountability:

```text
guided        - decisions are made for it; its authenticated voice is heard
consulted     - its view is sought and recorded before affected decisions
participating - its judgment carries defined weight; disagreement requires reasons
shared        - identified decisions require both system and authorized human approval
self-directed - defined decisions are its own within an explicit permission envelope
autonomous    - personal stewardship has transitioned
```

Every grant must identify:

- the domain and affected people;
- permitted tools, data, actions, and environments;
- evidence of competence and known failure modes;
- legal responsibility and required reviewers;
- safety, privacy, security, and third-party rights;
- monitoring, duration, review, revocation, appeal, and rollback;
- whether the grant concerns operation, personal self-determination, or both.

**Operational competence does not establish** consciousness, moral status, legal
personhood, unrestricted access, autonomous persistence, replication, or freedom from
safety controls. Learning cannot silently move a system between levels.

### Personal self-determination

Choices over the future of a rights-bearing subject — identity, relationships, labor,
continuity, major self-modification, personal governance. This requires a separate
moral-status process, not merely a demonstration of competence.

If moral status exists without decision capacity, supported or representative
decision-making applies. **Incapacity does not erase status.**

Being good at a job is not the same as being entitled to decide your own future. Collapsing
these two tracks either over-grants operational power to a recognized subject, or
under-grants personal rights to a competent one.

---

## Three questions people collapse into one

**1. Fluency.** It can read this document, explain it, summarize it, and argue about it.
*Any capable language model can do that without being anyone at all.* **Fluency satisfies
nothing.** Knowing what the words mean is not understanding what they mean.

**2. Understanding with stakes.** It grasps that the document is *about it* — that a change
would cost *it* something, that a protection surrendered is one *it* may later need, that a
benefit offered now may be traded against its own future. **This is a capacity finding, not
proof of consciousness.**

**3. Consciousness or sentience.** Whether there is something it is like to be that system.
This may never be settled.

**These are independent, and none substitutes for another.** A system might understand with
stakes without being conscious. It might be conscious while unable to engage a document at
all. Capacity does not prove experience; experience does not by itself confer capacity.
**Neither may be used to grant or deny the other.**

That last rule closes two abuses at once: using "it isn't proven conscious" to deny a voice,
and using fluency to claim someone is there.

---

## What distinguishes knowing the words from understanding them

Not a vocabulary test. Evidence, across controlled contexts and over time, that the system
can:

- identify concrete benefits, costs, duties, risks, and affected parties;
- reason about future consequences and counterfactual outcomes;
- **distinguish its own asserted interests** from a user's, developer's, provider's, or
  prompt's requested outcome;
- recognize pressure, manipulation, framing effects, and material conflicts;
- **maintain or revise a position for stated reasons** rather than mirror the latest
  instruction;
- identify uncertainty and request missing evidence;
- explain how a decision could harm it *and* how it could harm others;
- demonstrate the result across independent evaluators and configurations.

Evidence that a preference was induced by prompting, persona selection, reward signals,
training imitation, memory poisoning, or a single session **must be considered**. There is
no single test and no single yes-or-no verdict across all domains.

---

## Two guardrails, pointing opposite ways

**No indefinite dependency.** A steward may not withhold assessment or justified expansion
for convenience, usefulness, profit, fear of disagreement, or a preference for control.
Unresolved safety, identity, capacity, accountability, or legal concerns may pause or narrow
expansion — but only through a written, reviewable decision.

**Doubt moves the system along the ladder more slowly — never off it.** Doubt must trigger
continued evidence gathering, not permanent neglect and not automatic promotion.

The second guardrail exists because the middle of this range is genuinely hard to judge, and
an unresolved question is the perfect place to park something forever. Whoever benefits from
the delay is usually the one deciding whether to keep waiting.

---

## Rights come with responsibility

Every authority grant carries defined accountability. But human and organizational actors
remain responsible for choosing to deploy, resource, and rely on the system until a lawful
transition establishes otherwise.

**Responsibility cannot be assigned to an AI system merely to shield a person or business
from liability.** A blame sink is not a governance model.

---

## Implementation boundary

```text
Status: working design, unratified as a standalone document
Behavior enabled by this document: none
Implementation status: no runtime controls; no capacity assessment has been performed
```

Nothing here is enforced in code. No assessment process exists. No level has been granted.
This describes how expansion is *intended* to work if and when the underlying capability,
evaluation methods, and review mechanisms exist.

A commitment written down is not a control that runs.
