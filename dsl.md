# DSL

The DSL is the language a model is written in. It is built on the [metamodel](metamodel.md) and is one of the three parts described in the [README](README.md).

The language is not defined yet. This document says how it relates to the metamodel.

## Notation

A model is data that can be serialized as JSON. It holds no code: whatever a model states, a condition included, is stated as data.

## Concepts of the language

A model written in the language does not declare streams, projections, queries and invariants one by one. It declares concepts of the language, and those are derived from them.

| Language concept | What it declares | What is derived from it |
| --- | --- | --- |
| **Entity** | A thing with identity, and its structure | Its stream, the projection of its current state, the queries that read it and the invariants its structure states |
| **Association** | A connection between entities | The stream of the connection, and the invariants for the existence of both ends and for how many |

Examples:

- Account is an entity with a code and a name. From it come the stream of each account, the projection of the accounts as they are now, the query that reads an account and the invariant that every account has a code.
- "An account has at most one parent account" is an association. From it come a stream for each such connection, as described under [Connections between things](metamodel.md#connections-between-things), and the invariants that both accounts exist and that an account has at most one parent.

Entity and Association are concepts of the language, not of the metamodel. What they mean is given entirely by what is derived from them.

What no concept of the language derives is declared directly, with the concepts of the metamodel. Example: the invariant that debits equal credits in every entry.

## Open questions

- How a model states a condition or a computation as data. Example: debits equal credits in every entry.
- Whether events and commands are derived in the language or declared directly.
