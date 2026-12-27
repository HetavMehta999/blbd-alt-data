# US school bus alternative data

Bids, orders, backlog, fleet and funding records for the US school bus market, collected from public sources.

| File | Rows | Contents |
|---|---|---|
| [`Bids/state_bid_prices.csv`](Bids/state_bid_prices.csv) | 563 | School bus prices by maker, size and fuel from state contracts and district bids (WA, FL, KY, AR, IA, ME, OH) |
| [`Bids/kentucky_2026_vs_2027.csv`](Bids/kentucky_2026_vs_2027.csv) | 23 | Same-spec Kentucky prices, 2026 against 2027 |
| [`Bids/matched_prices_over_time.csv`](Bids/matched_prices_over_time.csv) | 598 | Same-spec price changes between contract periods, calculated from the state bid prices |
| [`Orders/district_orders.csv`](Orders/district_orders.csv) | 26 | District purchases, approvals and deferrals |
| [`Orders/award_events.csv`](Orders/award_events.csv) | 9 | Bid outcomes with the price gap to rivals |
| [`Orders/lead_times.csv`](Orders/lead_times.csv) | 21 | Quoted and experienced delivery times |
| [`Orders/backlog.csv`](Orders/backlog.csv) | 20 | Blue Bird quarter-end backlog, as stated by the company |
| [`Fleet/registrations_and_sales.csv`](Fleet/registrations_and_sales.csv) | 11 | Type C and D registrations cited in 10-Ks, and School Bus Fleet sales counts |
| [`Fleet/fleet_stats.csv`](Fleet/fleet_stats.csv) | 16 | Fleet size and age |
| [`Fleet/florida_fleet.csv`](Fleet/florida_fleet.csv) | 9 | Florida buses, riders, drivers and spending by school year |
| [`Fleet/florida_contract_prices.csv`](Fleet/florida_contract_prices.csv) | 10 | Florida contract base prices by maker |
| [`Policy/epa_clean_school_bus_rounds.csv`](Policy/epa_clean_school_bus_rounds.csv) | 5 | EPA Clean School Bus funding rounds |
| [`Policy/state_replacement_rules.csv`](Policy/state_replacement_rules.csv) | 23 | State bus age and replacement rules |
| [`sources.csv`](sources.csv) | 81 | Source IDs with public URLs, dates and how each was read |

## Reading the data

- `source_id` values starting with `T2-` map to a URL in `sources.csv`. Rows in `state_bid_prices.csv` carry their own `source_url`.
- Blank means not found or not stated. It does not mean zero.
- The records are a sample, not a full count of US bids or orders.
- Some sources were read only as search extracts or machine summaries. The `access`, `extraction_method` and `confidence` columns say which, so check the original before relying on a row.
- Bid prices are what dealers quoted to districts, not Blue Bird's own revenue per bus.

The underlying documents belong to their publishers. This is not investment advice.
