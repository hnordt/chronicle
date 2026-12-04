# DSL

The DSL is an optional language a model may be written in. A model may also be built by hand, with the [constructs](runtime.md#constructs) of the runtime. The DSL is built on the [metamodel](metamodel.md) and is one of the three parts described in the [README](README.md).

The language is not defined yet. This document says how it relates to the metamodel.

## What the DSL adds

A model built by hand is code, and the runtime cannot read what code does. A model written in the DSL is data, and that is what the DSL adds:

- It can be [parsed](#parse), [checked](#check) and [explained](#explain) before it runs.
- It can be stored, compared with another version and sent.
- What is derived from it keeps [what the code must keep](runtime.md#what-the-code-must-keep), because the derivation writes that code and no author does.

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

## From a model to the derived model

A model goes through three stages before it runs. The [README](README.md#from-a-model-to-a-running-system) shows them next to the stages of the runtime.

### Parse

The model is parsed against the schema of the language, which is written with Zod. Parsing answers one question: does this data have the form of a model? What fails is refused, with the place that failed.

### Derive

Every declaration is derived into the concepts of the metamodel. The result is the derived model, the intermediate representation (IR) of the model. It is data too, and it is complete before anything runs. It is made of the same [constructs](runtime.md#constructs) a model built by hand uses, and of nothing else.

The derived model is where the language ends. The [runtime](runtime.md) runs it and never sees Entity or Association.

### Check

The derived model is checked before it runs. Check answers what parsing cannot:

- Every reference points to something declared. Example: an association names entities that exist.
- Every condition under [Modeling a domain](metamodel.md#modeling-a-domain) holds.

A model that fails check never runs.

### Explain

Everything derived can be traced back to the declaration it came from. Example: the invariant that an account has at most one parent is explained by the association between accounts.

## Open questions

- How a model states a condition or a computation as data. Example: debits equal credits in every entry.
- Whether events and commands are derived in the language or declared directly.
