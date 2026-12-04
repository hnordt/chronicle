# Chronicle

Chronicle is a draft way to describe and run event-sourced business domains, using accounting as a model.

> **Status: draft.** The concepts and definitions here are still being worked out and will change.

It has three parts:

| Part | What it says |
| --- | --- |
| [Metamodel](metamodel.md) | Which concepts a model is made of, and what they mean. |
| [DSL](dsl.md) | The language a model is written in. What is declared in it is derived into the concepts of the metamodel. |
| [Runtime](runtime.md) | What the system that runs a model must guarantee. |

A model is written in the DSL, means what the metamodel says, and holds only on a runtime that gives the guarantees.

## From a model to a running system

| Stage | Part | What it gives | Defined under |
| --- | --- | --- | --- |
| Parse | DSL | A model with a valid form | [Parse](dsl.md#parse) |
| Derive | DSL | The derived model, in the concepts of the metamodel | [Derive](dsl.md#derive) |
| Check | DSL | A derived model that is complete and refers only to what exists | [Check](dsl.md#check) |
| Explain | DSL | Where each derived thing came from | [Explain](dsl.md#explain) |
| Execute | Runtime | The transaction, with its guarantees | [The guarantee](runtime.md#the-guarantee) |
| Plan | Runtime | What a command would cause, without recording it | [Plan](runtime.md#plan) |
| Explain | Runtime | Why a command had its outcome | [Explain](runtime.md#explain) |

The derived model is the boundary between the two parts: the DSL ends at it and the runtime begins at it.

## Research

Ideas still under study are kept apart, in [research](research/). The first is [testing](research/testing.md).

## Background

The concepts draw on event sourcing, CQRS, domain-driven design, event storming and the decider pattern, and on the [itemis definition of a metamodel](https://www.itemis.com/en/glossary/metamodel/). The design was worked out in conversation with Claude, Anthropic's AI model.
