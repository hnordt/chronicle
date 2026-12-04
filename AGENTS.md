# Rules for working in this repository

These rules hold for people and for agents. "The owner" is the owner of this repository. When a rule gets in the way, stop and ask the owner.

[README.md](README.md) introduces the three parts: [metamodel.md](metamodel.md), [dsl.md](dsl.md) and [runtime.md](runtime.md). This file says how to work on them and which decisions are settled.

## What this repository is for

This repository is Chronicle. It defines three things: a metamodel for describing event-sourced business domains, an optional language (a DSL) built on it, and the runtime: its constructs and what it must guarantee. A model in the language is data that can be serialized as JSON, parsed with Zod. The implementation will be written in TypeScript, with its tests run with Bun. Accounting is the domain used to work it out.

The language does not exist yet. Until it does, this repository holds only text, and [dsl.md](dsl.md) says only how the language relates to the metamodel.

## Research

[research/](research/) holds ideas under study, one note per idea. Nothing in a note is part of the metamodel, the DSL or the runtime until it is moved into one of them, and a note may give reasons. The other rules for writing the documents hold there too.

## Writing the documents

- No code. Only markdown, with simple definitions, tables and examples in plain sentences.
- Every example comes from accounting, unless accounting has no case for it.
- Write only what is true now. No history: git keeps it.
- Reasons appear only in the tables under "Where this departs from event sourcing", in metamodel.md. Every other reason is in this file.
- Say each thing in one place and link to it from the others. What a concept means is said in metamodel.md, and runtime.md and dsl.md link to it.
- Every document stays a draft until the owner says otherwise.

## Settled decisions

Do not reopen these as part of other work. Changing one is the purpose of its own change, proposed to the owner first, with the new reason.

| Decision | Reason |
| --- | --- |
| Everything a command causes happens in one synchronous transaction. | It is the owner's premise for the system, not an implementation choice. Do not propose aggregates as boundaries, sagas or eventual consistency. |
| The metamodel is heavily inspired by event sourcing and departs from it openly. | Event sourcing is a way of storing facts, not a language for modeling a business, so being faithful to it would leave gaps or force names. |
| A connection between things is a stream of its own, and how many is an invariant. | See [Concepts event sourcing does not have](metamodel.md#concepts-event-sourcing-does-not-have). An Association concept with roles and multiplicities was tried and dropped for this simpler form. |
| A connection is never a property of one of its ends, and never built by one constructor with many parameters. | The first creates a dependency between parent and child. The second reads like a function with many branches, which the metamodel exists to avoid. |
| Actor is a concept, although event sourcing treats it as data attached to a command. | See [Concepts event sourcing does not have](metamodel.md#concepts-event-sourcing-does-not-have). |
| Invariant is the only concept for a condition a valid model must keep. Rule, constraint, requirement and precondition are not concepts. An invariant is declared on its own, not as part of a command. | The guarantee removes the difference between an invariant and a precondition: an invariant may read the whole State and the events being recorded, so a condition on one command is a statement about what the log may contain. "Rule" stays a plain word, as in the definition of Reaction. A requirement is the business need behind an invariant and lives outside the model. |
| Invariants are checked once, at the end of the transaction, not for every command of a chain of reactions. A false invariant rejects the whole chain, including the command that started it. | It is what "every transaction must leave true" says. An invariant over a fact and what follows from it can be declared, so removing a reaction fails a transaction instead of going unnoticed. Checking for every command was tried and dropped: it gave a rejection that pointed to one command, but such invariants could not be declared. Letting each invariant choose between the two was rejected: it splits Invariant in two and makes every modeler choose. |
| Events that are one fact come from one command, and what follows from a fact is a reaction. | It is a matter of meaning, not of safety: both are recorded whole or not at all, and an invariant may cover both. Do not move a consequence into a command: the command grows and comes to know streams that are not its own. |
| Authorization is a concept. It is checked only at the entry, for the command that starts a transaction and for every query, and never for a command issued by a reaction. What no authorization allows is refused. | An invariant cannot do this job: a query is never rejected by an invariant, and a condition on the actor would reject the commands of reactions, whose actor is the automation. A general Precondition concept was considered and rejected: its name invites conditions on the State, which reactions would then skip, and it brings back the choice between two concepts for every condition. Refusing by default means the clock must be authorized too. |
| An event has one moment of its own: when it was recorded, given by the system. When a fact happened is data of the event, declared only by the events that need it and named as the domain names it. | For most events the two coincide, so a second moment on every event is noise, or a copy of the recording moment that claims knowledge nobody gave. Accounting often needs several dates for one fact, such as document, accrual and settlement, and one general "occurred at" cannot hold them. Under the guarantee there is no delay between a command and its recording to account for. The recording moment stays on every event because audit needs it and nobody may choose it. |
| In the language, streams, projections, queries and invariants are derived from the concepts of the language, such as Entity and Association, and are not declared one by one. Entity and Association are concepts of the language, not of the metamodel. | A modeler thinks in things and in the connections between them, and the concepts of the metamodel say what those mean. Keeping Entity and Association out of the metamodel keeps it small, and keeps the dropped Association concept dropped: there a connection is still a stream, and how many is still an invariant. |
| The project has three parts, each in its own document: the metamodel, the DSL and the runtime. | They answer different questions and change for different reasons: what a model means, how a model is written, and what the system that runs it must guarantee. Kept in one document, a rule for the runtime reads like a concept of the model. |
| A model is data that can be serialized as JSON, with no code, and it is parsed with Zod. | A model that is data can be stored, compared between versions, sent and written by an AI, and checking or explaining it is a reading of data. TypeScript as the notation was the earlier direction and was dropped: a model written as code cannot be serialized. |
| A model written in the DSL is parsed, derived and checked before it runs, and the runtime never sees a concept of the language. Plan and explain are things an implementation must provide. | The derived model is the boundary between the DSL and the runtime: the runtime never needs to know a concept of the language, and check, explain and plan are readings of the derived model, so every runtime can give them. A model whose invariants are derived needs explain, or a rejection points to a condition nobody wrote. |
| The DSL is optional. The runtime is used through constructs that accept code, and a model derived from the DSL is made of the same constructs. | A model must be buildable where the DSL cannot yet say something, so a rule outside the language does not need language work. The DSL is then the part of a model that can be parsed, checked and explained, because it is data. |
| The constructs allow as much code as possible, and a guarantee is stated for them only where the runtime can give it for any code. What it cannot give is stated as a duty of the code. | A guarantee the runtime cannot keep for code would be false. Narrowing the constructs to keep it would turn them into a second DSL. |
| KerML and SysML v2 are sources of ideas only. The metamodel does not conform to them, and the meta-metamodel (M3) is not defined. | Defining M3 would commit every future concept to another language's vocabulary. The MOF levels were removed for the same reason. |

## Changing the metamodel

- A new concept, or a name that differs from the usual one in event sourcing, is added to "Where this departs from event sourcing" in the same change.
- A question that gets answered leaves "Open questions" in the same change.
- A decision that becomes settled gets a row in the table above, with its reason.
- Keep the conditions under "A model is complete when" in step with the concepts.

## Making changes

- Make small commits directly on `main`. Open a pull request only when the owner asks for one.
- One purpose per commit.
