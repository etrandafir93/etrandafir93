---
description: Abstract for the talk "Beyond assertEquals: Getting Creative with Tests" by Emanuel Trandafir.
keywords: testing, junit, bdd, behavior driven development, property based testing, snapshot testing, parameterized tests, java, test design
---

# [talk] Beyond assertEquals: Getting Creative with Tests

[`#community`](/#community)

## Abstract

_"Do we round before or after tax?"_  
"After. Obviously."  
_"How do you know?"_  
"Well... the tests..."  
I open the tests. I close the tests.  
"...I'll get back to you."

We have hundreds of tests, all green,
and none of them can answer a simple question about our own system.
They mirror the implementation and check what the code already does.
We don't have a testing problem.
We have an understanding problem.

Behavior-Driven Development describes what a system should do
through examples written in the language of the business.
Property-Based Testing goes a step further:
instead of single examples,
it states the rules that must always hold,
from business rules to non-functional requirements
such as error handling and idempotency.
Snapshot testing pins down what users actually see,
like a CLI's output or a templated email,
and makes changes to it easier to review.

In this talk,
we take the core of each idea and apply it in plain JUnit,
with no need for a separate BDD or property-based testing framework.
The result is a test suite that describes how the system behaves,
and answers questions instead of raising them,
whether they come from a teammate, a reviewer, or an AI agent.

## Elevator Pitch

Most test suites are green,
yet they can't answer a simple question about the system they test.
We take the core ideas behind Behavior-Driven Development,
Property-Based Testing and snapshot testing,
and apply them in plain JUnit,
without a dedicated framework for each.
The result is tests that describe what the system does,
from business rules to error handling and idempotency,
in a form that teammates, reviewers and AI agents can read.

## Takeaways

- **Juniors** — a shift in mindset: tests as documentation, not just a green checkmark
- **Mids** — concrete techniques in plain JUnit: parameterized tests as BDD specs, property-based testing for business and non-functional rules, and snapshot tests
- **Seniors** — a sharper lens for reviewing test suites: are they describing the domain, or just mirroring the code?

*[See all talks](../)*
