# Japan

## Overview

| Metric | Value |
|--------|-------|
| Country Code | JP |
| Organizations | ~89,000 |
| Update Frequency | Regular |
| Primary Language | Japanese |

## Data Sources

### Cabinet Office NPO Portal
- **Type**: Government NPO registry
- **Records**: ~89,000 NPO corporations
- **Fields**: Name, address, purpose, activities, officers, financial data, prefecture
- **URL**: [npo-homepage.go.jp](https://www.npo-homepage.go.jp/)
- **Format**: Bulk ZIP download (cp932 encoding, 68 prefectures)
- **Update**: Regular

## Data Quality Notes
- Data uses cp932 (Shift_JIS) encoding, requires conversion
- Organized by 68 prefectures (47 prefectures + designated cities)
- Japanese-language fields require careful handling for search/display

## Enrichment Sources
- Wikidata/Wikipedia, IATI, Open Sanctions
- Deep website scraping (Japanese-language patterns)
