# United States

## Overview

| Metric | Value |
|--------|-------|
| Country Code | US |
| Organizations | ~1,530,000 |
| Update Frequency | Monthly |
| Primary Language | English |

## Data Sources

### IRS Business Master File (BMF)
- **Type**: Government registry
- **Records**: ~1.9M tax-exempt organizations
- **Fields**: Name, EIN, address, NTEE code, ruling date, asset amount, revenue, foundation type
- **URL**: [irs.gov/charities-non-profits](https://www.irs.gov/charities-non-profits)
- **Format**: CSV bulk download
- **Update**: Monthly

### ProPublica Nonprofit Explorer
- **Type**: Aggregated IRS data + 990 filings
- **Records**: All US 501(c)(3) organizations
- **Fields**: Financial filings (multi-year), officers, compensation, program descriptions
- **URL**: [projects.propublica.org/nonprofits](https://projects.propublica.org/nonprofits/)
- **Format**: REST API (free, no key required)
- **Update**: As filings become available

### Charity Navigator
- **Type**: Independent rating agency
- **Records**: ~200,000 rated organizations
- **Fields**: Overall score, financial score, accountability score, star rating
- **URL**: [charitynavigator.org](https://www.charitynavigator.org/)
- **Format**: GraphQL API (API key required)
- **Update**: Continuous

### GuideStar / Candid
- **Type**: Transparency platform
- **Records**: ~2.5M organizations (various seal levels)
- **Fields**: Transparency seal (Bronze/Silver/Gold/Platinum), program data
- **URL**: [guidestar.org](https://www.guidestar.org/)
- **Format**: REST API (API key required)
- **Update**: Continuous

### Every.org
- **Type**: Donation platform with data
- **Records**: ~1.5M organizations
- **Fields**: Description, tags, donation URL, logo
- **URL**: [every.org](https://www.every.org/)
- **Format**: Partner API
- **Update**: Continuous

## Enrichment Sources
- Wikidata/Wikipedia (logos, social media, descriptions)
- GlobalGiving (vetted project data)
- IATI (international aid activities)
- Open Sanctions (sanctions screening)
- Trustpilot (public reviews)
- Deep website scraping (contact info, social media, donation pages)

## Data Quality Notes
- EIN is the unique identifier for US nonprofits
- Financial data available for ~65% of organizations (those filing 990/990-EZ)
- NTEE codes provide standardized classification
- Charity Navigator covers the largest and most well-known organizations
