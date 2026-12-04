# Rules for working in this repository

These rules hold for people and for agents. "The owner" is the owner of this repository. When a rule gets in the way, stop and ask the owner.

[README.md](README.md) is the metamodel. This file says how to work on it and which decisions are settled.

## What this repository is for

The metamodel is the basis for a language (a DSL) for describing event-sourced business domains. The language will be written in TypeScript, with TypeScript as its notation and its tests run with Bun. Accounting is the domain used to work it out.

The language does not exist yet. Until it does, this repository holds only the metamodel, as text.

[hnordt/qms](https://github.com/hnordt/qms) is a running system by the same owner, built under the same guarantee: every command runs in one SQLite transaction. Read it to see how a decision plays out in practice.

## Writing the README

- No code. Only markdown, with simple definitions, tables and examples in plain sentences.
- Every example comes from accounting, unless accounting has no case for it.
- Write only what is true now. No history and no reasons: git keeps the history, and the reasons are in this file.
- Say each thing in one place and link to it from the others.
- The README stays a draft until the owner says otherwise.

## Language

- English: the README, this file, commit messages and pull requests.
- Brazilian Portuguese: talking to the owner. Use plain language, and when something is the owner's to decide, give a recommendation with it.

## Settled decisions

Do not reopen these as part of other work. Changing one is the purpose of its own change, proposed to the owner first, with the new reason.

| Decision | Reason |
| --- | --- |
| Everything a command causes happens in one synchronous transaction. | It is the owner's premise for the system, not an implementation choice. Do not propose aggregates as boundaries, sagas or eventual consistency. |
| The metamodel is heavily inspired by event sourcing and departs from it openly. | Event sourcing is a way of storing facts, not a language for modeling a business, so being faithful to it would leave gaps or force names. |
| A connection between things is a stream of its own, and how many is an invariant. | A connection must belong to neither of the things it connects. An Association concept with roles and multiplicities was tried and dropped for this simpler form. |
| A connection is never a property of one of its ends, and never built by one constructor with many parameters. | The first creates a dependency between parent and child. The second reads like a function with many branches, which the metamodel exists to avoid. |
| Actor is a concept, although event sourcing treats it as data attached to a command. | Invariants and reactions refer to who acts, and a human, an AI, an automation and the clock all act. |
| KerML and SysML v2 are sources of ideas only. The metamodel does not conform to them, and the meta-metamodel (M3) is not defined. | Defining M3 would commit every future concept to another language's vocabulary. The MOF levels were removed for the same reason. |

## Changing the metamodel

- A new concept, or a name that differs from the usual one in event sourcing, is added to "Where this departs from event sourcing" in the same change.
- A question that gets answered leaves "Open questions" in the same change.
- A decision that becomes settled gets a row in the table above, with its reason.
- Keep the conditions under "A model is complete when" in step with the concepts.

## Making changes

- Make small commits directly on `main`. Open a pull request only when the owner asks for one.
- One purpose per commit.
