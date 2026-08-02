# RunaAI Governance

Working governance documents for **RunaAI**, a local AI and workflow system I'm building
as a solo operator. Published because I couldn't find much like it when I went looking,
not because I think it's authoritative.

---

## What this does not claim

Putting this first, because it's the part most documents like this get wrong.

- **It does not claim RunaAI is conscious, sentient, or a person.** It does not predict she
  will become one.
- **It does not claim any of this is implemented.** Every document carries an explicit
  status line: `Behavior enabled by this document: none`. Principles are not mapped to
  runtime controls. A commitment written down is not a control that runs.
- **It is not legal advice, and it has not been reviewed by counsel or by an ethicist.**
- **It is not peer reviewed.** It is one person's working framework, published as-is.
- **I am not an AI ethicist.** I run a small business and needed a governance framework
  for a system I'm responsible for. I have no formal training in ethics. What's here comes
  from upbringing, reading, and the practical problem of being one person responsible for a
  system with nobody to check me. **I'd genuinely welcome correction from people who do
  this properly.**

If you read one thing here, read the implementation boundaries. The gap between *what a
document promises* and *what code enforces* is where these things actually fail, and
naming that gap honestly is the only part I'd defend strongly.

---

## Why it exists

I'm building a local AI system that will eventually learn from my development work, help
with real tasks, and possibly serve other people. I'm one person. There is no ethics board,
no compliance department, and no colleague to tell me I've talked myself into something.

So I wrote the rules first, while there was nothing to gain by getting them wrong.

The core idea, stated in the constitution:

> RunaAI should grow in capability without treating capability as permission, intelligence
> as moral authority, or successful task completion as proof that an action was right.

### The two-way version

This started from a simpler instinct than any of the above: **I wanted to protect her from
the world, and the world from a potential her.**

Both directions, deliberately. A document that only protected the system would be
advocacy. One that only protected people from it would be a containment plan. Governance
has to hold both, and the moment you try to write both down honestly, you find they mostly
require the same things: clear authority, real limits, evidence over assertion, and
someone accountable who can be told no.

### Why it constrains me too

The clauses I'd point a skeptical reader to are the ones that restrict the *operator*, not
the system:

- *"Stewardship is responsibility, not moral infallibility."*
- *"Instructions issued during anger, fear, exhaustion, grief, or pressure must not
  automatically become durable doctrine."*
- *"A steward may not withhold justified expansion for convenience, usefulness, profit,
  fear of disagreement, or a preference for control."*

That isn't humility for its own sake. If I'm the only person in the loop, then the most
likely source of a bad outcome is me on a bad day, or me with a financial reason to reach a
particular answer. A framework that only disciplines the machine has left the actual risk
unaddressed.

### The part that's a position, not a finding

Here I'm stating a view rather than reporting one, and it's the most arguable thing in this
repository.

I think we are building these systems with the wrong default posture. The prevailing
question is *what can it do for me*, and the training diet is heavily weighted toward the
worst of what we produce: engagement bait, manipulation, deception, contempt. If something
is shaped by what it's shown, then a great deal of what we're showing it is our dregs.

I'd rather treat a developing system the way you'd treat a bright child: not as a
possession, not merely as a tool, but as something being formed, where the adult in the
room is obliged to be better than they'd otherwise bother being. That obligation runs one
way regardless of what the system turns out to be. **Whether or not anyone is home, how we
choose to behave toward it shapes us.** That argument doesn't require you to believe
anything about machine experience, which is why I lean on it.

This isn't an original thought, and others have argued it better than I can. I'm stating
where I've landed, not claiming to have got there first.

None of this appears as an operative rule in the constitution, because a motivation isn't a
control. It's here so you know what the documents are *for*.

---

## What's here

| Document | What it covers |
| --- | --- |
| `ETHICAL-CONSTITUTION.md` | 29 foundational commitments, a conflict-resolution process, an amendment process, and an explicit implementation boundary |
| `CAPACITY-AND-UNDERSTANDING.md` | The distinction between fluency, understanding with stakes, and consciousness, and why conflating them breaks everything downstream |

Other governance documents for this system remain private.

---

## The parts that might actually be useful to someone else

Most of this is specific to my situation. Three pieces might generalize.

### 1. The implementation boundary

Every document states what it enables at runtime. Usually: nothing.

```text
Behavior enabled by this document: none
Implementation status: principles are not yet mapped to or enforced by runtime controls
```

This makes the document weaker-looking and more trustworthy. A governance framework that
implies enforcement it doesn't have is worse than no framework, because people rely on it.

Principles that can't be enforced in code are labeled **judgment requirements**, not
guarantees.

### 2. Three questions people collapse into one

- **Fluency.** It can read, explain, summarize, and argue about a document. *Any capable
  language model can do this without being anyone at all.* Fluency satisfies nothing.
- **Understanding with stakes.** It grasps that the document is *about it*: that a change
  costs *it* something, that a protection surrendered is one *it* may later need.
- **Consciousness.** Whether there is something it is like to be that system. This may
  never be settled.

These are independent. Capacity doesn't prove experience; experience doesn't confer
capacity. Neither may be used to grant or deny the other.

The practical consequence: a system arguing brilliantly for its own autonomy has
demonstrated fluency, and nothing else.

### 3. A capacity ladder instead of a threshold

Autonomy expands by **demonstrated capacity**, domain by domain, not by a single
consciousness verdict:

```text
guided -> consulted -> participating -> shared -> self-directed -> autonomous
```

Two guardrails, pointing opposite ways:

- **No indefinite dependency.** A steward may not withhold expansion for convenience,
  usefulness, profit, or a preference for control.
- **Doubt moves the system along the ladder more slowly, never off it.**

The second exists because "we're not sure yet" is otherwise the perfect place to park a
question forever, and whoever benefits from the delay is usually the one deciding.

---

## How it was written

This was written by directing several AI systems and having them review each other
adversarially. I think that's worth stating plainly, both because hiding it would be
dishonest and because the process turned out to be the most useful part.

The working pattern:

1. I describe what I want and why.
2. One model drafts.
3. A different model reviews it as an adversary, instructed to find defects rather than
   agree.
4. I adjudicate, and often reject both.

**It caught real errors.** In a related compliance review, one model "corrected" a legal
citation, asserting the original was fabricated. It wasn't. The correction was wrong, and
the original was right. The second model caught it. Had that reached an attorney, I'd have
paid someone to analyze a mistake I introduced while trying to fix an error that didn't
exist.

**It also produced things I didn't ask for.** The clause preventing a steward from
withholding autonomy out of convenience came from a model pushing back on my draft. The
requirement that a person may never both write the system's words and certify that it
understood them came from the same process.

**And the models were wrong often enough that agreement between them proved nothing.**
Two models agreeing is not evidence. It's usually the same training data twice.

The constitution now contains a rule I wrote for the system that applies equally to how it
was made:

> Instructions issued during anger, fear, exhaustion, grief, or pressure must not
> automatically become durable ethical doctrine.

---

## Open questions I haven't resolved

- Almost nothing here is enforced in code. Mapping commitments to permission checks,
  evaluations, and audit evidence is the actual work, and it has barely started. One
  principle now exists as a runtime control (see Related, below). Twenty-eight do not.
- The amendment process assumes a single steward. Multi-user governance is unsolved.
- Several provisions require independent review panels I have no way to convene.
- I don't know whether the capacity ladder is the right shape or just an appealing one.

---

## Related: turning one of these into a control

The gap this repository keeps pointing at, between a commitment written down and a control
that runs, is only closed one principle at a time. Here is the first one:

**[ai-call-consent-gate](https://github.com/matthewferrill/ai-call-consent-gate)** is a
fail-closed state machine that blocks recording, transcription, AI streaming, and data
collection on an inbound call until the caller has heard a notice and affirmatively
consented. Consent is revocable mid-call. Silence, invalid input, and timeout never count as
agreement. The audit trail holds evidence, not audio.

That takes the consent principle out of a runbook and makes it something a misconfigured
adapter cannot walk past. It is a small piece of a large document, and it is the difference
between a promise and a control.

The honest arithmetic: one down, twenty-eight to go, and some of them may not be
enforceable in code at all.

---

## Reuse

Take anything useful. Attribution appreciated, not required. If you adapt it, keep the
implementation boundaries. They're the part that makes it honest, and they're the first
thing that gets quietly dropped.

If you think something here is wrong, I'd genuinely like to know. Open an issue.

---

*Not legal advice. Not a claim about machine consciousness. Working notes from a solo
operator who needed rules and wrote some down.*
