# Canada

## Overview

| Metric | Value |
|--------|-------|
| Country Code | CA |
| Organizations | ~80,000 |
| Update Frequency | Annual (T3010 filings) |
| Primary Language | English / French |

## Data Sources

### CRA T3010 (Canada Revenue Agency)
- **Type**: Government registry and financial filings
- **Records**: ~80,000 registered charities
- **Fields**: Name, BN, address, programs, revenue, expenditure, assets, compensation
- **URL**: [open.canada.ca](https://open.canada.ca/)
- **Format**: OData API + bulk download
- **Update**: Annual filing cycle

### CRA Directors
- **Type**: Government officer records
- **Fields**: Director names, positions
- **Format**: OData API

## Enrichment Sources
- Wikidata/Wikipedia, IATI, GlobalGiving, Open Sanctions
- Deep website scraping (English/French patterns)
