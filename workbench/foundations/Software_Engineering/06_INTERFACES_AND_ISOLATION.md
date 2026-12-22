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
- **A pending provider is a strategy with a safe default.** Anything that waits on another part or team sits behind a strategy port. Its default strategy is the lowest-effort behaviour that prevents a hard failure, unless failing is the point of that strategy. The default is the stub that encodes the ask, and the spec states it beside the assumption. When the provider delivers what the ask describes, the real strategy takes over by configuration, and the consumer changes nothing. This isolates the unknown at an edge you designed, so work proceeds against mocks of your expectations.

## Gradient trade-offs are levers

When two goals pull against each other along a gradient (durability against speed, cost against freshness), each point on the gradient is a strategy behind one interface, chosen by configuration.

- **Open for extension.** Adding an in-between point means adding one variant. No caller changes.
- **Uniform outputs.** Every strategy returns the same response shape (through the lens), emits the same events and streams, and runs in the same result or effect type. Workflows, alerts and tests compose with that type, never with a particular strategy. This is what functional programming gets from treating computations as values of one monadic type.
- **One contract suite.** The same tests run against every strategy and assert the same shape and events. A strategy that fails them isn't a strategy, it's a fork.
- **Every operation has two tracks.** An operation returns a success value or a named, typed failure, as a value (a Result or Either), never an untyped throw. Failures ride the failure track past later steps to one handler at the edge, which routes each failure kind to recover (a stated default), retry, or escalate (a hard failure). Nothing fails silently: every recovery emits a signal, and an unlisted failure kind escalates. A defect, an impossible state, still throws. The interface states each operation's failure kinds with their route, default and signal, so a change of route is an interface change.

## Seam shapes: Reader, Writer, Effect at the edge

Where two parts meet, name the seam's shape before designing it. Three shapes from functional programming cover most seams.

| Shape | What it is | Rule |
|---|---|---|
| **Reader** | A shared, read-only environment every step reads (e.g. the request context) | Nobody mutates it |
| **Writer** | Each step *returns* a contribution, and the runner combines them with a monoid (an empty value plus a combine operation, e.g. concatenate) | Producers are pure, `(ctx) => W \| null`. Each output is validated on its own; a bad one is dropped and logged, never combined |
| **Effect at the edge** | The one real side effect (e.g. a store call) runs once, after the pure work | It has a defined recovery, e.g. re-run with the monoid's empty value when the input is rejected |

- **Name it in one line first.** "Usage is a Writer: pure, monoidal, validated per step" is a design a reviewer can check; an ad hoc hand-off is not.
- **Generic form.** A runner typed `Step<W>`, where `W` is any monoid plus a validator. A new contribution type plugs in with no runner change (open for extension).
- **Validate per producer, before combining.** One bad input then can't void the shared effect.
- **Keep effects out of producers.** A producer that awaits I/O can eat the caller's deadline; a pure one can't.
- **Worked example.** A usage hand-off designed ad hoc drew four review findings in a row: no way to combine several steps' usage (monoid), one bad key voiding the whole count (validate per producer), an async callback that could eat the deadline (pure producer, effect at the edge), and no recovery for a rejected store call (recover with the empty value). Naming the shape would have prevented all four.

## Decide up front; change on discovery

- **Decide every decision before building,** for every milestone, not only the first. A milestone changes a decision only when building it discovers something the design didn't know.
- **The patterns above are what make that cheap.** With the irreversible parts isolated and everything else behind interfaces, lenses and strategies, a discovery usually means one adapter, one mapping or one new variant.
- **Only the irreversible needs the heavy review.** The rest is decided by the defaults the patterns imply, and is recorded with its date.

## Check what code can check

A rule a person or an agent has to remember is a rule that will be broken. Anything that can be checked by running code is a tool check, not a judgement: citations of another part's internals, every assumption matched against the provider's interface, pins that point at a real version, a fix that claims to remove scope but adds identifiers, a change that adds new violations (a ratchet that blocks only what a change adds, so old debt never blocks new work). Judgement is spent only on what code can't decide.

## Why this matters more under agents

An agent reviewing a design proposes the smallest local fix for each defect it finds: a lock here, a table there, a new route. Each is reasonable on its own, and together they couple everything to everything. A reviewer that knows these patterns names the matching one instead of inventing a fix, and a reviewer that knows which decisions are irreversible stops treating every finding as a blocker. Without them, review becomes a loop: each pass changes the design, and the next pass finds problems in the changes.
