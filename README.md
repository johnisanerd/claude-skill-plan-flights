# claude-skill-plan-flights

A [Claude and agent skill](https://agentskills.io/specification) that plans flights for a trip: it prices one-way, round-trip, or multi-city routes, ranks options by price and convenience, reads Google Flights price insights to say whether a fare is a good deal, and can search within an airline miles program. Powered by the [Google Flights Data Scraper](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it an origin and destination, dates, party size, a budget, and an optional airline or miles program. It returns ranked flight options with price, stops, airlines, total duration, and layovers, tells you if the current fare sits below or above the typical range, and outputs a Markdown and an email-ready HTML comparison table.

## Install

```bash
npx skills add johnisanerd/claude-skill-plan-flights
```

The skill lives in the `apify-plan-flights/` folder.

## Powered by

- Actor: [Google Flights Data Scraper](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) (pay per page, MCP-ready)
- Companion skill: [claude-skill-plan-a-trip](https://github.com/johnisanerd/claude-skill-plan-a-trip)
