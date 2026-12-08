# 🧱 Interfaces and isolation

How to draw the lines between parts of a system, in code and in the specs that describe it, so that most decisions stay cheap to change and the few that can't are small and in plain sight.

## The principle: isolate the irreversible at the edge

Some decisions are expensive to change once they meet the world: the shape of data you store, a contract other systems call, a rule about money or personal data. Everything else can be changed by editing code.

Whether a decision is irreversible is largely a choice about **where it sits**. A stored field that every module reads directly is irreversible everywhere. The same field behind one small canonical shape, reached through a single mapping, is irreversible in one place. So:

- **Push the irreversible parts to the edges.** Keep them few, small and encapsulated.
- **Keep the core plug and play.** Everything inside the edges can be swapped without anyone outside noticing.
- **Before calling a decision irreversible, try to isolate it.** Usually a narrower interface, a mapping or a strategy turns it into something reversible. What's left after that is the only part that needs care up front.

Every pattern below is an instance of this one.

## Depend on interfaces, never internals

A part's public surface is its interface. Its design notes, decisions, requirements and tests are private, even when you can read them.

- **Information hiding.** A consumer cites the provider's interface (its operations and types), never how the provider implements them. A spec that cites another spec's internal decisions breaks every time that spec reorganises itself, even when nothing the consumer uses changed.
- **Design by contract.** The consumer writes down, as numbered assumptions, exactly what it relies on: a guarantee, not a mechanism. Its own text cites those numbers.
- **Contract tests.** Each assumption is testable. The provider states it in its interface, and a test on the provider's side keeps it true.
- **Version the interface, not the whole part.** Pin the version of the provider's interface, so only a change that breaks a stated assumption affects the consumer.
- **Ask, don't reach in.** When the interface lacks something, ask its owner to add it. Never edit someone else's part, and never cite its internals as a workaround.

## Build and wire separately

A missing provider should never block a consumer's first milestone.

- **Ports and adapters.** The consumer defines the port it needs. Its first version runs against a stub adapter that honours its assumptions. Wiring the real provider is a separate, later piece of work, blocked by the provider's own delivery and nothing else.
- **A lens over your own shape.** Store only your canonical shape, and translate the provider's data through a pure two-way mapping. When the provider's shape changes, only the lens changes, and nothing you've stored has to migrate.
- **Every assumption has a status.** It *holds* (the provider states it), it's an *ask* (requested and tracked), or it's *stubbed* (your adapter stands in). Only your own stored shape is irreversible for you, and you own it.

## Gradient trade-offs are levers

When two goals pull against each other along a gradient (durability against speed, cost against freshness), each point on the gradient is a strategy behind one interface, chosen by configuration.

- **Open for extension.** Adding an in-between point means adding one variant. No caller changes.
- **Uniform outputs.** Every strategy returns the same response shape (through the lens), emits the same events and streams, and runs in the same result or effect type. Workflows, alerts and tests compose with that type, never with a particular strategy. This is what functional programming gets from treating computations as values of one monadic type.
- **One contract suite.** The same tests run against every strategy and assert the same shape and events. A strategy that fails them isn't a strategy, it's a fork.

## Decide up front; change on discovery

- **Decide every decision before building,** for every milestone, not only the first. A milestone changes a decision only when building it discovers something the design didn't know.
- **The patterns above are what make that cheap.** With the irreversible parts isolated and everything else behind interfaces, lenses and strategies, a discovery usually means one adapter, one mapping or one new variant.
- **Only the irreversible needs the heavy review.** The rest is decided by the defaults the patterns imply, and is recorded with its date.

## Check what code can check

A rule a person or an agent has to remember is a rule that will be broken. Anything that can be checked by running code is a tool check, not a judgement: citations of another part's internals, every assumption matched against the provider's interface, pins that point at a real version, a fix that claims to remove scope but adds identifiers, a change that adds new violations (a ratchet that blocks only what a change adds, so old debt never blocks new work). Judgement is spent only on what code can't decide.

## Why this matters more under agents

An agent reviewing a design proposes the smallest local fix for each defect it finds: a lock here, a table there, a new route. Each is reasonable on its own, and together they couple everything to everything. A reviewer that knows these patterns names the matching one instead of inventing a fix, and a reviewer that knows which decisions are irreversible stops treating every finding as a blocker. Without them, review becomes a loop: each pass changes the design, and the next pass finds problems in the changes.
