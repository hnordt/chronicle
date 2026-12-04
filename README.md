# Metamodel

This repository defines a draft way to describe and run event-sourced business domains, using accounting as a model.

> **Status: draft.** The concepts and definitions here are still being worked out and will change.

It has three parts:

| Part | What it says |
| --- | --- |
| [Metamodel](metamodel.md) | Which concepts a model is made of, and what they mean. |
| [DSL](dsl.md) | The language a model is written in. What is declared in it is derived into the concepts of the metamodel. |
| [Runtime](runtime.md) | What the system that runs a model must guarantee. |

A model is written in the DSL, means what the metamodel says, and holds only on a runtime that gives the guarantees.

## Background

The concepts draw on event sourcing, CQRS, domain-driven design, event storming and the decider pattern, and on the [itemis definition of a metamodel](https://www.itemis.com/en/glossary/metamodel/). The design was worked out in conversation with Claude, Anthropic's AI model.
