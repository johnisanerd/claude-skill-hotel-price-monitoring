# claude-skill-hotel-price-monitoring

A [Claude and agent skill](https://agentskills.io/specification) that runs hotel price monitoring on Google Hotels, powered by the [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Poll the same destination and stay dates on a schedule and snapshot every listed property's nightly and total rates as numeric values. Diff snapshots keyed on the stable property token to alert on rate drops, watch competitor hotel rates, or chart how prices move as the stay date approaches.

## Install

```bash
npx skills add johnisanerd/claude-skill-hotel-price-monitoring
```

The skill lives in the `apify-hotel-price-monitoring/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Hotels Search Scraper](https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-scrape-hotel-prices](https://github.com/johnisanerd/claude-skill-scrape-hotel-prices)
