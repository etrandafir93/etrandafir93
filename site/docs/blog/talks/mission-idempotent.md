---
description: Abstract for the talk "Mission: Idempotent — Handling Retries, Duplicates and Race Conditions" by Emanuel Trandafir.
keywords: idempotency, retries, concurrency, payments, race conditions, distributed systems, java, devoxx
---

# [talk] Mission: Idempotent — Handling Retries, Duplicates and Race Conditions

[`#community`](/#community)

## Abstract

I click "Pay". The spinner spins... and spins... and stops. 504_GATEWAY_TIMEOUT.
Did my money leave? I have no idea.
If I retry, I might pay twice. If I don't, I might pay never.
So I hover over the button... and sweat.

On the client side, retries feel like the safe fix, but they hide a trap.
Retry a payment, and you may charge twice.
Retry an update, and you may erase someone else's.
The client can't tell whether the first attempt worked, so the problem lands on the server.

So how should the server handle a request that arrives twice?
There's no single best practice, so we'll compare two.
Take one account balance: one API sets it to a new value, the other adds to it.
We'll hit both with duplicates, concurrent writers, and replays, and see where each one breaks.

One design handles duplicates but breaks under concurrent writes.
The other handles concurrent writes but isn't idempotent.
Versions and idempotency keys fix them, but each brings its own complexity.
Together we'll explore both and learn when to use each, so retries stop being a gamble.

## Elevator Pitch

On the client side, a timeout tells us nothing: the request may have succeeded, failed, or still be running.
So we retry, and now a payment might be charged twice, or an update might overwrite someone else's.
Retries feel like the safe fix, but they only move the problem to the server.

On the server side, we take one account balance and build two APIs: one that sets the new value, and one that adds to it.
We hit both with duplicates, concurrent writers and replays, and see where each one breaks.
We'll leave knowing the trade-offs, and when to use versions, idempotency keys, or both.

## Takeaways

- **Juniors** — a mental model for why retries are dangerous and what idempotency actually means
- **Mids** — a concrete comparison: set-based vs. additive APIs, and where each one breaks
- **Seniors** — sharper trade-off intuition for versions, idempotency keys, and when to reach for each

## Submitted to

- 🇬🇷 [Devoxx Greece Athens](https://devoxx.gr) *(April 2027 — under review)*

*[See all talks](../)*
