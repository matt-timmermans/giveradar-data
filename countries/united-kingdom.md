# United Kingdom

## Overview

| Metric | Value |
|--------|-------|
| Country Code | GB |
| Organizations | ~171,000 |
| Update Frequency | Monthly |
| Primary Language | English |

## Data Sources

### Charity Commission for England and Wales (CCEW)
- **Type**: Government registry
- **Records**: ~170,000 registered charities
- **Fields**: Name, registration number, activities, income, expenditure, trustees, contact info, classification
- **URL**: [gov.uk/government/organisations/charity-commission](https://www.gov.uk/government/organisations/charity-commission)
- **Format**: Bulk CSV download + API
- **Update**: Monthly

### CCEW Financial Data
- **Type**: Government financial records
- **Fields**: Annual return data, income, spending, reserves, employee count
- **Format**: Bulk CSV

### CCEW Trustees
- **Type**: Government officer records
- **Fields**: Trustee names, appointment dates
- **Format**: Bulk CSV

### FindThatCharity (CharityBase)
- **Type**: Aggregator (CCEW + OSCR + CCNI)
- **Records**: UK-wide coverage including Scotland and Northern Ireland
- **Fields**: Aggregated charity data from all three UK regulators
- **URL**: [findthatcharity.uk](https://findthatcharity.uk/)
- **Format**: REST API (free)
- **Update**: Regular

## Enrichment Sources
- Wikidata/Wikipedia, IATI, GlobalGiving, Open Sanctions, Trustpilot
- Deep website scraping (English patterns)
