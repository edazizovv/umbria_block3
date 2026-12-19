# Architecture Decision Records

## DEC-001: Broker Abstraction & Engine-Managed Position Logic
**Date:** 2025-12-19
**Status:** Accepted

### Context
The execution module must support multiple brokers (initially Alpaca and Kraken) without coupling internal models to broker-specific APIs. Brokers have different order models, position management, and event streams.

### Decision
- Internal domain model (TradeIntent, Order, OrderEvent) is broker-agnostic.
- Broker adapters translate between internal model and broker APIs.
- Position logic (take-profit, stop-loss, time-exit) is managed by the execution engine using simple broker orders, not broker-specific advanced order types (OCO, bracket orders).
- Each Order has exactly one `order_role` (ENTRY, TAKE_PROFIT, STOP_LOSS, TIME_EXIT).
- OCO functionality represented by two separate Orders.

### Consequences
+ Portable across brokers; new brokers only need adapter implementation.
+ Engine controls position logic centrally; consistent behavior across brokers.
- More orders submitted to brokers (e.g., separate TP/SL orders vs single bracket).
- Engine must handle race conditions between TP/SL orders.

---

## DEC-002: TradeIntent Quantity = Absolute Trade Quantity
**Date:** 2025-12-19
**Status:** Accepted

### Context
TradeIntent represents an instruction from the decision system. The quantity field semantics were debated: absolute trade quantity vs target position vs position delta.

### Decision
`TradeIntent.quantity` is an **absolute trade quantity** (not a target position or position delta). The decision system computes the exact quantity to trade.

### Consequences
+ Simpler execution logic; no position reconciliation needed at intent level.
+ Clear ownership: decision system owns sizing; execution owns filling.
- Decision system must track current position to compute deltas.

---

## DEC-003: Order Roles (ENTRY, TAKE_PROFIT, STOP_LOSS, TIME_EXIT)
**Date:** 2025-12-19
**Status:** Accepted

### Context
Orders serve different purposes in the execution lifecycle. Need explicit role classification.

### Decision
Four `order_role` values:
- `ENTRY`: Opens/increases exposure per TradeIntent.
- `TAKE_PROFIT`: Closes exposure when take-profit condition met.
- `STOP_LOSS`: Closes exposure when stop-loss condition met.
- `TIME_EXIT`: Closes exposure when TradeIntent's `exit_at` timestamp reached.

Each Order has exactly one role. No multipurpose orders.

### Consequences
+ Clear audit trail; each order's purpose is explicit.
+ Engine can apply role-specific logic (e.g., cancel SL when TP fills).
- Must manage multiple orders per TradeIntent.

---

## DEC-004: TradeGroup Bounded-Exposure Approach
**Date:** 2025-12-19
**Status:** Accepted

### Context
Strategies like pairs trading require coordinated execution of multiple legs. Exact simultaneity across brokers is impossible.

### Decision
`TradeGroup` defines bounds on unhedged exposure:
- `max_unhedged_time`: Maximum time group may remain partially executed.
- `max_unhedged_quantity`: Maximum unhedged quantity permitted.
Engine enforces these bounds; permits imperfect simultaneity within limits.

### Consequences
+ Practical for multi-broker execution.
+ Quantifies risk of partial execution.
- Requires engine to monitor and enforce bounds in real-time.

---

## DEC-005: TradeGroupIntent Exclusive Membership
**Date:** 2025-12-19
**Status:** Accepted

### Context
Relationship between TradeIntents and TradeGroups.

### Decision
- `TradeGroupIntent` is a many-to-one link: composite PK `(trade_group_id, trade_intent_id)`.
- `trade_intent_id` is unique → a TradeIntent belongs to **at most one** TradeGroup.
- TradeIntents may remain ungrouped.

### Consequences
+ Simple, unambiguous grouping.
+ Prevents conflicting group constraints on same intent.
- Cannot model overlapping group memberships (e.g., intent in both a sector hedge group and a pairs group).

---

## DEC-006: OrderEvent Dual Identifier (broker_event_id, broker_execution_id)
**Date:** 2025-12-19
**Status:** Accepted

### Context
Brokers emit events with different identifier semantics. Need to preserve both for traceability and deduplication.

### Decision
`OrderEvent` has two nullable broker identifier fields:
- `broker_event_id`: Broker's event stream identifier (e.g., Alpaca `event_id` — lexically sortable, monotonically increasing).
- `broker_execution_id`: Broker's execution/fill identifier (e.g., Alpaca `execution_id`).
Deduplication accounts for broker + account scope.

### Consequences
+ Supports both event-stream processing and fill-level reconciliation.
+ Preserves broker-native identifiers for debugging.
- Requires broker-specific mapping logic in adapters.

---

## DEC-007: Market vs Instrument Conceptual Separation
**Date:** 2025-12-19
**Status:** Accepted

### Context
Supporting entities needed for execution engine to know market hours, instrument specs, and operational status.

### Decision
Four distinct entities:
- `Instrument`: What is traded (symbol, tick size, lot size, base/quote assets).
- `Market`: Where/how it's traded (broker-specific environment, calendar, status source).
- `TradingSchedule`: When market is scheduled to trade (sessions, days, times, timezone).
- `MarketStatus`: Observed operational status (OPEN, CLOSED, HALTED, etc.) from broker APIs.

`DONE_FOR_DAY` is an Order lifecycle concept, not a MarketStatus.

### Consequences
+ Clean separation of concerns.
+ Engine can query schedule/status without broker coupling.
- Market scope (broker-specific vs exchange-independent) still open (see STATE.md).

---

## DEC-008: Rejected / Superseded Approaches
**Date:** 2025-12-19
**Status:** Accepted

### Context
Several design alternatives were explicitly considered and rejected during the architecture discussions. Recording these prevents re-litigation.

### Decision
The following approaches were rejected:

1. **Desired-position TradeIntent** — Rejected in favor of absolute trade quantity (DEC-002). TradeIntent does not express a target position or position delta.

2. **Multipurpose OCO Order** — Rejected in favor of two separate Orders with distinct roles (DEC-003). No single Order combines TAKE_PROFIT and STOP_LOSS.

3. **Orders without TradeIntent** — Rejected. Every Order must reference a TradeIntent, including manual/emergency orders (which must be created via TradeIntent).

4. **Assuming simultaneous multi-broker execution** — Rejected in favor of bounded-exposure approach (DEC-004). Exact simultaneity is not guaranteed; exposure is limited by time and quantity bounds.

5. **Combining broker event and execution IDs** — Rejected (DEC-006). `broker_event_id` (event stream ID) and `broker_execution_id` (fill ID) are separate fields with different semantics.

### Consequences
+ Clear design boundaries; no ambiguity about excluded approaches.
+ Future proposals can reference these rejections explicitly.

---

## DEC-009: Order Status Vocabulary
**Date:** 2025-12-19
**Status:** Accepted

### Context
Order status names should reflect factual, broker-observable states. The following naming preferences emerged from discussion:
- PENDING_SUBMISSION: Engine prepared the Order but has not yet submitted it.
- PENDING_ACKNOWLEDGEMENT: Order submitted; broker acknowledgement not yet received.
- SUBMITTED_ACTIVE: Broker acknowledged; Order is active on the broker.

### Decision
`order_status` enum uses the following values (in lifecycle order):
1. `PENDING_SUBMISSION` — Initial state; order created locally, not sent to broker.
2. `PENDING_ACKNOWLEDGEMENT` — Submitted to broker; awaiting acknowledgement.
3. `SUBMITTED_ACTIVE` — Broker acknowledged; order is live.
4. `PARTIALLY_FILLED` — At least one fill received, not fully filled.
5. `FILLED` — Fully filled.
6. `CANCELLED` — Cancelled (by engine or broker).
7. `EXPIRED` — Expired per time_in_force / expire_at.
8. `REJECTED` — Rejected by broker.
9. `FAILED` — Terminal error state (network, broker error, etc.).

Valid transitions:
- PENDING_SUBMISSION → PENDING_ACKNOWLEDGEMENT (on submit)
- PENDING_ACKNOWLEDGEMENT → SUBMITTED_ACTIVE (on ack) | → REJECTED (on reject) | → FAILED (on error)
- SUBMITTED_ACTIVE → PARTIALLY_FILLED (on partial fill) | → FILLED (on full fill) | → CANCELLED (on cancel) | → EXPIRED (on expiry) | → REJECTED (late reject) | → FAILED
- PARTIALLY_FILLED → FILLED | → CANCELLED | → EXPIRED | → FAILED
- Terminal states: FILLED, CANCELLED, EXPIRED, REJECTED, FAILED (no outgoing transitions)

### Consequences
+ Status names are verb-phrase past participles (except PENDING_*), matching broker-observable facts.
+ Clear submission/acknowledgement/active phases.
+ OrderEvent.previous_status / new_status can enforce this transition matrix (see VAL-021).
- Requires engine to emit events at each transition; no implicit states.