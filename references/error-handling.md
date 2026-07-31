# Error Handling & Validation

## Validate at the boundary, trust internally

Validate input where it enters the system (API handler, function called from
outside, file/CLI parser). Once past that boundary, internal code can trust
the shape of the data — don't re-validate the same thing five layers deep.

## Never swallow errors silently

**Violation:**
```
def get_user(user_id):
    try:
        return db.query(user_id)
    except Exception:
        return None
```
Caller can't tell "user not found" from "DB connection died" from "query
timed out" — all collapse to `None`, and the real cause is lost.

**Fix — specific, typed errors:**
```
class UserNotFoundError(Exception): pass
class DataSourceUnavailableError(Exception): pass

def get_user(user_id):
    try:
        result = db.query(user_id)
    except ConnectionError as e:
        raise DataSourceUnavailableError(f"DB unreachable: {e}") from e
    if result is None:
        raise UserNotFoundError(f"No user with id={user_id}")
    return result
```
Now the caller can handle each case differently (404 vs 503), and the
original exception is preserved via `from e` for debugging.

## Error taxonomy (pick categories that matter for your system)

- **Validation errors** — bad input, caller's fault → 400-class, no retry
- **Not-found errors** — resource doesn't exist → 404-class, no retry
- **Auth errors** — unauthenticated/unauthorized → 401/403-class, no retry
- **Transient/infra errors** — network blip, timeout, rate limit → retryable
- **Programming errors / invariant violations** — bug in the code itself →
  should crash loudly in dev, alert in prod, never be silently caught

Map exceptions to these categories explicitly rather than one generic
`except Exception` for everything.

## Retries — only for transient errors, always bounded

```
def call_with_retry(fn, max_attempts=3, base_delay=0.5):
    for attempt in range(1, max_attempts + 1):
        try:
            return fn()
        except TransientError:
            if attempt == max_attempts:
                raise
            time.sleep(base_delay * (2 ** (attempt - 1)))  # exponential backoff
```
Never retry validation errors, auth errors, or "not found" — retrying those
just wastes time and can mask a real bug.

## Idempotency (Tier 2/3 — anything that can be retried or double-called)

If an operation might be retried (by a client, a queue, a network retry),
design it so calling it twice with the same input produces the same result
as calling it once — e.g. use an idempotency key, or make the write a
deterministic upsert rather than an unconditional insert.

## Fail fast on invariants

If a function receives state that should be structurally impossible, raise
immediately rather than continuing with unclear state:
```
def apply_discount(price, discount_pct):
    if not (0 <= discount_pct <= 100):
        raise ValueError(f"discount_pct out of range: {discount_pct}")
    ...
```
This surfaces bugs at the point of failure instead of producing a wrong
result three layers downstream where it's much harder to trace back.
