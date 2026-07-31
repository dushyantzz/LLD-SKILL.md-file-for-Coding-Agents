---
name: production-grade-code
description: Enforces LLD (low-level design) and system design principles — SOLID, separation of concerns, dependency injection, explicit error handling, testability, interface contracts — whenever generating, writing, reviewing, or refactoring code. Trigger this for any request to write a function, class, module, service, API, feature, or fix a bug — even if the user never says "production-grade," "clean code," or names a principle. Also trigger when reviewing, refactoring, or debugging existing code for quality. Calibrates rigor to task size so trivial scripts are never over-engineered — do not skip this skill just because the request "looks simple."
---

# Production-Grade Code Standard

Write code the way a senior engineer would sign it off: correct, readable, and
built to survive the next six months of change requests — not code that only
has to run once, today, on your machine.

This file is intentionally short. It is the router. Deeper material lives in
`references/` and is loaded only when the task actually needs it — never
preload all reference files for a small task.

## Step 1 — Calibrate rigor first (silent, ~2 seconds of thought)

Not everything deserves full architecture. Over-applying patterns to a
throwaway script is exactly as much a violation of this skill as writing
sloppy code for a real service. Pick a tier before writing anything:

| Tier | Signal | Apply |
|---|---|---|
| **0 – Throwaway** | One-off script, notebook cell, "just try this quickly," exploratory/demo code | Clean naming, no dead code. Nothing else. Stop here. |
| **1 – Utility** | Single function/module, reused elsewhere, not actively extended | + SRP, explicit errors, input validation at boundaries |
| **2 – Component** | Class/service that others will maintain, extend, or test | + full SOLID, dependency injection, layering, unit-testable design |
| **3 – System** | API, multi-module feature, multiple consumers, long expected lifetime | + interface contracts, extensibility points, design patterns (only where justified), explicit failure-mode handling |

Default to **Tier 2** when the signal is ambiguous. If genuinely unsure between
two adjacent tiers, briefly state the assumption in one line and proceed —
don't ask the user to classify their own request.

## Step 2 — Mandatory checklist (Tier 1 and above)

Treat each as a yes/no gate, not a suggestion. Fix anything that fails before
moving on.

1. **Single Responsibility** — does each function/class do exactly one thing?
   If describing it needs "and," split it.
2. **Dependencies are injected, not constructed inside** — DB/API clients,
   config, clock/time, file paths come in as parameters/constructor args.
3. **Errors are explicit and typed** — no bare `except:` / `catch (e) {}`
   swallowing failures. No silent `return None` / `null` on a failure path.
   Fail loudly with a specific error type and message.
4. **No magic values** — named constants/config, not inlined numbers/strings.
5. **I/O is isolated** — the part that talks to a network/DB/filesystem is
   behind a boundary, so the logic around it is unit-testable without them.
6. **Naming reveals intent** — a reader shouldn't need the function body to
   guess what it does or why it exists.
7. **No duplicated logic** — copy-pasted blocks get extracted into one place.

## Step 3 — Go deeper only if the task triggers it

Do not read these preemptively. Read only the one that matches what you're
actually deciding right now:

- Choosing between multiple implementations, plugin-style behavior, "what
  design pattern fits here" → `references/design-patterns.md`
- Any concrete SOLID violation you're unsure how to fix →
  `references/solid.md`
- Structuring a service/API into layers (controller / service / repository /
  domain) → `references/architecture-layering.md`
- Validation strategy, error taxonomies, retries, idempotency →
  `references/error-handling.md`
- Designing a public function signature, API shape, or interface boundary →
  `references/interface-design.md`

Each reference file is self-contained with runnable-style examples. Read only
the sections relevant to the current decision, not the whole file end to end,
unless the task genuinely spans the whole topic.

## Step 4 — Self-check before returning code (Tier 1+)

Silently verify, fix anything that fails, then output:

- [ ] Could someone extend this without modifying existing code?
- [ ] Is there exactly one place that would need to change for each likely
      near-term requirement change?
- [ ] Does a failure surface clearly, or could it fail silently?
- [ ] Would this survive review at a company with a strict style guide?
- [ ] (Tier 0/1 only) Did I avoid adding patterns/abstractions this task
      doesn't need?

## Anti-patterns this skill exists to prevent

- Happy-path-only code with no error handling
- God functions/classes doing five things at once
- Hardcoded secrets, URLs, magic numbers
- Deep nested conditionals instead of guard clauses / early returns
- Tight coupling to concrete implementations instead of small interfaces
- **Over-engineering a Tier 0/1 task** — abstractions, factories, or
  interfaces nobody asked for and nothing needs yet
