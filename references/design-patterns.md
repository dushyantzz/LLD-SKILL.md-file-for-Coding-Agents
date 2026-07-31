# Design Patterns — Use-When / Don't-Use-When

The single biggest mistake in "clean code" output isn't missing patterns —
it's applying a pattern nobody needed. Every pattern below carries real
complexity cost. Use only when the "use when" column genuinely matches; if
it doesn't, plain functions/classes are the correct, more senior choice.

| Pattern | Use when | Don't use when | One-line shape |
|---|---|---|---|
| **Strategy** | Multiple interchangeable algorithms/behaviors selected at runtime (discount rules, sorting strategies, pricing tiers) | Only one implementation exists and no second is planned | Interface + swappable implementations, injected into the caller |
| **Factory** | Object creation logic is non-trivial or depends on runtime input (e.g. "build the right parser for this file type") | Construction is just `ClassName(args)` — no branching needed | A function/class whose only job is deciding which concrete type to instantiate |
| **Repository** | Persistence needs to be swappable/testable (DB now, different store later; want to unit test without a live DB) | A single script reading one file once | Interface over data access; concrete implementation talks to the actual store |
| **Decorator** | Need to layer optional behavior (logging, caching, retry) around a core operation without modifying it | One-off behavior only ever needed in one place | Wraps an object/function, same interface, adds behavior before/after |
| **Observer / Pub-Sub** | Multiple parts of the system must react to an event without tight coupling to the emitter | Only one listener will ever exist — just call it directly | Emitter publishes; subscribers register independently |
| **Adapter** | Need to make an incompatible interface (usually third-party) match what your code expects | You control both sides — just make them match directly | Wraps an external API into the shape your domain code expects |
| **Builder** | Constructing an object needs many optional/combinable parameters and step-by-step assembly | A constructor with 2-3 params is already clear | Step-by-step object assembly, often chained methods, ending in `.build()` |

## Quick decision check before applying any pattern

1. Does a **second variant** of this behavior exist today, or is one
   concretely planned (not hypothetical)? If no → don't add the pattern yet.
2. Is this Tier 2/3 work (see main SKILL.md)? If Tier 0/1 → don't add it.
3. Would removing the pattern make the code *shorter and just as correct*
   right now? If yes → it's premature abstraction, remove it.

Patterns exist to make future change cheap. Applied to code that isn't going
to change in that direction, they only add indirection and reading cost.
