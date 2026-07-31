# Architecture Layering (Tier 2/3)

For anything bigger than a single function — services, APIs, features with
multiple moving parts — separate code into layers with a strict dependency
direction: **outer layers depend on inner layers, never the reverse.**

## The layers

```
Controller / Route / Handler   ← receives requests, parses input, returns responses
        ↓ depends on
Service / Use-Case              ← business logic, orchestration, decisions
        ↓ depends on
Repository / Data-Access        ← talks to DB/external APIs, hides storage details
        ↓ depends on
Domain / Models                 ← plain data structures + core business rules,
                                   no framework or infra imports
```

**Rule of dependency direction:** `Domain` should never import from
`Repository`, `Service`, or `Controller`. If your domain models import an
ORM or an HTTP framework, the layering is inverted — fix it by moving that
import outward.

## Why this matters (concretely, not philosophically)

- **Testability:** `Service` can be unit tested by injecting a fake
  `Repository` — no DB needed.
- **Swappability:** switching from Postgres to Mongo only touches
  `Repository`, nothing else.
- **Change isolation:** a new API endpoint touches `Controller` +
  possibly `Service`, never `Domain`.

## Violation (everything mixed in one handler)

```
@app.post("/orders")
def create_order(request):
    data = request.json()
    if not data.get("amount") or data["amount"] <= 0:
        return {"error": "invalid amount"}, 400
    conn = psycopg2.connect(...)
    cur = conn.cursor()
    cur.execute("INSERT INTO orders ...", (data["amount"],))
    conn.commit()
    requests.post("https://email-service/send", json={...})
    return {"status": "created"}, 201
```
Validation, persistence, and notification are all inline in the route. Can't
unit test without a real DB and a real email service. Any change to any
concern risks breaking the others.

## Fixed (layered)

```
# domain.py — no framework/infra imports
class Order:
    def __init__(self, amount: float):
        if amount <= 0:
            raise ValueError("amount must be positive")
        self.amount = amount

# repository.py
class OrderRepository:
    def save(self, order: Order) -> None: raise NotImplementedError

class PostgresOrderRepository(OrderRepository):
    def __init__(self, conn): self.conn = conn
    def save(self, order):
        self.conn.execute("INSERT INTO orders (amount) VALUES (%s)", (order.amount,))

# service.py
class OrderService:
    def __init__(self, repo: OrderRepository, notifier):
        self.repo = repo
        self.notifier = notifier

    def create_order(self, amount: float) -> Order:
        order = Order(amount)          # validation happens in the domain object
        self.repo.save(order)
        self.notifier.notify_order_created(order)
        return order

# controller.py — thin, just translates HTTP <-> service
@app.post("/orders")
def create_order(request, service: OrderService = Depends(get_order_service)):
    try:
        order = service.create_order(request.json()["amount"])
        return {"status": "created"}, 201
    except ValueError as e:
        return {"error": str(e)}, 400
```

`OrderService.create_order` can now be unit tested with a fake repo and fake
notifier, no HTTP layer or DB involved. This is Tier 2/3 structure — don't
impose it on a single internal helper function (Tier 0/1).
