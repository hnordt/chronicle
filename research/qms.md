# QMS

> **Research.** A reading of an earlier project. It is not part of the metamodel, the DSL or the runtime.

[QMS](https://github.com/hnordt/qms) is the first attempt at what Chronicle describes. This note says what it is, what is worth taking from it and what to avoid. It was written from the documentation of QMS, not from a full reading of its code.

## What QMS is

QMS is a quality-management system built on a small declarative language. Its domain is ISO 9001: controlled documents, nonconformities, internal audits, calibration.

- A domain is data. It states models with their fields, the events that change them, the commands that raise those events, what must always hold, who may do what and what follows by itself.
- A checker reads the domain and proves what it can before anything runs.
- A runtime executes a checked domain over one SQLite database. Every change is a command that raises events in one transaction, and the log of commands and events is only ever added to.
- The state of each model is derived from the log, and replaying the log rebuilds it.
- A host around the runtime adds sign-in, HTTP, notifications and the client.

It has the same premise as Chronicle: one synchronous transaction, a log as the only truth, and a model that is data and not code.

## What is worth taking

| Strength | What it is in QMS | What it gives Chronicle |
| --- | --- | --- |
| A pipeline with a guarantee at each stage | A domain goes from written form to parsed form, to check, to an intermediate representation, to the runtime. The intermediate representation refuses a domain with any error. | It confirms the stages in the [README](../README.md#from-a-model-to-a-running-system). |
| One derivation | Whatever is inferred is inferred once, and notes are kept. The checker and the explanation read the notes and never derive again. | A rule for [Derive](../dsl.md#derive): nothing after it may derive on its own. |
| The test of every construct | The explanation renders each construct as one sentence a business person confirms, without "if" or "then". A new word must first answer five questions, among them what it means to the business and what the checker proves. | A way to keep the DSL small, and a use for [Explain](../dsl.md#explain) beyond tracing. |
| Logic stated as data | The language refuses an "or" between conditions, any negation but one, arithmetic in a value, a value two steps away and a conditional event. For each refusal it names the pattern to use instead: a count, a total, a difference of two values, one command per outcome. | The most developed answer to the open question in [dsl.md](../dsl.md#open-questions) on how a model states a condition as data. |
| A computed value is a fact | A number computed from the State enters the log as data of the event, so a replay never computes it again. | A rule for events that carry a computed value, such as a balance read at posting. |
| A fact derives its command and its event | In the second, smaller form of the language, one declared fact becomes a command and an event of the same name. | An answer to the open question on whether events and commands are derived. |
| Versions of a model | A version is saved as a draft and becomes active when published. Every command records the version it ran under. Versions are never changed. | A start for the open question in [metamodel.md](../metamodel.md#open-questions) on a model that changes. |
| Upgrades of old events | An event declares how an older shape of itself is read. An old event is read through the chain of upgrades, and the log is never rewritten. | An answer to how an old event is read after the model changes. |
| A new version judged against the real history | Before a version is published, the whole log is replayed through it, and what the history breaks is reported. | A stage Chronicle does not have yet. |
| A check that does not break what is stored | A rule added to the checker later is an error in a draft and a warning in a version already stored, which keeps running. | A way to make the checker stricter without closing a system that runs. |
| The language has a version | Every stored version records the version of the language it was written in, and keeps the meaning it had. | The same need will appear when the DSL changes. |
| Issues in the author's words | The checker locates each issue in what the author wrote, not in the derived form, and gives it a code. | A rule for [Check](../dsl.md#check). |
| A narrow way out of the runtime | The runtime reaches the world only through a store, a clock, an identity and named effects. The actor and the present moment are reserved names that no input may use. | Obligations for [runtime.md](../runtime.md), in line with [Actor](../metamodel.md#actor) and [Time](../metamodel.md#time). |
| A log that proves itself | The database refuses to change or remove a recorded command or event. Each entry holds a hash of the one before, and a head kept outside the system shows a log that was rewritten. | An obligation for audit that Chronicle states only as "never changed". |
| Automatic chains that end, proved | The checker proves that no schedule and no chain of effects puts a row back where it started. | A way to check that [every chain of reactions ends](../metamodel.md#reaction), including the clock. |
| A dry run | A command is run in a transaction that always rolls back, and each condition judged is reported. | It is the [Plan](../runtime.md#plan) of Chronicle, under another name. |

## What to avoid

| Weakness | What happens in QMS | What Chronicle does, or should do |
| --- | --- | --- |
| No metamodel | The language was defined by its implementation. The same thing has different words in each form: a model is also an entity, a step is also an evolve, a guard is also an invariant. | Keep the metamodel first, with one word for one concept. |
| Several written forms | A domain may be written in two forms, and it is parsed into a third with its own words. The smaller form came later and both stay accepted. | One written form and one derived model. |
| State as tables kept by steps | The state of a model is one table that its steps insert into and update. There are no separate projections or queries, so a report that joins models is composed outside the language. | [Projection](../metamodel.md#state-and-projection) and [Query](../metamodel.md#query) stay concepts. |
| An instruction inside a declarative language | A step says insert or update. The design calls it the one place where a programming construct enters. | Derive what a projection does from what is declared, with no instruction. |
| One owner | A row has at most one owner, set once. A many-to-many connection is a link model owned by one side. | [A connection is a stream](../metamodel.md#connections-between-things) and belongs to neither side. |
| Product needs in the core | Roles, visibility by field, confidentiality, notifications and their delivery are constructs of the language. The engine grew to tens of thousands of lines and over 150 diagnostic codes. | Keep the core to the metamodel. [Authorization](../metamodel.md#authorization) speaks only of who asks. |
| A rule outside the language needs language work | Each new kind of rule is a change to the parser, the checker, the intermediate representation and the runtime. | Decide early how a condition is stated as data, so a new rule is a new declaration and not a new construct. |
| No examples in a domain | The design says a checker cannot catch a rule that is well formed and wrong for the business. Tests live apart, in code. | The scenarios in [testing.md](testing.md). |
| Publishing replays everything under one lock | A new version rebuilds every table from the whole log in one transaction. Online, it is limited to ten thousand events. | Decide how a model changes before the log is large. |
| A history that blocks a new rule | A condition the history already breaks refuses the new version, and "only from now on" cannot be said. | Chronicle has dates in its events, so a condition can say from when it holds. This needs a decision. |
| Parts never exercised | The version of the language has never changed, so what it promises is untested. The head of the log's chain is sent out once a day, and a change after the last one is seen by nothing. | Do not state a guarantee that nothing tests. |
| Documentation tied to the code | The reference says what the code does and names the files that do it. | Chronicle says what any implementation must do. |

## Names that differ

| Here | In QMS | Note |
| --- | --- | --- |
| Plan | Trace | The dry run of one command. |
| No name yet | Plan | A new version of the model judged against the real history. |

If Chronicle takes the second idea, the two names collide.

## Open points

- Whether Plan is renamed, so that the name is free for a new version judged against the history.
- Whether versions of a model are facts in the log or are kept apart from it. QMS keeps them apart: the log holds business facts only.
- Whether a condition may say from when it holds.
- Which of the refusals of the QMS language become rules of the DSL.
