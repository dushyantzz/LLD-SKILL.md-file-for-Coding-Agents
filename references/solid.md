# SOLID — Violations and Fixes

Read only the section(s) relevant to the current decision. Examples use
Python-ish pseudocode; the principle transfers to any language.

## S — Single Responsibility

A class/function should have exactly one reason to change.

**Violation:**
```
class OrderProcessor:
    def process(self, order):
        self.validate(order)
        self.charge_card(order)
        self.save_to_db(order)
        self.send_confirmation_email(order)
```
Payment logic, persistence, and notifications all live in one place. A change
to email templates now risks breaking order processing.

**Fix:** split by responsibility, compose them.
```
class OrderProcessor:
    def __init__(self, validator, payment_gateway, repo, notifier):
        self.validator = validator
        self.payment_gateway = payment_gateway
        self.repo = repo
        self.notifier = notifier

    def process(self, order):
        self.validator.validate(order)
        self.payment_gateway.charge(order)
        self.repo.save(order)
        self.notifier.send_confirmation(order)
```
Each collaborator can now change, be tested, or be swapped independently.

## O — Open/Closed

Code should be open for extension, closed for modification — adding a new
case shouldn't require editing existing, working branches.

**Violation:**
```
def calculate_discount(customer_type, amount):
    if customer_type == "regular":
        return amount * 0.95
    elif customer_type == "premium":
        return amount * 0.90
    elif customer_type == "vip":
        return amount * 0.80
    # every new tier = another edit here, risk of breaking existing tiers
```

**Fix:** extension point via a small interface/registry, not a growing
if/elif chain.
```
class DiscountStrategy:
    def apply(self, amount): raise NotImplementedError

class RegularDiscount(DiscountStrategy):
    def apply(self, amount): return amount * 0.95

class PremiumDiscount(DiscountStrategy):
    def apply(self, amount): return amount * 0.90

DISCOUNTS = {"regular": RegularDiscount(), "premium": PremiumDiscount()}

def calculate_discount(customer_type, amount):
    return DISCOUNTS[customer_type].apply(amount)
```
Adding a tier means adding a class + registry entry — zero risk to existing
tiers. (Only worth doing at Tier 2/3 — a 2-branch if/else for a Tier 0/1
script doesn't need this.)

## L — Liskov Substitution

A subclass must be usable anywhere its parent is, without breaking behavior.

**Violation:**
```
class Bird:
    def fly(self): ...

class Penguin(Bird):
    def fly(self):
        raise NotImplementedError("Penguins can't fly")
```
Any code that calls `bird.fly()` polymorphically now breaks on `Penguin`.

**Fix:** model the actual capability, don't force an inheritance relationship
that doesn't hold.
```
class Bird: ...
class FlyingBird(Bird):
    def fly(self): ...
class Penguin(Bird):
    def swim(self): ...
```

## I — Interface Segregation

Don't force a class to implement methods it doesn't need.

**Violation:**
```
class Worker:
    def work(self): ...
    def eat(self): ...   # a Robot worker doesn't eat

class Robot(Worker):
    def eat(self):
        raise NotImplementedError
```

**Fix:** split into smaller, focused interfaces.
```
class Workable:
    def work(self): ...
class Eatable:
    def eat(self): ...

class Human(Workable, Eatable): ...
class Robot(Workable): ...
```

## D — Dependency Inversion

High-level logic should depend on abstractions, not concrete low-level
details.

**Violation:**
```
class ReportGenerator:
    def __init__(self):
        self.db = PostgresConnection()  # hardcoded concrete dependency

    def generate(self):
        data = self.db.query("SELECT ...")
        ...
```
Can't test `ReportGenerator` without a real Postgres instance. Can't swap
databases without editing this class.

**Fix:** depend on an interface, inject the implementation.
```
class DataSource:
    def query(self, sql): raise NotImplementedError

class PostgresDataSource(DataSource):
    def query(self, sql): ...

class ReportGenerator:
    def __init__(self, data_source: DataSource):
        self.data_source = data_source

    def generate(self):
        data = self.data_source.query("SELECT ...")
        ...

# tests can inject a FakeDataSource with canned data
```
