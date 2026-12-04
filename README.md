# Metamodel

This repository defines a draft metamodel for describing event-sourced business domains, using accounting as a model.

> **Status: draft.** The concepts and definitions here are still being worked out and will change.

## What a metamodel is

A metamodel is the language a model is written in. It answers three questions:

1. **Concepts.** Which kinds of element exist?
2. **Connections.** How may those elements be connected?
3. **Rules.** Which extra conditions must a valid model satisfy?

Each level is the language of the level below it.

| Level | What it is | Example |
| --- | --- | --- |
| M0 | The running system | The Cash account, entry 4521 |
| M1 | The model | Account, Entry, Post Entry |
| M2 | The metamodel | Entity, Association, Event, Invariant |
| M3 | The meta-metamodel | What every concept of the metamodel is made of |

## Concepts

| Concept | Definition |
| --- | --- |
| **Value** | An object with no identity of its own. It is defined only by its characteristics. Example: an amount of money. |
| **Entity** | An object with its own identity. It stays itself while it changes. Example: an account. |
| **Association** | A connection between entities. It exists only between them and belongs to neither. Example: a role granted to a user. |
| **Actor** | Something that acts in the system: a human, an AI or an automation. |
| **Command** | An intention of an actor. It may be rejected. |
| **Event** | A fact that happened. It never changes. |
| **Invariant** | A rule that must always be true. |
| **State** | What is true at a given point, derived from the events that happened up to that point. |
| **Projection** | A definition of how a part of the State is derived from events. |

How they connect: an Actor issues a Command about Entities, Values and Associations. Invariants judge it against the State. If it passes, an Event is born, and Projections update the State.

These are categories, not things. A domain supplies the things, and choosing a category for each one is a modeling decision.

## Association

An association is a thing of its own, not a property of one of its ends. A role granted to a user is not a list inside the user. It is a grant that exists between the user and the role.

An **association** is the type, such as Grant. A **link** is one concrete connection, such as the grant of the editor role to Ana.

An association has two **ends**. For each end it must define:

- the **entity** at that end;
- the **role** that entity plays in the association;
- the **multiplicity** of that role.

Every link:

- has its own identity;
- can begin only if both ends exist;
- keeps its history after it ends;
- never outlives one of its ends.

### Multiplicity

The multiplicity of a role says how many entities may play that role for one entity at the other end.

| Multiplicity | Meaning |
| --- | --- |
| 0..1 | At most one |
| 1 | Exactly one |
| 0..* | Any number |
| 1..* | At least one |

### Example: a user owns many posts

"A user owns many posts" is modeled as an association, Ownership, with a role and a multiplicity at each end.

| Entity | Role | Multiplicity | Reads as |
| --- | --- | --- | --- |
| User | owner | 1 | A post has exactly one owner. |
| Post | post | 0..* | An owner has any number of posts. |

The sentence itself only gives the second row. Whether a post must have exactly one owner is a decision the model has to make, and the multiplicity of the owner role is where it is written down.

### More examples

**Grant**: a user holds many roles, and a role is held by many users.

| Entity | Role | Multiplicity | Reads as |
| --- | --- | --- | --- |
| User | holder | 0..* | A role has any number of holders. |
| Role | role | 0..* | A holder has any number of roles. |

**Entry in Period**: an entry is in exactly one period.

| Entity | Role | Multiplicity | Reads as |
| --- | --- | --- | --- |
| Entry | entry | 0..* | A period has any number of entries. |
| Period | period | 1 | An entry has exactly one period. |

Any rule about an association that is not a count of links is an invariant. Example: the same user cannot hold the same role twice at once.

## Projection

A projection is what projects the State. The State is the result, and a projection is the definition that produces one part of it from events.

Every part of the State:

- is defined by a projection;
- is derived from events and from nothing else;
- can be discarded and rebuilt from the events at any time.

A projection exists because something needs it: an invariant that must check it, or a question someone asks. Example: whether a period is open or closed is a projection of the events that opened and closed it.

### Aggregation

An aggregation is a form of projection. It summarizes many entities or links into one value per group.

An aggregation defines:

- a **measure**: count, sum, minimum or maximum;
- a **source**: the entities or links it reads;
- a **grouping** (optional): what the measure is computed by;
- a **filter** (optional): which entities or links are included.

Examples:

- **Users by city**: count of users, by city.
- **Balance**: sum of posting amounts, by account.
- **Trial balance**: sum of posting amounts, by account, for the entries in one period.

Here aggregation means summarizing data. It is not the whole-and-part aggregation of UML or the aggregate of domain-driven design.

## Rules

Rules come in three kinds.

| Kind | What it says | Example |
| --- | --- | --- |
| Constitutive | What a thing is | A link cannot exist without its two ends. |
| Restrictive | What may never be true | Debits must equal credits. A closed period takes no entry. |
| Transformative | What happens when | When an entry is posted, account balances change. |

Constitutive rules are part of the concept and are never optional. Restrictive rules are invariants. Transformative rules say how a command becomes events and how events change the state. The second part is what projections define.

## Modeling a domain

Answer these questions in order:

1. **What happens?** The events.
2. **Who can want it?** The actors and commands.
3. **What exists?** The values, entities and associations, with the multiplicity of each association.
4. **What can never be true?** The invariants.
5. **What must be known now?** The state, and the projections and aggregations that produce it.

A model is complete when:

- every command produces an event or a rejection;
- every event changes some state;
- every invariant is checked in one defined place;
- every projection is used by an invariant or a query.

## Open questions

- Associations with more than two ends, such as entry, account and cost center.
- Rules over a set of links, such as the lines of one entry balancing.
- The date of a fact versus the date it was recorded.
- What distinguishes a human, an AI and an automation as actors.

## Background

The concepts draw on domain-driven design, event sourcing, UML and MOF, and the [itemis definition of a metamodel](https://www.itemis.com/en/glossary/metamodel/). The design was worked out in conversation with Claude, Anthropic's AI model.
