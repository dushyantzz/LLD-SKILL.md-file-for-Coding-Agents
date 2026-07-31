# Interface & Contract Design

Applies to: public function signatures, class boundaries, API request/response
shapes — anywhere other code depends on a stable "contract."

## Keep signatures small and explicit

**Violation:**
```
def process(data, mode, flag1=False, flag2=False, extra=None, config=None):
    ...
```
Caller has no idea what `flag1`/`flag2` do without reading the body. Too many
optional params usually means the function is doing more than one job.

**Fix:** name the intent, split if needed.
```
def process_order(order: Order, strategy: ProcessingStrategy) -> Result:
    ...
```
If truly many optional parameters are needed, group them into a config
object/dataclass with named fields rather than positional flags.

## Return types should be predictable, not "sometimes this, sometimes that"

**Violation:**
```
def find_user(user_id):
    if found:
        return user_object
    else:
        return False   # inconsistent type with the success case
```

**Fix:** consistent type — use `None`/`Optional`, a result type, or raise
(see error-handling.md) — but never silently switch shape.
```
def find_user(user_id) -> Optional[User]:
    ...
```

## Interface segregation for public contracts

Don't force consumers of an interface to depend on methods they don't use.
A `Repository` interface with `save`, `delete`, `archive`, `bulk_export` forces
every implementation (including test fakes) to implement all four even if a
given consumer only ever calls `save`. Split into focused interfaces
(`Readable`, `Writable`, `Archivable`) and compose only what's needed.

## API contract stability (Tier 3)

- Additive changes (new optional field) are safe; changing/removing an
  existing field's meaning is a breaking change — version the endpoint or
  the payload schema instead of mutating it silently.
- Document what happens on the edges: empty list vs. missing field vs. null
  — pick one consistent convention and apply it everywhere, don't mix.
- Prefer explicit status/error codes over overloading a 200 response with an
  `"error"` field buried in the body.

## Quick self-test for any interface you design

- Could a caller misuse this by guessing wrong, or is the correct usage
  obvious from the signature alone?
- If I need to change this later, is it an additive change or a breaking
  one — and do I know the difference in this case?
- Does every method in this interface make sense for every implementer, or
  am I forcing an unrelated method on someone?
