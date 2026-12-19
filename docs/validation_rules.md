# Validation Rules

| ID | Rule | Description | Status |
|----|------|-------------|--------|
| VAL-001 | trade_intent.quantity_positive | TradeIntent.quantity must be > 0 | Accepted |
| VAL-002 | trade_intent.entry_valid_until_future | TradeIntent.entry_valid_until must be > created_at | Accepted |
| VAL-003 | trade_intent.entry_limit_price_required | TradeIntent.entry_limit_price is mandatory (not null) | Accepted |
| VAL-004 | trade_intent.trigger_price_requires_condition | If entry_trigger_price is set, entry_trigger_condition must be set (and vice versa) | Accepted |
| VAL-005 | trade_intent.tp_sl_within_bounds | If take_profit_price and stop_loss_price both set: for BUY, take_profit > entry_limit_price > stop_loss; for SELL, take_profit < entry_limit_price < stop_loss | Accepted |
| VAL-006 | trade_intent.exit_at_after_valid_until | If exit_at is set, it must be >= entry_valid_until | Accepted |
| VAL-007 | trade_intent.instrument_exists | TradeIntent.instrument_id must reference a valid instruments.id | Accepted |
| VAL-008 | trade_group.max_unhedged_positive | TradeGroup.max_unhedged_time > 0 and max_unhedged_quantity > 0 | Accepted |
| VAL-009 | trade_group_intent_unique_intent | TradeGroupIntent.trade_intent_id is unique (enforced by PK) | Accepted |
| VAL-010 | trade_group_intent_fk_valid | TradeGroupIntent.trade_group_id and trade_intent_id must reference valid rows | Accepted |
| VAL-011 | order.trade_intent_required | Order.trade_intent_id must reference a valid trade_intents.id (no standalone orders) | Accepted |
| VAL-012 | order.client_order_id_unique | Order.client_order_id must be unique (idempotency key) | Accepted |
| VAL-013 | order.quantity_positive | Order.quantity must be > 0 | Accepted |
| VAL-014 | order.filled_le_quantity | Order.filled_quantity must be <= Order.quantity | Accepted |
| VAL-015 | order.limit_price_for_limit_type | If order_type = LIMIT, limit_price must be set | Accepted |
| VAL-016 | order.stop_price_for_stop_limit | If order_type = STOP_LIMIT, stop_price must be set | Accepted |
| VAL-017 | order.gtd_requires_expire_at | If time_in_force = GTD, expire_at must be set and > submitted_at | Accepted |
| VAL-018 | order.role_consistent_with_side | For ENTRY orders: side matches TradeIntent.side. For TP/SL/TIME_EXIT orders: side is opposite of TradeIntent.side | Accepted |
| VAL-019 | order_event.order_exists | OrderEvent.order_id must reference a valid orders.id | Accepted |
| VAL-020 | order_event.fill_requires_qty_price | If event_type in (PARTIAL_FILL, FILLED), quantity and price must be set | Accepted |
| VAL-021 | order_event.status_transition_valid | (previous_status, new_status) must be a valid transition: PENDING_SUBMISSION→PENDING_ACKNOWLEDGEMENT; PENDING_ACKNOWLEDGEMENT→SUBMITTED_ACTIVE|REJECTED|FAILED; SUBMITTED_ACTIVE→PARTIALLY_FILLED|FILLED|CANCELLED|EXPIRED|REJECTED|FAILED; PARTIALLY_FILLED→FILLED|CANCELLED|EXPIRED|FAILED; Terminal: FILLED,CANCELLED,EXPIRED,REJECTED,FAILED (no outgoing) | Accepted |
| VAL-022 | order_event.dedup_broker_account | Deduplication key: (broker_id, broker_account_id, broker_event_id) when broker_event_id present; (broker_id, broker_account_id, broker_execution_id) when broker_execution_id present | Accepted |
| VAL-023 | market.broker_code_unique | Market.(broker_id, code) must be unique | Accepted |
| VAL-024 | market.external_market_id_optional | Market.external_market_id is optional but if set, should be a known exchange identifier | Draft |
| VAL-025 | instrument.market_exists | Instrument.market_id must reference a valid markets.id | Accepted |
| VAL-026 | instrument.symbol_unique_per_market | Instrument.(market_id, symbol) must be unique | Accepted |
| VAL-027 | instrument.tick_lot_positive | Instrument.tick_size > 0, lot_size > 0, min_order_size > 0 | Accepted |
| VAL-028 | instrument.min_le_max | If max_order_size set, min_order_size <= max_order_size | Accepted |
| VAL-029 | trading_schedule.unique_session_day | TradingSchedule.(market_id, session_name, day_of_week) must be unique | Accepted |
| VAL-030 | trading_schedule.open_before_close | TradingSchedule.open_time < close_time | Accepted |
| VAL-031 | market_status.valid_transition | MarketStatus transitions should follow logical sequence (e.g., OPEN → HALTED → OPEN, not OPEN → CLOSED → OPEN without HALTED) | Draft |
| VAL-032 | market_status.source_known | MarketStatus.source must be a known provider (e.g., 'alpaca_clock', 'kraken_system_status') | Accepted |
| VAL-033 | trade_intent_tp_sl_not_carried_over | Take-profit and stop-loss parameters belong to their respective TradeIntent; they must not automatically carry over to subsequent TradeIntents (enforced by application logic) | Accepted |
| VAL-034 | order_no_market_type | order_type = MARKET is prohibited (currently disfavored) | Accepted |
| VAL-035 | order_oco_via_separate_orders | OCO functionality must be implemented via two separate Orders with roles TAKE_PROFIT and STOP_LOSS, not a single Order | Accepted |