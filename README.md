# Spanish Sociedad Anonima and SL Companies Madrid Barcelona Wave 40 Developer CLI Dataset 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Spanish and Latin American B2B Directory** (20,870,335 total rows across localized Spanish and Latin American B2B company directories on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=es-global-companies-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Spanish Sociedad Anonima and SL Companies Madrid Barcelona Wave 40 Developer CLI Dataset 2026"
```

## Sample Schema

Columns: `business_name`, `domain`, `category`, `city`, `region`, `country`, `authority_score`, `referring_domains`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/es-global-companies-v2-lists
* Browse the complete family catalog: https://specstream.ai/data/es-global-companies-v2-lists
* Pricing comparison (OpenCorporates Alternative Data Pricing 2026): https://specstream.ai/opencorporates-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
