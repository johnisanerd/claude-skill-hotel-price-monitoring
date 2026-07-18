# Actor index: hotel price monitoring

The primary Actor for this skill, plus the travel-data Actors worth chaining when a monitor needs more than hotel rates. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Hotels | Poll a destination and stay dates for current rates, then diff snapshots | `johnvc/google-hotels-search-scraper` | community | Pay per page (about 20 properties per page) plus a per-run setup fee. Search mode needs `q` plus `check_in_date`; keep `currency`, party, and dates constant across polls. Diff on `property_token` and `rate_per_night.extracted_lowest`. One page object per dataset item. |

## Chain with other travel-data Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Monitor airfare for the same trip window | `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search` | Pair rate alerts with flight price checks for total trip cost. |
| Pick which markets to monitor | `johnvc/google-travel-explore-api` | Destination discovery before committing a monitor to a market. |
| Context around a monitored property | `johnvc/google-local-api` | Nearby restaurants and attractions for market reports. |

## How to extend

1. Search candidates: `apify actors search "hotel prices" --json --limit 20 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/google-hotels-search-scraper" --input --json 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
