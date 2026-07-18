# Gotchas: hotel price monitoring (johnvc/google-hotels-search-scraper)

Cost guardrails, error recovery, and monitoring-specific quirks. The agent reads this on demand when building inputs, scheduling polls, or when a run fails.

## Cost guardrails

Pricing model: pay per event. At the time of writing: about $0.02 per page of hotel search results processed, plus a $0.02 one-time setup fee per run, $0.00001 per dataset result (one result per page in search mode), and $0.00005 per GB Actor start. Prices can differ by usage tier; confirm the live price on the Store card or with `apify actors info "johnvc/google-hotels-search-scraper" --json --user-agent apify-awesome-skills/apify-hotel-price-monitoring 2>/dev/null` (look at `pricingInfo`).

Estimate per poll and per month: each poll costs roughly the setup fee plus `max_pages` times the per-page price.

- One-page poll: about $0.04.
- Daily one-page monitor: about $1.20 a month.
- Three markets, daily, one page each: about $3.60 a month.
- Hourly one-page monitor: about $29 a month; reserve for short event windows.

Suggested confirmation thresholds:

- Monthly estimate over $5: warn the user.
- Monthly estimate over $20: get explicit confirmation before scheduling.
- Always present cost as "around $X", not a guarantee.

`max_pages` bounds every poll. Never schedule `max_pages: 0` (fetch all pages): a broad city query can report thousands of results, and a monitor multiplies that cost by every poll.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty `properties` array | Stay dates slipped into the past, or `check_out_date` not after `check_in_date` | Recompute rolling dates before each poll; validate the date pair. |
| Rates not comparable between polls | `currency`, party size, or dates changed | Pin `currency` and all party fields in the stored monitor input; diff only identical inputs. |
| Tracked property missing from a snapshot | Listing fell off the fetched pages | Raise `max_pages` by one, or run a direct query on the hotel name; absence is not proof it is sold out. |
| Validation error on children | `children` above 0 without `children_ages` | Pass `children_ages` as a comma-separated string. |
| No results with class filter on rentals | `hotel_class` combined with `vacation_rentals: true` | The schema marks them incompatible; drop one. |

## Monitoring-specific notes

- One dataset item per results page. Flatten `properties` into rows keyed on `property_token` before storing a snapshot.
- Diff on the numeric fields: `rate_per_night.extracted_lowest` and `total_rate.extracted_lowest`. The display strings ("$171") are for humans.
- `property_token` is the stable identity across polls; hotel names can be restyled.
- Keep `search_timestamp` (top level on each page object) as the snapshot time.
- Store `search_metadata.pagination_limit_reached` with each snapshot; when true, your competitor set may extend past the fetched pages.
- Field coverage varies by listing: in a 20-property test page, `deal` appeared on 6 and the per-vendor `prices` array on 2. Alerts should key on `rate_per_night`, which was present on all 20.
- For rolling-window monitors ("always 30 nights out"), recompute `check_in_date` and `check_out_date` at poll time; the Actor does not accept relative dates.
- Sponsored `ads` can duplicate organic properties at different displayed prices; diff organic `properties` only.
