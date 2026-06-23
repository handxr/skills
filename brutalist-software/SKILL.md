---
name: brutalist-software
description: Apply the brutalist-software lens — favor code legible in one local jump over hidden abstraction.
disable-model-invocation: true
---

Brutalist software optimizes code for a reader with bounded context — the coding agent, and the human reviewing at 3am. The bet: what you read is what runs, no action at a distance. Apply this lens to the code you are about to write, change, or review.

## The rule

**An abstraction earns its place when it is self-evident at the point of use. It is forbidden when understanding it costs more than one local jump.**

A local jump is a short hop to a small definition in the same neighborhood — read it, return, done. The jump tax is what you pay when understanding one line means chasing behavior through many layers or leaving for remote docs you can't see. Brutalism minimizes jumps, not abstractions.

## Choosing an abstraction, dependency, or pattern

For each one you reach for, in order:

1. **Self-evident?** Does the name and signature faithfully predict the behavior without opening the source? `stripe.charges.create()` does; a `user.posts` that silently fires an N+1 does not.
2. **Will you need what it hides?** A facade is honest only when there is nothing behind it you'll have to reach for. An ORM hides SQL you will need — the N+1, the missing index, the query plan; brutal-reject. The Stripe SDK hides HTTP you'll never touch; keep it. The variable is never *how much* it hides, only *whether you'll need what it hid.*
3. **One jump?** Apply the rule above to this reach: a five-line function next door is fine; anything costing more than one cheap, local jump is not.

Done when every abstraction introduced or touched in the change passes all three, or is named as a deliberate exception with its reason.

## Don't over-correct

Brutalism is not "inline everything." Blindly inlined code rots into forty near-identical copies you must change in lockstep, intent buried under boilerplate — the landfill it was trying to avoid. A small, well-named domain function is one cheap local jump; keep it. And reach for the popular, memorized, self-evident abstraction over a clever hand-rolled imitation — the memorized one is usually the magic.

## It's contextual

Brutalism is not a property of code; it's the relationship between the code and the decisions this system can't afford to delegate. At fifty orders a day the ORM's N+1 is invisible and the ORM is right; at scale the same line is malpractice. Per project, know which decisions you can't delegate, and refuse to hide those.

## Review lens

Read the diff as the most context-starved reader. Three checks, all must pass:

- **Blast radius local?** From the diff alone, can you tell whether this change breaks something else — or is the blast radius invisible, hidden behind an abstraction you'd have to expand to see?
- **Reads as it runs?** Does every comment and name still predict the code beside it, or did the change leave one lying?
- **No fresh near-duplicate?** Did this copy something that already had a home, starting the forty-copies rot?

If any check fails, the change isn't brutalist: make the affected behavior visible at the point of change, or flag it.
