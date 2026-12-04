# Runtime

The runtime is the system that runs a model. A model reaches it through its [constructs](#constructs), written by hand or [derived](dsl.md#derive) from the DSL. This document says what it must guarantee. It is one of the three parts described in the [README](README.md).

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

## Constructs

The runtime is used through constructs: one to define each concept of the metamodel, one to issue a command and one to ask a query. Their names are not settled.

A construct accepts code. An invariant, a projection, a reaction or an authorization may be written as any code the language of the implementation allows.

Every guarantee in this document holds for whatever is built with the constructs. The runtime gives them, not the DSL.

### What the code must keep

Where a construct holds code, the runtime cannot give some of what the metamodel says. It becomes a duty of whoever writes the code.

| What the metamodel says | Duty of the code |
| --- | --- |
| The same command against the same State always has the same outcome, as said under [Command](metamodel.md#command). | It reads its input and the State, and nothing else: no clock, no random value, nothing outside the system. |
| The State can be rebuilt from the log, as said under [State and projection](metamodel.md#state-and-projection). | A projection derives from events and from nothing else. |
| Only an effect leaves the transaction, as said under [Effect](metamodel.md#effect). | Code that runs inside a transaction does nothing outside the system. |
| Every chain of reactions ends, as said under [Reaction](metamodel.md#reaction). | Nothing proves it for code. The author keeps it. |

A model derived from the DSL keeps these duties without anyone writing them, as said under [What the DSL adds](dsl.md#what-the-dsl-adds).

## Plan

The runtime can say what a command would cause without recording anything: the events, the reactions that would answer them and what each invariant would judge. It is the same transaction, not committed. No effect is carried out.

Because the same command against the same State always has the same outcome, as said under [Command](metamodel.md#command), a plan is what will happen if the State does not change first.

## Explain

The runtime can explain every outcome. A rejected command says what refused it, as said under [Command](metamodel.md#command). An accepted command says which reactions answered it and which invariants were checked.

For a construct that holds code, plan and explain say what the runtime can see: that the code ran and what it gave. They do not say what the code did inside.

## Open questions

- Whether a rejected command is recorded.
- Whether a construct may record an event that no command produced.
