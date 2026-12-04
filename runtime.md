# Runtime

The runtime is the system that runs a model. It runs the [derived model](dsl.md#derive), not the model as it was written. This document says what it must guarantee. It is one of the three parts described in the [README](README.md).

## The guarantee

The metamodel assumes one thing about the runtime:

**Everything a command causes happens inside one synchronous transaction.** Reading the state, checking the invariants, recording the events and updating the projections either all happen or none of them does. Transactions run one at a time.

Example: one SQLite database in WAL mode, with a single writer.

Every definition of the metamodel relies on this guarantee. A system that cannot give it needs a different metamodel.

## What the runtime must provide

Each item is defined in the metamodel, at the link.

| The runtime | Defined under |
| --- | --- |
| Keeps the log: events are only added to its end, each at its own position, and are never changed or removed. | [Event](metamodel.md#event) |
| Says who the actor of a command is. | [Actor](metamodel.md#actor) |
| Gives every event the moment it was recorded. | [Time](metamodel.md#time) |
| Checks authorizations at the entry, and refuses what none allows. | [Authorization](metamodel.md#authorization) |
| Checks every invariant at the end of the transaction, and records nothing if one is false. | [Invariant](metamodel.md#invariant) |
| Keeps the State current with the log, and can rebuild it from the log. | [State and projection](metamodel.md#state-and-projection) |
| Shows a query the State as of one position of the log. | [Query](metamodel.md#query) |
| Runs reactions inside the transaction of the event that caused them. | [Reaction](metamodel.md#reaction) |
| Carries out effects after the transaction ends, and never while rebuilding the State. | [Effect](metamodel.md#effect) |
| Acts as the clock: issues a command when a moment arrives. | [Time](metamodel.md#time) |

## Plan

The runtime can say what a command would cause without recording anything: the events, the reactions that would answer them and what each invariant would judge. It is the same transaction, not committed. No effect is carried out.

Because the same command against the same State always has the same outcome, as said under [Command](metamodel.md#command), a plan is what will happen if the State does not change first.

## Explain

The runtime can explain every outcome. A rejected command says what refused it, as said under [Command](metamodel.md#command). An accepted command says which reactions answered it and which invariants were checked.

## Open questions

- Whether a rejected command is recorded.
