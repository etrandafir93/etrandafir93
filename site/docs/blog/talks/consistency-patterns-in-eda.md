---
description: Abstract for the talk "Consistency Patterns in Event-Driven Architecture" by Emanuel Trandafir.
keywords: event-driven architecture, consistency, coordination, outbox pattern, inbox pattern, saga, idempotency, dual write, distributed systems, java
---

# [talk] Consistency Patterns in Event-Driven Architecture

[`#community`](/#community)

## Elevator Pitch

As AI writes more and more of our code,
what actually matters for engineers is shifting —
it's less about typing out the implementation
and more about knowing how to design systems that hold up.

Data consistency in distributed systems is a perfect example:
no prompt is going to save you when your database rolls back,
but your message broker already published that domain event.

This talk breaks down the patterns —
Outbox, Inbox, Sagas, idempotent consumers —
so you walk away actually knowing which one to reach for and why.

## Abstract

Distributed systems have a dirty secret.
Your message broker swears the domain event is published —
others are already listening,
already reacting to this new order.
But then,
in a split second,
your database rolls back.
A constraint violation.
Something breaks.
And now the entire system knows about an order that never actually existed.

This talk covers the patterns that prevent that chaos:
the Dual Write problem,
Outbox and Inbox patterns for consistency between database and event stream,
idempotent consumers,
and Sagas — Orchestration and Choreography.

You'll leave knowing which pattern solves which problem,
when to use each,
and what you're really trading off with eventual consistency.

## Takeaways

- **Juniors** — a name and a mental model for bugs we've seen but couldn't explain
- **Mids** — a concrete pattern catalogue: when to reach for Outbox, Inbox, Saga, or idempotency
- **Seniors** — sharper trade-off intuition for consistency vs. complexity in system design decisions

---

Presented in 2026 at:

- 🇵🇱 [GeeCON Krakow](https://geecon.org)
- 🇧🇬 [JPrime Sofia](https://jprime.io)
- 🇧🇪 [Devoxx Belgium Antwerp](https://devoxx.be)
- 🇲🇦 [Devoxx Morocco Casablanca](https://devoxx.ma)

*[See all talks](../)*

<div style="display: flex; gap: 0.75rem; flex-wrap: wrap; margin: 1.5rem 0;">
  <a href="../../../img/bg1.jpg" target="_blank"><img src="../../../img/bg1.jpg" style="height: 160px; width: auto; border-radius: 6px; cursor: zoom-in;"></a>
  <a href="../../../img/bg2.jpg" target="_blank"><img src="../../../img/bg2.jpg" style="height: 160px; width: auto; border-radius: 6px; cursor: zoom-in;"></a>
  <a href="../../../img/be1.jpg" target="_blank"><img src="../../../img/be1.jpg" style="height: 160px; width: auto; border-radius: 6px; cursor: zoom-in;"></a>
  <a href="../../../img/mo2.jpg" target="_blank"><img src="../../../img/mo2.jpg" style="height: 160px; width: auto; border-radius: 6px; cursor: zoom-in;"></a>
  <a href="../../../img/mo1.jpg" target="_blank"><img src="../../../img/mo1.jpg" style="height: 160px; width: auto; border-radius: 6px; cursor: zoom-in;"></a>
</div>
