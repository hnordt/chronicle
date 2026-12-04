# Rules for working in this repository

These rules hold for people and for agents. "The owner" is the owner of this repository. When a rule gets in the way, stop and ask the owner.

[README.md](README.md) is the metamodel. This file says how to work on it and which decisions are settled.

## What this repository is for

The metamodel is the basis for a language (a DSL) for describing event-sourced business domains. The language will be written in TypeScript, with TypeScript as its notation and its tests run with Bun. Accounting is the domain used to work it out.

The language does not exist yet. Until it does, this repository holds only the metamodel, as text.

## Writing the README

- No code. Only markdown, with simple definitions, tables and examples in plain sentences.
- Every example comes from accounting, unless accounting has no case for it.
- Write only what is true now. No history: git keeps it.
- Reasons appear only in the tables under "Where this departs from event sourcing". Every other reason is in this file.
- Say each thing in one place and link to it from the others.
- The README stays a draft until the owner says otherwise.

## Settled decisions

Do not reopen these as part of other work. Changing one is the purpose of its own change, proposed to the owner first, with the new reason.

| Decision | Reason |
| --- | --- |
| Everything a command causes happens in one synchronous transaction. | It is the owner's premise for the system, not an implementation choice. Do not propose aggregates as boundaries, sagas or eventual consistency. |
| The metamodel is heavily inspired by event sourcing and departs from it openly. | Event sourcing is a way of storing facts, not a language for modeling a business, so being faithful to it would leave gaps or force names. |
| A connection between things is a stream of its own, and how many is an invariant. | See [Concepts event sourcing does not have](README.md#concepts-event-sourcing-does-not-have). An Association concept with roles and multiplicities was tried and dropped for this simpler form. |
| A connection is never a property of one of its ends, and never built by one constructor with many parameters. | The first creates a dependency between parent and child. The second reads like a function with many branches, which the metamodel exists to avoid. |
| Actor is a concept, although event sourcing treats it as data attached to a command. | See [Concepts event sourcing does not have](README.md#concepts-event-sourcing-does-not-have). |
| Invariant is the only concept for a condition a valid model must keep. Rule, constraint, requirement and precondition are not concepts. An invariant is declared on its own, not as part of a command. | The guarantee removes the difference between an invariant and a precondition: an invariant may read the whole State and the events being recorded, so a condition on one command is a statement about what the log may contain. "Rule" stays a plain word, as in the definition of Reaction. A requirement is the business need behind an invariant and lives outside the model. |
| Invariants are checked for every command of a chain of reactions, not once at the end of the transaction. Events that are one fact come from one command, and what follows from a fact is a reaction. | Every command is decided against a valid State, and a rejection points to one command. The cost is accepted: an invariant that would hold only at the end of a chain cannot be declared. Only the declaration is lost, not the guarantee, because a rejected reaction fails the whole transaction. Do not move a consequence into a command just to declare an invariant over the two: the command grows and comes to know streams that are not its own. Reopen this in favor of checking at the end of the transaction if many invariants of the form "every X has its Y" turn out to be needed. |
| A rejected command of a reaction fails the whole transaction, including the command that started the chain. | Otherwise a command would be accepted while what must follow from it silently never happens. |
| KerML and SysML v2 are sources of ideas only. The metamodel does not conform to them, and the meta-metamodel (M3) is not defined. | Defining M3 would commit every future concept to another language's vocabulary. The MOF levels were removed for the same reason. |

## Changing the metamodel

- A new concept, or a name that differs from the usual one in event sourcing, is added to "Where this departs from event sourcing" in the same change.
- A question that gets answered leaves "Open questions" in the same change.
- A decision that becomes settled gets a row in the table above, with its reason.
- Keep the conditions under "A model is complete when" in step with the concepts.

## Making changes

- Make small commits directly on `main`. Open a pull request only when the owner asks for one.
- One purpose per commit.
