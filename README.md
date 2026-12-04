# Metamodel

This repository defines a draft metamodel for describing event-sourced business domains, using accounting as a model.

> **Status: draft.** The concepts and definitions here are still being worked out and will change.

## What a metamodel is

A metamodel is the language a model is written in. It answers three questions:

1. **Concepts.** Which kinds of element exist?
2. **Connections.** How may those elements be connected?
3. **Rules.** Which extra conditions must a valid model satisfy?

This metamodel is heavily inspired by event sourcing. It is not a faithful description of it: it departs from it in some points and in some names. Every departure is listed under [Where this departs from event sourcing](#where-this-departs-from-event-sourcing).

A domain supplies the things, and choosing a concept for each one is a modeling decision.

## The guarantee

This metamodel assumes one thing about the system that runs a model:

**Everything a command causes happens inside one synchronous transaction.** Reading the state, checking the invariants, recording the events and updating the projections either all happen or none of them does. Transactions run one at a time.

Example: one SQLite database in WAL mode, with a single writer.

Every definition below relies on this guarantee. A system that cannot give it needs a different metamodel.

## Concepts

| Concept | Definition |
| --- | --- |
| **Event** | A fact that happened. It never changes. Example: Entry Posted. |
| **Log** | The ordered list of every event. Events are only ever added to its end. |
| **Stream** | The events about one thing, in order. The thing is identified by its identity. Example: the events of the Cash account. |
| **Command** | An intention of an actor. It is accepted or rejected. Example: Post Entry. |
| **Actor** | Who issues a command: a human, an AI, an automation or the clock. |
| **Authorization** | A statement of which actors may issue a command or ask a query. Example: only an accountant may issue Close Period. |
| **Invariant** | A statement that every transaction must leave true. Example: debits equal credits in every entry. |
| **State** | What is true at one position of the log, derived from the events up to that position. |
| **Projection** | A definition of how a part of the State is derived from events. Example: the balance of each account. |
| **Query** | A question asked of the State. Example: the trial balance of a period. |
| **Reaction** | A rule that issues a command when an event happens. |
| **Effect** | Something done outside the system because an event happened. Example: sending a statement by email. |

How they connect: an Actor issues a Command, and an Authorization says whether that actor may. The Command produces Events, and Projections update the State. Reactions answer those Events with more Commands. Invariants then judge the result: if one is false, nothing is recorded, and otherwise the Events are added to the Log. All of this is one transaction. After it, Queries read the new State, each allowed by an Authorization, and Effects reach the outside.

## Event

An event is the only thing the system stores as truth. Everything else can be rebuilt from events.

Every event:

- is named in the past tense;
- belongs to exactly one stream;
- has a position in the log, and no two events share one;
- carries its data: values, and the identities of other streams it refers to;
- records the actor and the moment it was recorded, described under [Time](#time);
- is never changed or removed.

A mistake is corrected by a new event. Example: a wrong entry is not edited, it is reversed by another entry.

## Stream

A stream is how a thing with identity exists in the model. An account is the events that opened it, renamed it and closed it.

- A stream begins with its first event.
- An identity is given once and never reused.
- A thing with no identity, such as an amount of money, is a value. It has no stream and lives only inside events.

## Command

A command is a request, named in the imperative. It carries its data and its actor.

A command has exactly two outcomes:

- **Accepted:** it produces one or more events.
- **Rejected:** it produces nothing, and says what refused it: an [authorization](#authorization) or an [invariant](#invariant).

The same command against the same State always has the same outcome.

## Actor

An actor is whoever issues a command. Every command has exactly one, and its events record it.

- The system says who the actor is. The command's data never does.
- An [authorization](#authorization) says what an actor may ask for.
- An [invariant](#invariant) may refer to the actor an event records.

Here actor has nothing to do with the actor model of concurrent programming.

## Authorization

An authorization says which actors may issue a command or ask a query.

- It is checked once, at the entry: for the command that starts a transaction, and for every query.
- It reads the actor and the State.
- A command issued by a [reaction](#reaction) is not checked. There the system acts, and nobody asks.
- A command or a query that no authorization allows is refused.

Examples:

- Only an accountant may issue Close Period.
- Only an accountant or an auditor may ask for the trial balance.

An authorization speaks only of who asks. A condition on what the log may contain is an [invariant](#invariant).

## Invariant

An invariant is a statement that every transaction must leave true. It speaks of the State and of the events the transaction records.

- It is declared once, on its own. It belongs to no command.
- It is checked once, at the end of the transaction, after every command of the chain has produced its events.
- If it is false, the whole transaction is rejected and nothing is recorded.
- It may read any part of the State, across any number of streams, and the events being recorded, including their actor.

Inside a transaction an invariant may be false for a moment. Nothing outside the transaction ever sees that.

Because of the guarantee, nothing can change between the check and the recording of the events.

Examples:

- Debits equal credits in every entry.
- No entry is dated in a closed period.
- Every issued invoice has an entry for its receivable.
- An entry is approved by an actor other than the one who posted it.

## State and projection

The State is the result. A projection is the definition that produces one part of it from events.

Every part of the State:

- is defined by a projection;
- is derived from events and from nothing else;
- can be discarded and rebuilt from the log at any time.

Because of the guarantee, the State is never behind the log. An event and the change it causes to the State are recorded together.

A projection exists because something needs it: an invariant that must check it, or a query that reads it.

### Aggregation

An aggregation is a form of projection. It summarizes many streams into one value per group.

An aggregation defines:

- a **measure**: count, sum, minimum or maximum;
- a **source**: the events or the state it reads;
- a **grouping** (optional): what the measure is computed by;
- a **filter** (optional): what is included.

Examples:

- **Balance**: sum of posting amounts, by account.
- **Trial balance**: sum of posting amounts, by account, for the entries in one period.

## Query

A query reads projections and nothing else. It changes nothing and can never be rejected by an invariant. It may be refused by an [authorization](#authorization).

A query sees the State as of one position of the log. It never sees half of a transaction.

## Reaction

A reaction says: when this event happens, issue this command. It is how the system acts without a human.

- The actor of the command is the automation.
- The command is checked by no [authorization](#authorization).
- Its events are judged with the rest of the transaction. If an invariant is false at the end, the whole chain is rejected, including the command that started it.
- It runs inside the transaction of the event that caused it. If that transaction fails, the reaction never happened.

Example: when an invoice is issued, issue Post Entry for the receivable.

A reaction is for what follows from a fact, not for a part of the same fact. Events that are one fact come from one command. Example: Close Period produces Period Closed for one period and Period Opened for the next.

The test: if the second part stopped existing, would the command still make sense by itself? If it would, the second part follows from the fact and is a reaction. If it would not, both are one fact.

A fact and what follows from it are recorded together or not at all. An invariant may be declared over the two.

A chain of reactions must end. No chain may lead back to the event that started it.

## Effect

An effect is the only concept that leaves the transaction, because the outside world cannot be rolled back.

- An effect is requested by an event, so the request is part of the log.
- It is carried out after the transaction ends.
- It may fail, and it may be carried out more than once.
- Its result comes back as a new command.

Example: Statement Requested is the event. Sending the email is the effect. Record Statement Sent is the command that brings the result back.

Rebuilding the State from the log carries out no effect.

## Connections between things

A connection between two things is not a concept of its own. It is a stream.

A role granted to a user is not a list inside the user. It is a grant, with its own identity and its own events: Role Granted, then Role Revoked. Each event carries the identities of the user and of the role.

- A connection belongs to neither of the things it connects.
- It keeps its history after it ends.
- How many connections a thing may have is an invariant. Example: a post has exactly one owner.
- That both things exist when the connection begins is an invariant.

## Time

Every event is recorded at a moment. The system gives it, inside the transaction, and no command's data can set it.

When a fact happened in the world is data of the event. Only the events that need it declare it, each under the name it has in the domain. Example: Entry Posted carries an entry date, so an entry dated December 31 may be recorded on January 5.

- The order of events is their position in the log, never a date. An entry dated in the past is a new event at the end of the log.
- An invariant about when a fact happened reads the date the event carries. Example: the invariant about closed periods reads the entry date.
- A projection or a query that depends on time says which one it reads. The balance on December 31 reads the entry date. What was known on December 31 reads the moment of recording.

A moment arriving is an event like any other. The clock is an actor that issues a command when a moment arrives, and reactions take it from there.

## Where this departs from event sourcing

### Concepts event sourcing does not have

| Here | In event sourcing | Why it is a concept here |
| --- | --- | --- |
| Actor | Data attached to a command or an event, such as a user id | Authorizations, invariants and reactions refer to who acts, and a human, an AI, an automation and the clock all act. |
| Authorization | Left to the application around the model | Who may ask is part of the business. It also covers queries, which no invariant can reject, and it is checked only at the entry. |
| Query | Comes from CQRS, which usually goes along with event sourcing | It is the reading side of the model, as Command is the writing side. |
| A connection as a stream | Left to each model | A connection must belong to neither of the things it connects. |

### Names that differ

| Here | Usual name | Why the name here |
| --- | --- | --- |
| Log | Event store | It names the ordered list, not the software that keeps it. |
| Stream, for a thing with identity | Aggregate or entity | Aggregate also means a consistency boundary, which the guarantee removes. |
| Reaction | Policy, process manager or saga | It says what it does: an event is answered with a command. |
| Effect | Side effect, usually handled with an outbox | It names the act, not the mechanism. |
| Aggregation | No fixed name | It means summarizing data. It is not an aggregate. |

### What the guarantee makes unnecessary

Event sourcing usually assumes work spread over several transactions. These concepts exist to handle that, and under the guarantee they have no job to do.

| Concept | Why it is not needed |
| --- | --- |
| Aggregate as a consistency boundary | The whole log is one boundary. An invariant may read anything. |
| Eventual consistency | The State is never behind the log. |
| Expected version and conflict retries | Transactions run one at a time. |
| Saga and compensation | A chain of reactions commits whole or not at all. They remain only around effects. |
| Idempotent projection handlers | An event is applied to the State exactly once, with its own recording. |
| Snapshot | The State is already kept current. |

## Modeling a domain

Answer these questions in order:

1. **What happens?** The events.
2. **Who can want it?** The actors, the commands and the authorizations.
3. **What has identity?** The streams, including the connections between things.
4. **What can never be true?** The invariants.
5. **What must be known now?** The projections, and the queries that read them.
6. **What follows by itself?** The reactions, and the effects that reach the outside.

A model is complete when:

- every command produces events or a rejection;
- every event changes some state, or requests an effect;
- every command that starts a transaction, and every query, is allowed by at least one authorization;
- every invariant can be broken by at least one command;
- every projection is used by an invariant or a query;
- every chain of reactions ends;
- every effect brings its result back as a command.

## DSL

The language built on this metamodel is not defined yet. This section says how it relates to the metamodel.

A model written in the language does not declare streams, projections, queries and invariants one by one. It declares concepts of the language, and those are derived from them.

| Language concept | What it declares | What is derived from it |
| --- | --- | --- |
| **Entity** | A thing with identity, and its structure | Its stream, the projection of its current state, the queries that read it and the invariants its structure states |
| **Association** | A connection between entities | The stream of the connection, and the invariants for the existence of both ends and for how many |

Examples:

- Account is an entity with a code and a name. From it come the stream of each account, the projection of the accounts as they are now, the query that reads an account and the invariant that every account has a code.
- "An account has at most one parent account" is an association. From it come a stream for each such connection, as described under [Connections between things](#connections-between-things), and the invariants that both accounts exist and that an account has at most one parent.

Entity and Association are concepts of the language, not of the metamodel. What they mean is given entirely by what is derived from them.

What no concept of the language derives is declared directly, with the concepts of the metamodel. Example: the invariant that debits equal credits in every entry.

## Open questions

- Whether a rejected command is recorded.
- How an old event is read after the model changes.
- A fact that happened outside the system and cannot be rejected.
- Whether events and commands are derived in the language or declared directly.

## Background

The concepts draw on event sourcing, CQRS, domain-driven design, event storming and the decider pattern, and on the [itemis definition of a metamodel](https://www.itemis.com/en/glossary/metamodel/). The design was worked out in conversation with Claude, Anthropic's AI model.
