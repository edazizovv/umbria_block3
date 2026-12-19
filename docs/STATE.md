# Project State

## Current Focus
Order status vocabulary updated to preferred naming (PENDING_SUBMISSION, PENDING_ACKNOWLEDGEMENT, SUBMITTED_ACTIVE, ...). Supporting entity documentation (Market, Instrument, TradingSchedule, MarketStatus) is the current priority per suggested continuation point.

## Open Questions
1. **Market entity scope**: Does `Market` represent a broker-specific trading environment or an exchange independently of the broker? (See `markets` table notes)
2. **entry_limit_price vs min_price/max_price**: The design discussion established mandatory min_price and max_price semantics, but the later field proposal used `entry_limit_price`. This naming/representation needs reconciliation.
3. **OrderEvent mapping**: Alpaca/Kraken event mapping to generic `order_event_type` enum is unfinished — need to confirm coverage and add any missing event types.
4. **Market status vs order lifecycle**: Confirmed `DONE_FOR_DAY` is an Order lifecycle concept, not a MarketStatus. Ensure no confusion in implementation.
5. **Kraken position closing**: How to represent closing positions on Kraken (which uses opposite-side orders) vs Alpaca (which has explicit close endpoints) — needs broker adapter design.
6. **Order status transitions**: Consolidate final status vocabulary against event taxonomy; define valid transitions (e.g., PENDING_SUBMISSION → PENDING_ACKNOWLEDGEMENT → SUBMITTED_ACTIVE → PARTIALLY_FILLED/FILLED/CANCELLED/EXPIRED/REJECTED/FAILED).

## Next Step (per suggested continuation point)
1. **Complete supporting entity documentation**
   - Finish Market (resolve conceptual scope), then Instrument, TradingSchedule, MarketStatus.
2. **Return to OrderEvent**
   - Finalize event taxonomy and Alpaca/Kraken mappings.
3. **Consolidate core entity specifications**
   - Ensure TradeIntent, TradeGroup, Order, OrderEvent form a consistent model with finalized status vocabulary.
4. **Continue execution mechanics**
   - Address: partial fill handling, order replacement/cancellation chains, active order identification, position monitoring/exit execution, failure/uncertain broker responses, reconciliation, TradeGroup bounded-exposure mechanics.