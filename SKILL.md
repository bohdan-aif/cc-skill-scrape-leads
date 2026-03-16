---
name: scrape-leads
description: Scrape B2B leads via Apify, optionally classify with AI, enrich emails, and upload to Google Sheets. Use when the user asks to scrape leads, find leads, generate a lead list, or build a prospect list.
argument-hint: [industry] [location] [count]
disable-model-invocation: true
---

# Lead Scraping & Enrichment

Scrape B2B leads using Apify, verify quality with test scrapes, optionally classify with AI for complex niches, enrich missing emails, and deliver via Google Sheets.

## Inputs

Ask the user for any missing information:

| Input | Required | Default | Example |
|-------|----------|---------|---------|
| Industry | Yes | — | "Plumbers", "Software Agencies", "Dentists", "Roofing Companies" |
| Location | Yes | — | "New York", "United States", "EU", "UK", "Canada" |
| Total count | Yes | — | 500, 2000, 4000 |
| Classification needed? | No | No | Yes for complex niches (Product SaaS vs Agencies) |
| Classification type | No | — | "product_saas", "high_ticket", custom prompt |

If arguments were provided: `$ARGUMENTS`

## Prerequisites

Required environment variables in `.env`:

- `APIFY_API_TOKEN` — for Apify lead scraping (actor: `code_crafter/leads-finder`)
- `ANTHROPIC_API_KEY` — for LLM classification via Message Batches API (optional)
- `TOMBA_API_KEY` — for email enrichment via Tomba.io
- `TOMBA_API_SECRET` — for email enrichment via Tomba.io
- Google OAuth credentials (`config/token.json` or `service_account.json`) for Sheets upload

## Process

### Step 1: Test Scrape (25 leads)

Always start with a small test scrape to verify industry match quality before running the full scrape.

Write and run a Python script that executes the test scrape:

```python
#!/usr/bin/env python3
import os
import sys
import json
from datetime import datetime
from dotenv import load_dotenv
from apify_client import ApifyClient

load_dotenv()

def test_scrape(query, location):
    """Run test scrape with 25 leads to verify quality."""
    api_token = os.getenv("APIFY_API_TOKEN")
    if not api_token:
        print("Error: APIFY_API_TOKEN not found in .env", file=sys.stderr)
        sys.exit(1)

    client = ApifyClient(api_token)

    # Prepare actor input
    run_input = {
        "fetch_count": 25,
        "contact_job_title": [query],
        "company_keywords": [query],
        "contact_location": [location.lower()],
        "language": "en",
        # No email_status filter - scrape without email requirement
    }

    print(f"Starting test scrape for '{query}' in '{location}' (25 leads)...")

    try:
        run = client.actor("code_crafter/leads-finder").call(run_input=run_input)
    except Exception as e:
        print(f"Error running actor: {e}", file=sys.stderr)
        sys.exit(1)

    if not run:
        print("Error: Actor run failed to start", file=sys.stderr)
        sys.exit(1)

    # Fetch results
    results = []
    for item in client.dataset(run["defaultDatasetId"]).iterate_items():
        results.append(item)

    # Save to temporary file
    os.makedirs(".tmp", exist_ok=True)
    filename = ".tmp/test_leads.json"
    with open(filename, "w") as f:
        json.dump(results, f, indent=2)

    print(f"Test scrape complete: {len(results)} leads")
    print(f"Results saved to {filename}")
    return results

if __name__ == "__main__":
    # Usage: python test_scrape.py "Plumbers" "New York"
    query = sys.argv[1]
    location = sys.argv[2]
    test_scrape(query, location)
```

**Command:**
```bash
python3 /path/to/test_scrape.py "Plumbers" "New York"
```

### Step 2: Verify Quality (80%+ Industry Match)

Read `.tmp/test_leads.json` and manually check if at least **20 out of 25 leads (80%)** match the target industry.

**Decision:**
- **Pass (80%+)**: Proceed to Step 3 (Full Scrape)
- **Fail (<80%)**: Stop. Tell the user to refine their industry or location keywords. Show examples of mismatched leads so they can adjust their search.

### Step 3: Full Scrape

#### For Small Scrapes (<1000 leads)

Use the single scrape script (`scrape_apify.py`):

```bash
python3 ~/Projects/agency/outreach/workflows/Executions/scrape_apify.py \
  --query "Plumbers" \
  --location "New York" \
  --max_items 500 \
  --no-email-filter
```

**Key parameters:**
- `--query`: Industry/job title (e.g., "Plumbers", "Dentist")
- `--location`: Geographic location (e.g., "New York", "California")
- `--max_items`: Total leads to scrape
- `--job_titles`: Optional list of specific job titles (e.g., "CEO" "Founder")
- `--company_keywords`: Optional company keywords for filtering (e.g., "software" "SaaS")
- `--no-email-filter`: Skip email validation filter (faster, larger results — enrich emails later)
- `--output_prefix`: Prefix for output file (default: "leads")

**Output:** `.tmp/leads_{timestamp}.json`

#### For Large Scrapes (1000+ leads) — Use Parallel Processing

For 1000+ leads, use geographic partitioning to achieve 3-5x faster scraping at the same cost:

```bash
python3 ~/Projects/agency/outreach/workflows/Executions/scrape_apify_parallel.py \
  --query "Dentist" \
  --location "United States" \
  --total_count 4000 \
  --strategy regions \
  --no-email-filter
```

**Geographic Partitioning Strategies:**

Auto-detected based on `--location`:

| Location | Partitions | Strategy |
|----------|-----------|----------|
| United States | 4-way | Northeast, Southeast, Midwest, West |
| EU/Europe | 4-way | Western, Southern, Northern, Eastern |
| UK | 4-way | SE England, N England, Scotland/Wales, SW England |
| Canada | 4-way | Ontario, Quebec, West, Atlantic |
| Australia | 4-way | NSW, VIC/TAS, QLD, WA/SA |

**Alternative strategies:**
- `--strategy metros`: 8-way US metro areas (NYC, LA, Chicago, Dallas, Atlanta, Phoenix, DC, Portland)
- `--strategy apac`: 8-way Asia-Pacific split (Japan, Korea, Singapore, Hong Kong, India, China, SEA, AU/NZ)
- `--strategy global`: 8-way worldwide continental split
- **Custom locations**: Comma-separated cities/states (e.g., `--location "London,Paris,Berlin,Madrid"`)

**Key parameters:**
- `--query`: Industry/job title
- `--location`: Geographic location or region code (see table above)
- `--total_count`: Total leads desired (distributed across partitions)
- `--strategy`: Partition strategy (auto-detected from location, or specify `metros`, `apac`, `global`)
- `--partitions`: Override auto-detected partition count (optional)
- `--company_keywords`: Company keywords to filter
- `--no-email-filter`: Skip email validation (recommended — enrich after)

**How it works:**
1. Splits `total_count` across partitions (e.g., 4000 ÷ 4 = 1000 per partition)
2. Runs all partitions concurrently using ThreadPoolExecutor
3. Automatically deduplicates by email (preferred) or name+company+location
4. Merges results and saves to `.tmp/leads_{timestamp}.json`

**Cost:** SAME as sequential (you're scraping the same total number of leads)
**Performance:** 3-4x faster than sequential scraping

**Deduplication hash logic:**
- Primary: Email address (if available)
- Fallback: `first_name | last_name | full_name | company_name | company_domain | city | state`

**Output:** `.tmp/leads_{timestamp}.json` (deduplicated)

### Step 4: LLM Classification (Optional)

**When to use LLM classification:**

Use LLM classification for complex distinctions that keyword matching cannot capture:

- ✅ "Product SaaS vs IT consulting agencies"
- ✅ "High-ticket vs low-ticket businesses"
- ✅ "Subscription vs one-time payment models"
- ✅ "B2B vs B2C companies"
- ❌ "Dentists" or "Realtors" (simple keyword matching works fine)

**Classification process:**

Run the classification script with the Anthropic Message Batches API for parallel processing:

```bash
python3 ~/Projects/agency/outreach/workflows/Executions/classify_leads_llm.py \
  .tmp/leads_{timestamp}.json \
  --classification_type product_saas \
  --output .tmp/classified_leads.json
```

**Built-in classification types:**
- `product_saas`: Distinguishes product SaaS companies from service/agency companies

**Custom classification:**
You can also create a custom classification prompt by editing the script or passing custom indicators.

**Classification prompt structure:**
```
Classify this company as {PRIMARY_CLASS}, {EXCLUDE_CLASS}, or UNCLEAR.

Company: {company_name}
Description: {company_description}

Indicators for {PRIMARY_CLASS}:
- [List of indicators]

Indicators for {EXCLUDE_CLASS}:
- [List of indicators]

Respond with ONLY the classification (one word).
```

**For product_saas classification:**
- PRODUCT_SAAS indicators: "our platform", "subscription", "sign up", "dashboard", "API access", "pricing plans", "self-serve", "freemium"
- SERVICE indicators: "we help companies", "consulting", "agency", "custom development", "professional services", "implementation"

**Confidence levels:**
- **High confidence**: Only includes leads classified as primary class (strictest)
- **Medium confidence** (default): Includes primary class + unclear
- **Low confidence**: Excludes only the exclude class

**Performance:**
- ~2 minutes for 3,000 leads
- ~$0.30 per 1,000 leads (using Claude Sonnet via Message Batches API)

**Output:** `.tmp/classified_leads.json` (use this file for the next step instead of the original)

### Step 5: Upload to Google Sheet

Upload the final lead list (classified or original) to a Google Sheet using the `update_sheet.py` script:

```bash
python3 ~/Projects/agency/outreach/workflows/Executions/update_sheet.py \
  .tmp/leads_{timestamp}.json \
  --sheet_name "Dentists - United States - 4000 Leads"
```

**How it works:**

```python
#!/usr/bin/env python3
import os
import sys
import json
import pandas as pd
import gspread
from google.oauth2.service_account import Credentials

def upload_to_sheet(json_file, sheet_name=None):
    """Upload JSON leads to Google Sheet."""

    # Read JSON
    with open(json_file, 'r') as f:
        data = json.load(f)

    # Convert to DataFrame
    df = pd.json_normalize(data)

    # Authenticate (supports OAuth token.json or service_account.json)
    if os.path.exists('config/token.json'):
        from google.oauth2.credentials import Credentials as UserCredentials
        creds = UserCredentials.from_authorized_user_file('config/token.json', SCOPES)
    else:
        creds = Credentials.from_service_account_file('service_account.json', scopes=SCOPES)

    client = gspread.authorize(creds)

    # Create or open sheet
    if sheet_name:
        try:
            sh = client.open(sheet_name)
        except gspread.SpreadsheetNotFound:
            sh = client.create(sheet_name)
    else:
        sh = client.create(f"Leads Import - {os.path.basename(json_file)}")

    worksheet = sh.get_worksheet(0)
    worksheet.clear()

    # Prepare data
    all_data = [df.columns.values.tolist()] + df.values.tolist()

    # Resize if needed
    required_rows = len(all_data)
    required_cols = len(df.columns)
    if required_rows > worksheet.row_count or required_cols > worksheet.col_count:
        worksheet.resize(rows=required_rows, cols=required_cols)

    # Upload in chunks for large datasets (>1000 rows)
    if len(all_data) > 1000:
        print(f"Large dataset detected ({len(all_data)} rows). Using chunked batch update...")
        chunk_size = 1000
        for i in range(0, len(all_data), chunk_size):
            chunk = all_data[i:i + chunk_size]
            start_row = i + 1
            end_row = start_row + len(chunk) - 1

            # Calculate end column letter
            def col_letter(n):
                result = ""
                while n >= 0:
                    result = chr(n % 26 + 65) + result
                    n = n // 26 - 1
                return result

            end_col = col_letter(len(df.columns) - 1)
            range_name = f"A{start_row}:{end_col}{end_row}"
            worksheet.update(values=chunk, range_name=range_name, value_input_option='RAW')
            print(f"  Updated rows {start_row}-{end_row}")
    else:
        worksheet.update(values=all_data, value_input_option='RAW')

    return sh.url

# Usage
url = upload_to_sheet(".tmp/leads_20260224_143022.json", "Dentists - US - 4000")
print(f"Success! Sheet URL: {url}")
```

**Output:** Google Sheet URL (this is the PRIMARY deliverable)

**Important:** The Google Sheet URL is the ONLY deliverable. Do not present `.tmp/` JSON files to the user — they are temporary intermediates.

### Step 6: Email Enrichment

Run email enrichment on the Google Sheet to fill in missing emails using Tomba.io.

**CRITICAL: Always run enrichment in the foreground and wait for completion before notifying the user.**

```bash
python3 ~/Projects/agency/outreach/workflows/Executions/enrich_emails.py <SHEET_URL>
```

**Two strategies based on dataset size:**

#### Concurrent API (All dataset sizes)

Tomba.io uses concurrent individual API calls for all enrichment requests:

```python
import httpx
import time

def enrich_bulk(leads_without_email):
    """Enrich emails using Tomba.io Email Finder API."""

    api_key = os.getenv("TOMBA_API_KEY")
    api_secret = os.getenv("TOMBA_API_SECRET")

    # Tomba.io doesn't have a bulk endpoint - use concurrent individual calls
    # This example shows the Email Finder endpoint structure

    results = []
    for lead in leads_without_email:
        try:
            # Extract domain from company info or use company name
            domain = lead.get("company_domain", "")
            first_name = lead.get("first_name", "")
            last_name = lead.get("last_name", "")

            if not domain or not first_name or not last_name:
                results.append(None)
                continue

            # Email Finder API
            resp = httpx.get(
                f"https://api.tomba.io/v1/email-finder",
                params={
                    "domain": domain,
                    "first_name": first_name,
                    "last_name": last_name
                },
                headers={
                    "X-Tomba-Key": api_key,
                    "X-Tomba-Secret": api_secret
                },
                timeout=30
            )

            data = resp.json()
            email = data.get("data", {}).get("email")
            results.append(email)

        except Exception as e:
            print(f"Error enriching {first_name} {last_name}: {e}")
            results.append(None)

    return results

# Process ~1000 rows in ~5-10 minutes with concurrent requests
```

#### Alternative: Domain Search API

For cases where you want to find all emails at a domain:

```python
import httpx
from concurrent.futures import ThreadPoolExecutor, as_completed

def enrich_concurrent(leads_without_email):
    """Enrich emails using Tomba.io concurrent individual API calls."""

    api_key = os.getenv("TOMBA_API_KEY")
    api_secret = os.getenv("TOMBA_API_SECRET")

    def enrich_one(lead):
        try:
            domain = lead.get("company_domain", "")
            first_name = lead.get("first_name", "")
            last_name = lead.get("last_name", "")

            if not domain or not first_name or not last_name:
                return None

            resp = httpx.get(
                "https://api.tomba.io/v1/email-finder",
                params={
                    "domain": domain,
                    "first_name": first_name,
                    "last_name": last_name
                },
                headers={
                    "X-Tomba-Key": api_key,
                    "X-Tomba-Secret": api_secret
                },
                timeout=30
            )
            data = resp.json()
            return data.get("data", {}).get("email")
        except Exception:
            return None

    results = []
    with ThreadPoolExecutor(max_workers=20) as executor:
        futures = {executor.submit(enrich_one, lead): lead for lead in leads_without_email}
        for future in as_completed(futures):
            email = future.result()
            results.append(email)

    return results
```

**Important workflow notes:**
1. Tomba.io uses concurrent individual API calls for all enrichment (no bulk endpoint)
2. Concurrent API makes up to 20 parallel calls at a time
3. Processing ~1000 rows takes approximately 5-10 minutes
4. Wait for enrichment to complete before notifying user
5. Batch update the Google Sheet with enriched emails
6. Present the FINAL Google Sheet URL to the user (same URL, updated content)

**Output:** Updated Google Sheet URL (final deliverable with enriched emails)

## Outputs (Deliverables)

Present the user with:

1. **Google Sheet URL** — the primary and ONLY deliverable
2. **Summary statistics:**
   - Total leads scraped
   - Industry match rate (from test scrape)
   - Email enrichment rate (before/after)
   - Classification breakdown (if applicable, e.g., "1,213 Product SaaS, 1,626 Services, 161 Unclear")
3. **Time breakdown** (if parallel scraping was used):
   - Total time
   - Average partition time
   - Speedup vs sequential

**IMPORTANT:** Local JSON files in `.tmp/` are temporary intermediates used for processing. They are NOT deliverables and should never be presented to the user as final outputs.

## Edge Cases

- **No leads found**: Apify returns empty list → Ask user to broaden search query or try different keywords
- **Low quality test scrape (<80% match)**: Stop and ask user to refine industry or location
- **All "unclear" classification (>80%)**: Data quality is poor — suggest improving scrape keywords or manual review
- **Apify rate limits**: Automatically handled by parallel scraping with geographic partitioning
- **Google Sheets auth error**: Delete expired `config/token.json` and re-authenticate via OAuth flow
- **Tomba.io API timeout**: Script uses concurrent individual API calls for all enrichment requests
- **Large dataset Sheet upload fails**: Script automatically uses chunked batch updates for >1000 rows

## Error Handling

- **Authentication Error (Apify)**: Ensure `APIFY_API_TOKEN` is set in `.env`
- **Authentication Error (Google)**: Ensure `config/token.json` or `service_account.json` exists and has proper scopes
- **Authentication Error (Tomba.io)**: Ensure `TOMBA_API_KEY` and `TOMBA_API_SECRET` are set in `.env`
- **Actor run failed**: Check Apify account credits and API token validity
- **Dataset too large for single upload**: Script auto-chunks into 1000-row batches

## Cost Estimates

| Component | Cost per Lead | Notes |
|-----------|--------------|-------|
| Apify scraping | ~$0.01-0.02 | Based on `code_crafter/leads-finder` actor |
| LLM classification | ~$0.0003 | Anthropic Message Batches API (Claude Sonnet) |
| Email enrichment | Varies | Depends on Tomba.io plan (typically $0.01-0.05 per email) |
| **Total (without enrichment)** | ~$0.01-0.02 | |

**Parallel scraping cost:** SAME as sequential (you're scraping the same total number of leads, just distributed across regions)

## Performance Benchmarks

| Dataset Size | Sequential Time | Parallel Time (4-way) | Speedup |
|--------------|----------------|---------------------|---------|
| 1,000 leads | ~8 min | ~3 min | 2.7x |
| 4,000 leads | ~30 min | ~8 min | 3.8x |
| 10,000 leads | ~75 min | ~20 min | 3.8x |

**Note:** Performance varies based on Apify server load and location complexity.
