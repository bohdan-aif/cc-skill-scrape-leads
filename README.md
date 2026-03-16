# Scrape Leads

> A Claude Code skill for scraping B2B leads via Apify with test quality verification, optional AI classification, email enrichment, and Google Sheets delivery

## What This Does

Scrapes B2B leads from Google Maps and other sources using Apify actors, then runs a small test batch first to verify data quality before committing to the full scrape. Optionally classifies leads with Claude AI, enriches missing emails via Tomba.io, and delivers the final dataset directly to a Google Sheet.

## Installation

```bash
git clone https://github.com/bohdan-aif/cc-skill-scrape-leads.git ~/.claude/skills/scrape-leads
```

Then invoke with `/scrape-leads` in Claude Code.

## Prerequisites

- Python (apify-client, anthropic, gspread, python-dotenv, pandas)

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `APIFY_API_TOKEN` | Apify scraping |
| `ANTHROPIC_API_KEY` | AI classification (optional) |
| `TOMBA_API_KEY` | Email enrichment |
| `TOMBA_API_SECRET` | Email enrichment |
| Google OAuth | Google Sheets delivery |

## Usage Examples

```
/scrape-leads "Plumbers" "New York" 500
```

```
/scrape-leads "Dentists" "United States" 4000
```

## License

MIT
