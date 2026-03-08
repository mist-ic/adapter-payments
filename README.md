# Adapter Payments - PaymentGateway Adapters

## Implemented

Refactored OrderService to use the **Adapter pattern** - two adapters wrap mismatched SDK clients behind a uniform `PaymentGateway` interface.

- `FastPayAdapter` wraps `FastPayClient`, maps `charge()` to `payNow()`
- `SafeCashAdapter` wraps `SafeCashClient`, maps `charge()` to `createPayment().confirm()`
- `App` registers adapters in a `Map<String, PaymentGateway>` and injects into `OrderService`
- `OrderService` calls only `PaymentGateway.charge()` - no provider-specific code
- Adding a new payment provider requires only a new adapter + one map entry

---

## Original Assignment

Adapter - Payments (Refactoring)

### Narrative
`OrderService` directly depends on two mismatched SDKs (`FastPayClient`, `SafeCashClient`), uses a string `provider` switch, and duplicates glue logic.

### Tasks
- Introduce an **Adapter** so `OrderService` depends only on a `PaymentGateway` interface
- Create `FastPayAdapter` and `SafeCashAdapter` mapping to their respective SDKs
- A simple map-based registry in `App` to select the gateway
- Refactor `OrderService` to accept a `PaymentGateway` and remove provider branching

### Acceptance Criteria
- `OrderService` calls **only** `PaymentGateway`
- Adding a new provider requires no change to `OrderService`
- Running `App` prints transaction IDs for both providers

### Build & Run
```
cd adapter-payments/src
javac com/example/payments/*.java
java com.example.payments.App
```
