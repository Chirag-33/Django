# Django ORM & Models — Interview Revision Notes

A structured, production-focused reference covering Django model validation, signals, field updates, custom managers & querysets, database constraints & indexes, inheritance, transactions, bulk operations, and context managers.

---

## Table of Contents

1. [Model Validation & Cleaning](#1-model-validation--cleaning)
2. [Custom Managers & Custom QuerySets](#2-custom-managers--custom-querysets)
3. [Django Signals (Best Practices & Anti-Patterns)](#3-django-signals-best-practices--anti-patterns)
4. [Updating Fields (`save()`, `update_fields`, `QuerySet.update()`)](#4-updating-fields-save-update_fields-querysetupdate)
5. [Database Constraints vs. Model Validation](#5-database-constraints-vs-model-validation)
6. [Database Indexes (`Meta.indexes`)](#6-database-indexes-metaindexes)
7. [Model Inheritance (Abstract, Proxy, Multi-Table)](#7-model-inheritance-abstract-proxy-multi-table)
8. [Multi-Database (`Multi-DB`) Routing](#8-multi-database-multi-db-routing)
9. [Transactions & `transaction.atomic()`](#9-transactions--transactionatomic)
10. [Context Managers in Python & Django](#10-context-managers-in-python--django)
11. [Bulk Operations & ORM Expressions (`F`, `Q`)](#11-bulk-operations--orm-expressions-f-q)

---

## 1. Model Validation & Cleaning

Django splits model validation into three layers. A major gotcha is that **`Model.save()` does NOT call validation automatically**—only `ModelForm.is_valid()` (and Django Admin) triggers `full_clean()` by default.

### 1.1 Field-Level Validation (`field.clean()`)
Runs on individual fields to handle type conversion (e.g., string $\to$ `int`), built-in field options (`max_length`, `null`, `blank`, `choices`), and field `validators=[...]`.

```python
from django.core.validators import MinValueValidator
from django.db import models

class Person(models.Model):
    age = models.IntegerField(validators=[MinValueValidator(0)])
```

- **Validates:** Single field value in isolation.
- **Limitation:** Does not know about other fields on the model.

### 1.2 Model-Wide Validation (`Model.clean()`)
Override `clean()` to enforce rules that span multiple fields or depend on model state.

```python
from django.core.exceptions import ValidationError
from django.db import models

class Booking(models.Model):
    start_date = models.DateField()
    end_date = models.DateField()

    def clean(self):
        if self.start_date and self.end_date and self.start_date > self.end_date:
            raise ValidationError({"end_date": "End date must be after start date."})
```

- **Validates:** Cross-field relationships and business rules.
- **Limitation:** Not called automatically on `save()`.

### 1.3 Master Validation (`Model.full_clean()`)
Runs all validation steps in strict order and raises `ValidationError` containing a dictionary of errors if any step fails:

1. `clean_fields()` — calls each field's `clean()` method.
2. `clean()` — calls your custom model-wide validation.
3. `validate_unique()` — checks `unique=True`, `unique_together`, and `UniqueConstraint`.
4. `validate_constraints()` — checks model `Meta.constraints` (Django 4.1+).

```python
booking = Booking(start_date="2026-05-10", end_date="2026-05-01")
booking.full_clean()  # Raises ValidationError
booking.save()
```

### Summary

| Method | Scope | Called Automatically? | Typical Use |
| :--- | :--- | :--- | :--- |
| `field.clean()` | Single field | Yes (via `full_clean()`) | Field constraints & type conversion |
| `Model.clean()` | Model-wide | Only via `full_clean()` | Cross-field logic |
| `Model.full_clean()` | Entire model | Only by `ModelForm` / Admin | Manual validation before `save()` |

> **Interview Takeaway:** If you create or update models outside a `ModelForm` (e.g., in service functions, scripts, or DRF views without model serializers), explicitly call `obj.full_clean()` before `obj.save()`.

---

## 2. Custom Managers & Custom QuerySets

Every Django model has at least one `Manager` (default: `objects`) that acts as the interface between your Python model class and database queries, returning `QuerySet` instances.

### 2.1 Why Use Custom Managers & QuerySets?
- **Avoid duplicating filters** across views, serializers, and services (e.g., `.filter(is_deleted=False, status="published")`).
- **Keep business queries readable and chainable.**
- **Centralize domain-specific query logic** in one place instead of scattering raw `.filter()` calls everywhere.

### 2.2 Custom `QuerySet` (Recommended Pattern)
If you put custom methods on a `Manager` alone, you **cannot chain them** after `.filter()` or `.exclude()` because those return a standard `QuerySet`. Defining methods on a custom `QuerySet` and converting it with `.as_manager()` solves this.

```python
from django.db import models
from django.utils import timezone

class ArticleQuerySet(models.QuerySet):
    def published(self):
        return self.filter(status="published", published_at__lte=timezone.now())

    def by_author(self, author):
        return self.filter(author=author)

    def recent(self, days=7):
        cutoff = timezone.now() - timezone.timedelta(days=days)
        return self.filter(published_at__gte=cutoff)

class Article(models.Model):
    title = models.CharField(max_length=200)
    author = models.ForeignKey("auth.User", on_delete=models.CASCADE)
    status = models.CharField(max_length=20, default="draft")
    published_at = models.DateTimeField(null=True, blank=True)

    # Converts QuerySet methods into Manager methods AND preserves chaining
    objects = ArticleQuerySet.as_manager()
```

**Usage (fully chainable in any order):**
```python
# Works starting from the manager OR after any QuerySet method
Article.objects.published().by_author(user).recent(days=30)
Article.objects.filter(title__icontains="django").published()
```

### 2.3 Custom `Manager` (When You Need Default Filtering or Extra Creation Logic)
Override `Manager.get_queryset()` when a manager should **always** apply a base filter (e.g., soft-deletes or active-only records), or when you want table-level helper methods (like custom `create_*`).

```python
class ActiveManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_deleted=False)

class Order(models.Model):
    total = models.DecimalField(max_digits=10, decimal_places=2)
    is_deleted = models.BooleanField(default=False)

    objects = ActiveManager()      # Default manager: hides soft-deleted rows
    all_objects = models.Manager() # Escape hatch: includes soft-deleted rows
```

### 2.4 Combining Both (`Manager.from_queryset()`)
When you need **both** a customized `get_queryset()` (like soft-delete filtering) **and** chainable custom `QuerySet` methods:

```python
class OrderQuerySet(models.QuerySet):
    def paid(self):
        return self.filter(status="paid")

    def high_value(self, min_amount=100):
        return self.filter(total__gte=min_amount)

class ActiveOrderManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(is_deleted=False)

# Combines ActiveOrderManager with all methods from OrderQuerySet
CustomOrderManager = ActiveOrderManager.from_queryset(OrderQuerySet)

class Order(models.Model):
    status = models.CharField(max_length=20, default="pending")
    total = models.DecimalField(max_digits=10, decimal_places=2)
    is_deleted = models.BooleanField(default=False)

    objects = CustomOrderManager()
    all_objects = models.Manager()
```

```python
# Automatically excludes deleted orders, and chains cleanly:
Order.objects.paid().high_value(500)
```

### 2.5 Manager Gotchas in Interviews
1. **First manager defined becomes `_default_manager`:** Django uses `_default_manager` internally for `related_objects` (reverse ForeignKey lookups), `dumpdata`, and Admin unless `Meta.base_manager_name` is set. If your first manager filters out rows (like soft-deletes), reverse relations can silently miss records!
   ```python
   class Order(models.Model):
       ...
       all_objects = models.Manager()
       objects = ActiveManager()

       class Meta:
           base_manager_name = "all_objects"  # Used by Django internals & related lookups
   ```
2. **Custom `QuerySet` methods don't run on `bulk_update` / `update` unless chained before them:** e.g., `Order.objects.paid().update(...)` works seamlessly.
3. **`QuerySet` is lazy and cached:** Defining `qs = Article.objects.published()` hits the DB **0 times** until evaluated (iteration, `list()`, `len()`, indexing, `exists()`, `count()`).

> **Interview Takeaway:** Put chainable filter methods on a custom `QuerySet` and expose them via `.as_manager()` (or `Manager.from_queryset(...)` when overriding `get_queryset()`). Always keep an unfiltered `all_objects` manager if your default manager hides rows.

---

## 3. Django Signals (Best Practices & Anti-Patterns)

Signals (`post_save`, `pre_save`, `post_delete`, `m2m_changed`) allow decoupled receivers to react when an event occurs.

### 3.1 Why Overusing Signals Is Discouraged
1. **Hidden control flow:** Reading `order.save()` gives zero indication that emails, webhooks, or payments will fire. Violates *"explicit is better than implicit."*
2. **Harder debugging & testing:** Unit tests calling `Order.objects.create(...)` unintentionally trigger side effects, forcing you to mock or disconnect signals.
3. **Synchronous by default:** Signals run inside the request/transaction. If an external email/push API times out or fails, it blocks the request or rolls back the database save.
4. **The double-send bug:** Calling `order.save()` twice in one flow fires `post_save` twice, sending duplicate notifications unless you add fragile flags.
5. **Rollback leaks:** If a signal queues an async Celery task inside `transaction.atomic()`, the task may start before the DB commits (reading stale/missing data) or run even if the transaction later rolls back—unless wrapped in `transaction.on_commit(...)`.

### 3.2 Why Notifications Do NOT Belong in Signals
Notifications are **business-critical, context-dependent, and user-facing**. Signals lack context (*who triggered this and why?*), retry strategies, and clear error handling.

**Preferred alternative — Explicit Service Function + `transaction.on_commit`:**

```python
from django.db import transaction

def complete_order(order):
    with transaction.atomic():
        order.mark_as_paid()
        order.save(update_fields=["status", "paid_at"])
        # Schedule notification only after DB commit succeeds
        transaction.on_commit(lambda: notify_user.delay(order.id))
```

### 3.3 Good Use Cases for Signals
Use signals only for **optional, non-critical, infrastructure-level** side effects where removing the receiver wouldn't break core business logic:

```python
from django.core.cache import cache
from django.db.models.signals import post_save
from django.dispatch import receiver

# 1. Cache invalidation
@receiver(post_save, sender=Article)
def clear_article_cache(sender, instance, **kwargs):
    cache.delete(f"article:{instance.id}")

# 2. Search index sync (delegated to async worker)
@receiver(post_save, sender=Article)
def update_search_index(sender, instance, **kwargs):
    transaction.on_commit(lambda: reindex_article.delay(instance.id))

# 3. Passive audit logging / metrics
@receiver(post_save, sender=Order)
def log_order_change(sender, instance, **kwargs):
    AuditLog.objects.create(model="Order", object_id=instance.id)
```

| Use Signal? | Examples |
| :--- | :--- |
| **Yes (with care)** | Cache invalidation, search indexing, audit logging, metrics |
| **No (use explicit code)** | Emails, push notifications, payments, state transitions, permissions |

> **Interview Takeaway:** Signals hide control flow and run synchronously in the same transaction. Use explicit service functions for business actions (like notifications), and reserve signals for passive, non-critical infrastructure side effects.

---

## 4. Updating Fields (`save()`, `update_fields`, `QuerySet.update()`)

### 4.1 `instance.save()` — Standard Business Updates
Updates **all** columns on the row, runs Python `save()` overrides, updates `auto_now` fields, and fires `pre_save` / `post_save` signals.

```python
order = Order.objects.get(id=1)
order.status = "paid"
order.save()
```
Generated SQL updates every column:
```sql
UPDATE orders_order
SET customer_id = 5, total = 100.00, status = 'paid', updated_at = '2026-01-19 ...'
WHERE id = 1;
```

### 4.2 `instance.save(update_fields=[...])` — Targeted Column Update
Tells Django to include **only** the listed columns in the `SQL UPDATE`.

```python
order.status = "paid"
order.save(update_fields=["status"])
```
Generated SQL:
```sql
UPDATE orders_order SET status = 'paid' WHERE id = 1;
```

**Important behaviors:**
- **Does NOT skip the DB write** — the row is still updated, just fewer columns.
- **Does NOT skip signals** — `pre_save` and `post_save` still fire, and receive `update_fields=frozenset({"status"})`.
- **Does NOT update `auto_now` fields** unless you explicitly include them in `update_fields` (e.g., `update_fields=["status", "updated_at"]`).
- **Reduces lock/index contention** and avoids overwriting concurrent changes to unrelated columns.

### 4.3 `QuerySet.update()` — Bulk / Direct SQL Update
Executes a single SQL `UPDATE` directly in the database without loading objects into Python.

```python
Order.objects.filter(status="pending").update(status="expired")
```

- **Skips:** `Model.save()`, signals, `full_clean()`, and `auto_now`.
- **Best for:** Bulk data fixes, migrations, background cleanup jobs, and atomic updates using `F()` expressions.

### 4.4 `ModelForm.save()` — User Input
Calls `full_clean()` during `is_valid()`, validates fields, then calls `save()`.

```python
form = OrderForm(request.POST, instance=order)
if form.is_valid():
    form.save()
```

### Comparison Table

| Method | Calls `save()` | Fires Signals | Runs `full_clean()` | Updates `auto_now` | Bulk Rows |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `instance.save()` | Yes | Yes | No* | Yes | No |
| `save(update_fields=[...])` | Yes | Yes | No* | Only if listed | No |
| `QuerySet.update()` | No | No | No | No | Yes |
| `ModelForm.save()` | Yes | Yes | Yes | Yes | No |

*\*Validation runs only if you call `full_clean()` manually.*

> **Interview Takeaway:** Use `save(update_fields=[...])` when you want `save()`/signals and want to avoid clobbering unrelated columns; use `QuerySet.update()` for pure bulk SQL updates with no Python hooks.

---

## 5. Database Constraints vs. Model Validation

Database constraints (`Meta.constraints`) and model validation (`clean()`) solve different problems and should **complement**, not replace, each other.

```python
from django.core.exceptions import ValidationError
from django.db import models
from django.db.models import Q

class Employee(models.Model):
    email = models.EmailField()
    company = models.ForeignKey("Company", on_delete=models.CASCADE)
    age = models.IntegerField()

    def clean(self):
        # Application-level validation: friendly error messages & context-aware checks
        if self.age is not None and self.age < 18:
            raise ValidationError({"age": "Employee must be at least 18."})
        if self.company_id and self.company.is_blocked:
            raise ValidationError("Cannot add employees to a blocked company.")

    class Meta:
        constraints = [
            models.UniqueConstraint(
                fields=["email", "company"],
                name="unique_email_per_company",
            ),
            models.CheckConstraint(
                # Use `check=Q(age__gte=18)` on Django < 5.1
                condition=Q(age__gte=18),
                name="age_gte_18",
            ),
        ]
```

### Why Validation Alone Is Not Enough
1. **Race conditions:** Two concurrent requests checking `if Employee.objects.filter(...).exists()` can both pass validation and insert duplicate rows. Only a `UniqueConstraint` prevents duplicates under concurrency.
2. **Bypassable:** `bulk_create()`, `QuerySet.update(age=15)`, and raw SQL skip `clean()` and `full_clean()`, whereas DB constraints cannot be bypassed.

### When Validation Is Necessary
- Complex cross-model rules (e.g., `if self.company.is_blocked`) that cannot be expressed as a single-table SQL constraint.
- Cross-database integrity in Multi-DB setups (DB constraints only work within one database).
- Friendly, field-level UX messages in forms/APIs.

| Aspect | Application Validation (`clean()`) | Database Constraints (`Meta.constraints`) |
| :--- | :--- | :--- |
| **Enforced by** | Python / Django | Database engine |
| **Safe under concurrency** | No (race-condition prone) | Yes |
| **Bypassed by `update()` / `bulk_create()`** | Yes | No |
| **Can reference other tables/services** | Yes | Limited |

> **Interview Takeaway:** Validation detects bad data for better UX; database constraints guarantee data integrity even under race conditions and bulk writes.

---

## 6. Database Indexes (`Meta.indexes`)

Indexes create database lookup structures (typically B-trees) so queries jump straight to matching rows instead of performing a full table scan.

```python
from django.db import models
from django.db.models import Q
from django.db.models.functions import Lower

class UserAccount(models.Model):
    email = models.EmailField()
    status = models.CharField(max_length=20)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)

    class Meta:
        indexes = [
            models.Index(fields=["created_at"]),
            models.Index(fields=["email", "status"]),
            # Partial index (great when most rows are inactive)
            models.Index(
                fields=["email"],
                condition=Q(is_active=True),
                name="active_email_idx",
            ),
            # Expression index (for case-insensitive lookups)
            models.Index(Lower("email"), name="lower_email_idx"),
        ]
```

### 6.1 Composite Index Rule (Leftmost Prefix)
For `models.Index(fields=["email", "status"])`:
- `filter(email="a@x.com", status="active")` $\to$ **Uses index**
- `filter(email="a@x.com")` $\to$ **Uses index** (leftmost column matches)
- `filter(status="active")` $\to$ **Cannot efficiently use this index** (skips `email`)

### 6.2 When to Add vs. Avoid Indexes
- **Add indexes on:** Frequently filtered columns (`WHERE`), `ORDER BY` columns (`Meta.ordering`), foreign keys / join columns, and pagination keys.
- **Avoid indexes on:** Low-cardinality standalone columns (e.g., a boolean `is_active` alone), rarely queried fields, tiny tables, or write-heavy tables where index maintenance slows down `INSERT`/`UPDATE`/`DELETE`.

### 6.3 Inspecting Query Plans
Verify whether the database actually uses your index:
```python
print(UserAccount.objects.filter(email="a@x.com").explain())
```

> **Interview Takeaway:** `unique=True` creates both a constraint and an index; `Meta.indexes` only speeds up reads (at the cost of slightly slower writes). Always match composite index column order to your query's leftmost filter predicates.

---

## 7. Model Inheritance (Abstract, Proxy, Multi-Table)

Django offers three inheritance patterns using Python class syntax, each with very different database behavior.

### 7.1 Abstract Base Models (`abstract = True`)
Shares common fields and methods across models **without creating a parent table**. Fields are copied into each child model's table.

```python
class TimeStampedModel(models.Model):
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    class Meta:
        abstract = True

class Order(TimeStampedModel):
    total = models.DecimalField(max_digits=10, decimal_places=2)
```
- **Use 90% of the time** to eliminate duplicate fields (`created_at`, `updated_at`, UUIDs, soft-delete flags).

### 7.2 Proxy Models (`proxy = True`)
Wraps an **existing table** with different Python behavior (custom methods, default ordering, or a different default manager) without adding fields or tables.

```python
class PaidOrderManager(models.Manager):
    def get_queryset(self):
        return super().get_queryset().filter(status="paid")

class PaidOrder(Order):
    objects = PaidOrderManager()

    class Meta:
        proxy = True
        ordering = ["-created_at"]

    def receipt_label(self):
        return f"Receipt #{self.id}"
```
- **Use when:** You want a specialized view/manager/Admin entry for the same underlying database table.

### 7.3 Multi-Table Inheritance (Concrete Parent)
Each model gets its **own table**, automatically linked via an implicit `OneToOneField` (`product_ptr_id`).

```python
class Product(models.Model):
    name = models.CharField(max_length=100)

class Book(Product):
    author = models.CharField(max_length=100)
```
- **Cost:** Every query on `Book` performs an automatic SQL `JOIN` with `Product`. Use sparingly—composition (`OneToOneField` explicitly) or `abstract = True` is usually cleaner.

### Comparison Table

| Feature | Abstract | Proxy | Multi-Table |
| :--- | :---: | :---: | :---: |
| Creates new DB table | No | No | Yes |
| Can add new fields | Yes | No | Yes |
| Changes Python behavior / managers | Yes | Yes | Yes |
| Requires SQL `JOIN` | No | No | Yes |
| Primary use case | Shared fields/logic | Alternate view of same data | Polymorphic "is-a" subtypes |

---

## 8. Multi-Database (`Multi-DB`) Routing

Multi-DB lets one Django project talk to multiple database connections (e.g., primary/replica read-write splitting, app isolation, or legacy DBs).

### 8.1 Configuration & Explicit Selection
```python
# settings.py
DATABASES = {
    "default": {"ENGINE": "django.db.backends.postgresql", "NAME": "main_db"},
    "replica": {"ENGINE": "django.db.backends.postgresql", "NAME": "main_db_replica"},
    "analytics": {"ENGINE": "django.db.backends.postgresql", "NAME": "analytics_db"},
}

DATABASE_ROUTERS = ["myapp.routers.PrimaryReplicaRouter"]
```

Manual override at query/save time:
```python
User.objects.using("replica").get(id=1)
event.save(using="analytics")
```

### 8.2 Database Router
```python
class PrimaryReplicaRouter:
    def db_for_read(self, model, **hints):
        if model._meta.app_label == "analytics":
            return "analytics"
        return "replica"

    def db_for_write(self, model, **hints):
        if model._meta.app_label == "analytics":
            return "analytics"
        return "default"

    def allow_relation(self, obj1, obj2, **hints):
        return obj1._state.db == obj2._state.db

    def allow_migrate(self, db, app_label, model_name=None, **hints):
        if app_label == "analytics":
            return db == "analytics"
        return db == "default"
```

### 8.3 Key Limitations
- **No cross-database `ForeignKey` / `JOIN`s:** Django cannot enforce foreign key constraints or run `select_related()` across separate databases. Store raw IDs instead.
- **Per-database transactions:** `transaction.atomic(using="default")` only covers one connection; there are no built-in distributed two-phase commits.
- **Replica lag:** Writing to `default` and immediately reading from `replica` in the same request may return stale data.

---

## 9. Transactions & `transaction.atomic()`

By default, Django runs in **autocommit mode** (each query is immediately committed). `transaction.atomic()` groups multiple queries into a single all-or-nothing unit of work.

### 9.1 Basic Usage (Context Manager & Decorator)
```python
from django.db import transaction

def transfer_funds(from_id, to_id, amount):
    with transaction.atomic():
        sender = Account.objects.select_for_update().get(id=from_id)
        receiver = Account.objects.select_for_update().get(id=to_id)

        if sender.balance < amount:
            raise ValueError("Insufficient funds")

        sender.balance -= amount
        receiver.balance += amount
        sender.save(update_fields=["balance"])
        receiver.save(update_fields=["balance"])
```
- Can also be used as `@transaction.atomic` on a function.
- **Crucial detail:** `transaction.atomic()` guarantees atomicity (all-or-nothing), **not** concurrency safety on its own. Combine it with `select_for_update()` (row-level DB lock) or `F()` expressions to prevent race conditions.

### 9.2 Nested `atomic()` Blocks (Savepoints)
Inner `atomic()` blocks create SQL savepoints so a partial failure can roll back without aborting the outer transaction:

```python
with transaction.atomic():  # Outer transaction
    order = Order.objects.create(total=100)
    try:
        with transaction.atomic():  # Inner savepoint
            Payment.objects.create(order=order, amount=100)
    except PaymentGatewayError:
        # Inner block rolled back, but `order` is still preserved in outer block
        order.status = "payment_failed"
        order.save(update_fields=["status"])
```

### 9.3 Common Pitfalls
- **Catching exceptions inside `atomic()`:** If a `DatabaseError` / `IntegrityError` occurs inside `atomic()`, PostgreSQL marks the transaction as broken. You must catch exceptions **outside** the `atomic()` block (or wrap the failing query in an inner `atomic()` savepoint).
- **External API calls inside `atomic()`:** Never make slow HTTP calls inside a transaction—it holds DB locks open. Defer side effects with `transaction.on_commit(...)`.

> **Interview Takeaway:** Keep `atomic()` blocks short, pair with `select_for_update()` when reading-then-writing shared rows, catch DB exceptions outside the block, and use `transaction.on_commit()` for emails/Celery tasks.

---

## 10. Context Managers in Python & Django

A **context manager** controls setup and teardown around a `with` block via `__enter__()` and `__exit__()`. Django uses them heavily (`transaction.atomic()`, `override_settings()`, `CaptureQueriesContext`, file handling).

### 10.1 How `with transaction.atomic():` Works Under the Hood
1. `__enter__()` starts the transaction (or creates a savepoint if nested).
2. Your code inside the `with` block runs.
3. `__exit__(exc_type, exc_val, exc_tb)` commits if no exception occurred (`exc_type is None`), or rolls back automatically if an exception was raised.

### 10.2 Writing a Custom Context Manager
**Option A: Using `@contextmanager` (simplest)**
```python
from contextlib import contextmanager
from django.db import connection
import time

@contextmanager
def track_query_performance(label):
    start_queries = len(connection.queries)
    start_time = time.perf_counter()
    try:
        yield  # Code inside the `with` block executes here
    finally:
        elapsed = time.perf_counter() - start_time
        query_count = len(connection.queries) - start_queries
        print(f"[{label}] {query_count} queries in {elapsed:.3f}s")

# Usage
with track_query_performance("fetch_orders"):
    list(Order.objects.select_related("customer").all()[:50])
```

**Option B: Class-based (`__enter__` / `__exit__`)**
```python
class SuppressAndLog:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type is not None:
            print(f"Handled error: {exc_val}")
            return True  # Returning True suppresses the exception; False/None re-raises it
```

---

## 11. Bulk Operations & ORM Expressions (`F`, `Q`)

### 11.1 `bulk_create()` and `bulk_update()`
Execute batch SQL statements in one (or batched) queries instead of calling `.save()` inside a loop.

```python
# Bulk insert
products = [Product(name="A", price=10), Product(name="B", price=20)]
Product.objects.bulk_create(products, batch_size=500)

# Bulk update
discounted = list(Product.objects.filter(price__gt=15))
for p in discounted:
    p.price -= 5
Product.objects.bulk_update(discounted, ["price"], batch_size=500)
```

- **Pros:** Massive speedup (avoids $N$ round-trips to the DB).
- **Tradeoffs:** Skips `save()`, signals (`pre_save`/`post_save`), `full_clean()`, and `auto_now` fields. `bulk_create` also does not save many-to-many relations.

### 11.2 `F()` Expressions — Database-Side Field Operations
`F()` references column values directly in SQL so arithmetic and comparisons happen in the database without loading data into Python.

```python
from django.db.models import F

# Atomic increment/decrement (eliminates read-modify-write race conditions)
User.objects.filter(id=1).update(points=F("points") - 100)

# Compare two columns on the same row
users = User.objects.filter(points__gt=F("bonus_points"))
```

> **Note:** After calling `obj.points = F("points") + 10; obj.save()`, `obj.points` holds the `F()` expression object in Python until you call `obj.refresh_from_db()`.

### 11.3 `Q()` Objects — Complex Filter Logic (`OR`, `NOT`, Dynamic Filters)
Standard `.filter(a=1, b=2)` always `AND`s conditions. Use `Q()` for `OR` (`|`), `NOT` (`~`), `AND` (`&`), and dynamically built queries.

```python
from django.db.models import F, Q

# OR + NOT
users = User.objects.filter(
    (Q(name__startswith="A") | Q(points__gt=100)) & ~Q(is_banned=True)
)

# Combining F() and Q()
eligible = User.objects.filter(
    Q(points__gt=F("bonus_points")) | Q(is_vip=True)
)
```

### Quick Summary

| Feature | Purpose | Key Gotcha |
| :--- | :--- | :--- |
| `bulk_create()` / `bulk_update()` | Fast batch inserts/updates | Skips `save()`, signals, validation, `auto_now` |
| `F()` | SQL-level column math & comparisons | Call `refresh_from_db()` if using instance afterward |
| `Q()` | `OR` / `NOT` / dynamic query building | Keyword args must follow positional `Q()` args in `.filter()` |
