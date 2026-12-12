---
description: Abstract for the talk "Beyond assertEquals: Getting Creative with Tests" by Emanuel Trandafir.
keywords: testing, junit5, bdd, parameterized tests, property-based testing, dynamic tests, java, test design
---

# [talk] Beyond assertEquals: Getting Creative with Tests

[`#community`](/#community)

## Abstract

AI can write a hundred tests in seconds. Most of them tell you nothing.
They run green, repeat the implementation, and say little about what the system is supposed to do.

But tests can be more than a safety net.
Done well, they are the clearest description of your domain rules,
in a form that always stays in sync with the code.
Writing them forces you to understand the rules yourself,
and reading them lets everyone else understand them too.

In this talk, we get creative with JUnit to express business rules clearly.
We turn parameterized tests into BDD-style specifications,
generate cases with dynamic tests,
and state what should always hold with property-based testing.

You will leave with practical techniques to understand what your software really does,
and to explain it to others — whether they are teammates, reviewers, or AI agents.

## Takeaways

- **Juniors** — a shift in mindset: tests as documentation, not just a green checkmark
- **Mids** — concrete JUnit techniques: parameterized tests as BDD specs, dynamic tests, property-based testing
- **Seniors** — a sharper lens for reviewing test suites: are they describing the domain, or just mirroring the code?

*[See all talks](../)*
