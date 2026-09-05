# GiveRadar data: sources, coverage and methodology

[GiveRadar](https://giveradar.com) is a free charity intelligence platform covering 7.9 million+ nonprofits in 100+ countries, sourced from official government charity registries and tax authorities. Every profile carries an integrity assessment, financials where the register publishes them, leadership, red flags and the provenance of each field.

This repository documents where the data comes from and how it is processed. It does not contain the dataset itself: individual lookups are free on the site, through the [REST API](https://giveradar.com/api/docs/), the [MCP server](https://giveradar.com/mcp/) and the [Python client](https://github.com/matt-timmermans/giveradar-python); bulk access is licensed per contract.

## Key numbers

| Metric | Value |
|---|---|
| Organizations in the database | 7.9 million+ |
| Countries | 100+ |
| Government registers documented here | 52 |
| Integrity assessment | 0-100, five disclosure components |
| Update cadence | Registers monthly to quarterly per source; benchmarks weekly; news nightly |

## Coverage by country

One file per country in [`countries/`](./countries/) with the register, identifier scheme, refresh date and field coverage. Countries marked directory are listed from a non-government source and are not registry-verified.

| Country | Register or directory | Format | Refresh | Listed |
|---|---|---|---|---|
| [Argentina](./countries/argentina.md) | Inspección General de Justicia (IGJ) | Open data portal | 2026-02 | 145,230 |
| [Australia](./countries/australia.md) | Australian Charities and Not-for-profits Commission (ACNC) | Bulk CSV download (Charity Register + AIS) | 2026-04 | 63,891 |
| [Austria](./countries/austria.md) (directory) | Vereinsregister (Federal Ministry of the Interior) | Public register | 2026-02 | 614 |
| [Bangladesh](./countries/bangladesh.md) | NGO Affairs Bureau | Public register | 2026-02 | 2,702 |
| [Belgium](./countries/belgium.md) | Banque-Carrefour des Entreprises / Kruispuntbank van Ondernemingen (KBO) | Bulk download | 2026-02 | 47,182 |
| [Brazil](./countries/brazil.md) | Receita Federal CNPJ Public Data | Bulk download | 2026-02 | 571,978 |
| [Canada](./countries/canada.md) | Canada Revenue Agency (CRA) T3010 Charity Returns | Bulk CSV download | 2026-04 | 61,497 |
| [Chile](./countries/chile.md) | Registro Civil + Registro Nacional de Personas Jurídicas | Open data portal | 2026-02 | 16,443 |
| [Colombia](./countries/colombia.md) | RUES (Registro Unico Empresarial y Social) + DIAN RTE | API (Socrata) | 2026-02 | 161,133 |
| [Croatia](./countries/croatia.md) | Registar udruga (Ministry of Public Administration) | Public register | 2026-02 | 41,978 |
| [Czech Republic](./countries/czech-republic.md) | Justice.cz (Ministry of Justice business register) | Public register | 2026-02 | 7,512 |
| [Denmark](./countries/denmark.md) | CVR (Central Business Register) | ElasticSearch API | 2026-03 | 168,294 |
| [Estonia](./countries/estonia.md) | Estonian e-Business Register (RIK) | Open data (CSV/JSON) | 2026-02 | 14,816 |
| [Finland](./countries/finland.md) | PRH (Finnish Patent and Registration Office), Poliisihallitus fundraising permits, Vero tax lists, STEA | Open data API + published registers | 2026-08 | 81,951 |
| [France](./countries/france.md) | Répertoire National des Associations (RNA), Ministry of the Interior | Bulk CSV download | 2026-03 | 492,665 |
| [Germany](./countries/germany.md) | Bundeszentralamt für Steuern (BZSt) Zuwendungsempfängerregister | Public charity register | 2026-05 | 682,326 |
| [Ghana](./countries/ghana.md) | Department of Social Welfare NGO Registry | Public register | 2026-02 | 2,636 |
| [Hungary](./countries/hungary.md) | civil.info.hu (National Civil Information Portal) | Public register | 2026-02 | 76,301 |
| [India](./countries/india.md) | FCRA register (Ministry of Home Affairs, FCRA Online) | Bulk CSV download | 2026-02 | 14,544 |
| [Indonesia](./countries/indonesia.md) (directory) | Research-institute NGO database (non-government source, not named by agreement) | Research database | 2026-02 | 1,696 |
| [Ireland](./countries/ireland.md) | Charities Regulator (Charities Regulatory Authority) | Public register (XLSX) + Annual Reports CSV | 2026-06 | 11,460 |
| [Isle of Man](./countries/isle-of-man.md) | Isle of Man Register of Charities (Charities Registration and Regulation Act 2019) | Official register (PDF index) | 2026-06 | 611 |
| [Israel](./countries/israel.md) | GuideStar Israel + data.gov.il Amutot registry | REST API | 2026-03 | 40,243 |
| [Italy](./countries/italy.md) | RUNTS (Registro Unico Nazionale del Terzo Settore) | Public register | 2026-02 | 149,139 |
| [Japan](./countries/japan.md) | Cabinet Office NPO Portal Site | Bulk download | 2026-03 | 49,473 |
| [Jersey](./countries/jersey.md) | Jersey Charity Commissioner (Charities (Jersey) Law 2014) | Public Register of Charities | 2026-06 | 381 |
| [Kenya](./countries/kenya.md) (directory) | NGO Coordination Board | Public register | 2026-02 | 4,341 |
| [Latvia](./countries/latvia.md) | Lursoft Enterprise Register | Public register | 2026-02 | 22,456 |
| [Malaysia](./countries/malaysia.md) (directory) | Curated NGO directory (non-government source, not named by agreement) | Curated directory | 2026-02 | 1,737 |
| [Mexico](./countries/mexico.md) | SAT Donatarias Autorizadas | Bulk download | 2026-04 | 10,528 |
| [Nepal](./countries/nepal.md) | Social Welfare Council (SWC) | Public registry | 2026-02 | 57,128 |
| [Netherlands](./countries/netherlands.md) | Belastingdienst ANBI Register | XML download | 2026-04 | 48,665 |
| [New Zealand](./countries/new-zealand.md) | Charities Services (Department of Internal Affairs) | OData API | 2026-04 | 29,036 |
| [Nigeria](./countries/nigeria.md) | Corporate Affairs Commission (CAC) | Public register | 2026-02 | 15,448 |
| [Norway](./countries/norway.md) | Brønnøysund Register Centre | REST API + accounts | 2026-04 | 133,107 |
| [Peru](./countries/peru.md) | Agencia Peruana de Cooperación Internacional (APCI) | Public register | 2026-02 | 3,112 |
| [Philippines](./countries/philippines.md) | DSWD accreditation and licensing lists | Published lists | 2026-02 | 1,804 |
| [Poland](./countries/poland.md) | Krajowy Rejestr Sądowy (KRS) | REST API | 2026-02 | 127,206 |
| [Portugal](./countries/portugal.md) (directory) | Base de Dados Social (BDS) | REST API | 2026-04 | 36,576 |
| [Romania](./countries/romania.md) | Registrul National ONG (Ministry of Justice) | Bulk download | 2026-06 | 119,632 |
| [Russia](./countries/russia.md) | Ministry of Justice SONKO Registry | Public registry | 2026-04 | 43,789 |
| [Serbia](./countries/serbia.md) | Agencija za privredne registre (APR) | Public register | 2026-02 | 34,994 |
| [South Africa](./countries/south-africa.md) | Department of Social Development NPO Directorate | REST API | 2026-04 | 209,998 |
| [South Korea](./countries/south-korea.md) | Ministry of Interior public-interest corp registry + NTS 공익법인 disclosures | Public registries | 2026-04 | 10,971 |
| [Spain](./countries/spain.md) | Registro Nacional de Asociaciones (Ministerio del Interior) | Bulk download | 2026-02 | 184,546 |
| [Sweden](./countries/sweden.md) | Skatteverket (Swedish Tax Agency) | Excel download | 2026-03 | 140,237 |
| [Switzerland](./countries/switzerland.md) | Zentralregister der schweizerischen Stiftungen (ZEWO + foundation registry) | Public register | 2026-02 | 26,049 |
| [Tanzania](./countries/tanzania.md) | Ministry of Community Development NGO Registry | Public register | 2026-02 | 8,916 |
| [Thailand](./countries/thailand.md) | Revenue Department e-Donation lists of approved charitable organizations | Published lists | 2026-02 | 46,771 |
| [Ukraine](./countries/ukraine.md) | USREOU (Unified State Register of Legal Entities) | Open data portal | 2026-02 | 141,354 |
| [United Kingdom](./countries/united-kingdom.md) | Charity Commission for England & Wales (CCEW), OSCR (Scotland), CCNI (Northern Ireland) | Bulk JSON + CSV downloads | 2026-06 | 203,809 |
| [United States](./countries/united-states.md) | IRS Exempt Organizations Master File + Form 990 filings | Bulk CSV + XML download | 2026-04 | 1,276,664 |

## What a profile contains

- Identity: legal name, registration number in the register's own scheme, country, address, legal form, founding year.
- Contact and digital presence: website, email, phone, social profiles, logo, donation page, annual report documents. Only addresses the charity or its regulator published; a blocklist keeps scraped vendor, placeholder and font-licence addresses out.
- Financials: revenue, expenses, program and administrative spending, assets and liabilities, multi-year filings, executive compensation, where the register or tax filing publishes them.
- Leadership: officers, trustees and board members as filed.
- Classification: category, cause tags from a fixed vocabulary, UN SDG alignment.
- Integrity assessment and red flags (below), cohort benchmarks against comparable organizations.
- Provenance: the list of sources behind each record (`data_sources`) and the register refresh date shown as "Last updated".

## Integrity assessment

A 0-100 score of public disclosure, not of impact and not a safety verdict. Components: Registration (0-20), Financial Transparency (0-30, disclosure only), Governance (0-20), Contact Availability (0-10), Data Recency (0-20); red flag penalty up to -20. Active red-flag types: high executive pay, stale filings (a gap of five years or more), bare-minimum disclosure. GiveRadar never penalizes an organization for revenue changes, news coverage, size or its register's publishing lag. Method: https://giveradar.com/methodology/

## Methodology

1. Import: bulk pulls from each government register (CSV, XML, API, PDF where that is all the register offers). Records are matched on registration number and country; imports create or update, never delete.
2. Enrich: the organization's own website (contact pages, documents, team pages), Wikidata, IATI, GDELT news. No paid aggregator platforms; fields are filled only when empty, never overwritten with weaker data.
3. Clean: removal of non-charities (government bodies, trade associations, political parties, dissolved entities) by soft exclusion with the reason recorded; per-country deduplication on identifier, name and website; casing and contact normalization.
4. Compute: integrity assessment, financial ratios, red flags, cohort benchmarks.
5. Tag: category, cause tags and SDG goals through fixed vocabularies.

Each country pass ends with an independent audit before the country is marked closed. Lessons from audits are folded back into the process.

## Third-party sources

- [DZI Spenden-Siegel](https://www.dzi.de/): German quality seal for fundraising charities
- [GDELT Project](https://www.gdeltproject.org/): Global news article tone and sentiment
- [Wikidata](https://www.wikidata.org/): Structured open knowledge (Wikipedia links, social handles, logos)
- [IATI Datastore](https://iatistandard.org/): International development cooperation activities

Not used: commercial charity databases, review platforms and crowdfunding platforms. Sanctions-list matching was removed in 2026 because generic charity names produced false positives; it will not return without a precision-first rebuild.

## Access

- Site: https://giveradar.com (free, no account needed for lookups)
- REST API: https://giveradar.com/api/docs/ (free key 10 requests/day; Pro 10,000/day; Enterprise 100,000/day)
- MCP server for AI agents: https://giveradar.com/mcp/ (keyless free tier)
- Python client and CLI: `pip install giveradar` (https://github.com/matt-timmermans/giveradar-python)
- For LLMs: https://giveradar.com/llms.txt and https://giveradar.com/llms-full.txt
- Bulk extracts: licensed per contract, info@giveradar.com

## Licence

Data is free for individual use under the GiveRadar Terms (https://giveradar.com/terms/); bulk and commercial access is licensed per contract (info@giveradar.com); methodology documentation and data schemas are CC BY 4.0. Attribution requested: "GiveRadar (giveradar.com)".

Source data remains subject to the terms of each register or provider, which is why provenance is documented per source.

## Citation

```
GiveRadar (2026). GiveRadar charity intelligence platform. https://giveradar.com
```

## Corrections

Charity representatives can claim and update their organization's page on giveradar.com. For source or coverage corrections open an issue in this repository.

Regenerated 2026-09-05 by `export_data_repo_docs` from the GiveRadar codebase.
