# GiveRadar Open Charity Data

**The world's most comprehensive nonprofit database** — 7M+ charities across 60+ countries, aggregated from 100+ official government registries, regulatory databases, and vetted nonprofit platforms.

[giveradar.com](https://giveradar.com)

---

## What is GiveRadar?

GiveRadar is a charity intelligence platform that aggregates, verifies, and enriches nonprofit data from official sources worldwide. We provide transparency scores, financial analysis, and organizational data to help donors, researchers, and nonprofits themselves make informed decisions.

### Key Numbers

| Metric | Value |
|--------|-------|
| Total nonprofits | 7,000,000+ |
| Countries covered | 60+ |
| Data sources | 100+ |
| Data points per charity | Up to 80+ |
| Update frequency | Weekly to monthly |

## Data Sources by Country

Each country file in the [`/countries`](./countries/) directory contains:

- Official data sources used
- Number of organizations
- Data fields available
- Update frequency
- Source URLs and documentation links

### Coverage Overview

| Region | Countries | Total Orgs | Primary Sources |
|--------|-----------|------------|-----------------|
| **North America** | US, CA, MX | ~1.7M | IRS BMF, CRA T3010, SAT Donatarias |
| **Europe** | 25 countries | ~3.5M | CCEW, RNA, ZER, KBO, ACNC, PRH, CVR, and more |
| **Latin America** | 10 countries | ~1.2M | RUES, CNPJ, APCI, IGJ, Registro Central |
| **Asia-Pacific** | 12 countries | ~3.4M | NGO Darpan, NPO Portal, PCNC, NGOAB |
| **Africa** | 8 countries | ~220K | DSD NPO, CAC, IATI |
| **Middle East** | 2 countries | ~165K | data.gov.il, Sivil Toplum |

## Data Fields

GiveRadar collects and normalizes the following data points (where available):

### Core Information
- Organization name, registration number, country, address, city
- Website, email, phone
- Founded year, organization type/legal form
- Mission statement, description

### Financial Data
- Annual revenue, expenses, assets, liabilities
- Program spending ratio, admin ratio, fundraising ratio
- Revenue trend (year-over-year)
- Historical filing data (multi-year)

### Transparency & Trust
- GiveRadar Trust Score (0-100, multi-factor)
- Charity Navigator score/rating (US)
- GuideStar transparency seal (US)
- Trustpilot rating
- Sanctions screening (Open Sanctions)

### Organizational
- Board members / officers / trustees
- Executive compensation
- Employee count, size category
- Cause tags, category classification
- SDG alignment

### Digital Presence
- Social media profiles (Twitter, Facebook, Instagram, LinkedIn, YouTube)
- Logo URL, donation page URL
- Annual report PDFs

## Methodology

### Data Collection
1. **Primary import** — Bulk data from official government registries (CSV, API, CKAN, OData)
2. **Enrichment** — Cross-referencing with 16+ external services (ProPublica, Wikidata, IATI, GlobalGiving, Every.org, etc.)
3. **Deep scraping** — Language-specific website scraping for 50+ countries to extract contact info, social media, and organizational details
4. **Community input** — Charity representatives can claim and update their profiles

### Trust Score

The GiveRadar Trust Score (0-100) evaluates charities across six dimensions:

| Category | Max Points | What We Measure |
|----------|-----------|-----------------|
| Registration | 15 | Official registry listing, valid registration number |
| Financial Transparency | 20 | Published financials, audit reports, spending ratios |
| Organizational Transparency | 15 | Board/officer disclosure, mission statement, contact info |
| Third-Party Recognition | 10 (bonus) | CN rating, GuideStar seal, DZI seal, CBF certification |
| Community Trust | 5 (bonus) | Trustpilot score, review volume |
| Penalties | -25 (max) | Sanctions matches, red flags |

Base score: 30. Maximum: 100. Self-reported financial data is capped at 70.

### Deduplication

Records are deduplicated by matching organization name + country code. The most data-complete record is kept as the primary, with fields merged from duplicates. Related data (filings, officers, reviews) is reassigned to the primary record.

### Category Classification

Organizations are classified using:
1. **NTEE codes** (US charities) — mapped to 14 standard category groups
2. **Registry categories** — free-text from national registries, normalized via keyword matching
3. **Name-based classification** — multilingual keyword matching for 14 categories across 11+ languages

### Cause Tags

Specific causes (e.g., "Clean Water", "Mental Health", "Animal Rescue") are extracted from:
1. Organization descriptions using multilingual keyword rules (30+ causes, 10+ languages)
2. External platforms (GlobalGiving themes, Every.org tags)

## Update Schedule

| Data Type | Frequency | Method |
|-----------|-----------|--------|
| Government registry data | Monthly | Bulk re-import |
| Financial filings | Quarterly | API polling |
| Website scraping | Monthly | Automated deep scrape |
| Trust scores | After each data update | Batch recalculation |
| News monitoring | Daily | GDELT + Google News |
| Sanctions screening | Monthly | Open Sanctions matching |

## Data Quality

- **Registration numbers** are validated against country-specific formats
- **Email addresses** are scored with a confidence system (0-100) based on domain matching
- **Financial data** is cross-referenced across multiple sources where available
- **Duplicate detection** runs after every major import
- **Sanctions screening** flags organizations matching OFAC, EU, UN, and other sanctions lists

## API Access

GiveRadar offers API access for researchers and developers:

- **Free tier**: 100 requests/day
- **Pro tier**: 10,000 requests/day
- **Enterprise**: Unlimited + bulk export

Documentation: [giveradar.com/api/docs](https://giveradar.com/api/docs)

## Contributing

If you represent a nonprofit and want to update your organization's data:
1. Visit your charity's page on [giveradar.com](https://giveradar.com)
2. Click "Claim this charity"
3. Verify your identity and update your information

For data corrections or new data source suggestions, please [open an issue](https://github.com/giveradar/data/issues).

## License

This repository contains metadata about our data sources, methodology, and coverage — not the charity data itself. The charity data on giveradar.com is compiled from public sources and is available through our API.

Source data is subject to the terms of each respective government registry or data provider.

## Citation

If you use GiveRadar data in research, please cite:

```
GiveRadar. (2026). Global Nonprofit Database.
https://giveradar.com
```

---

Built with transparency in mind. Because charities that ask for public trust should be publicly accountable.
