# Testing

> **Research.** An idea under study. It is not part of the metamodel, the DSL or the runtime.

This note looks at how a model can be tested with what Chronicle already defines.

## Scenario

A scenario is an example that a model must satisfy. It states three things:

| Part | What it states |
| --- | --- |
| **Given** | The events already in the log. |
| **When** | One command, with its actor. |
| **Then** | The expected outcome: the events produced, or a rejection and what refused it. |

Examples:

- Given Account Opened for Cash and Account Opened for Revenue, when Post Entry debits Cash and credits Revenue by the same amount, then Entry Posted.
- Given Period Closed for December, when Post Entry carries an entry date of December 20, then the command is rejected by the invariant that no entry is dated in a closed period.

## Why it fits

- A scenario is data, like the model, as said under [Notation](../dsl.md#notation).
- Running a scenario is a [plan](../runtime.md#plan): the State is built from the given events, the command is planned and the outcome is compared with the expected one. Nothing is recorded and no effect is carried out.
- The same command against the same State always has the same outcome, as said under [Command](../metamodel.md#command). So a scenario always gives the same result.

## What it adds to check

[Check](../dsl.md#check) says that a model is complete. A scenario says that a model does what the business expects.

The invariants of a model are derived, not written. A scenario is how a modeler confirms that what was derived is what was meant.

## Open points

- Whether a model with a failing scenario may run.
- Whether scenarios are declared with the model or apart from it.
- How a scenario states what the runtime normally gives: the actor and the moment of recording.
- Whether the given events must be a history the model would have accepted, or may be any events.
- Whether the expected outcome may also state a part of the State, or the effects requested.
