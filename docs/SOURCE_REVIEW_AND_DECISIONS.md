# Source Review & Architecture Decisions

**Version:** 1.0 | **Review date:** 2 January 2027

## 1. Sources reviewed

- JE-P3 39-document business book supplied as a 36-page PDF.
- Earlier PPP Digital and PPP Bisnis whitepapers prepared in this project.
- Open-source dashboard/application research supplied in the conversation.
- Current public repository metadata for gunaracorp/pppdigital and gunaracorp/pppbisnis at time of initial setup.

## 2. Important legacy ideas retained

- Village-centered economic development.
- Seven conceptual layers: village nodes, commodity zoning, trade marketplace, financial inclusion through partners, academy, logistics and governance.
- The 39-document management catalogue.
- Supplier onboarding, transaction and export SOP concepts.
- Producer income as a central impact measure.
- Open participation for PPP and non-PPP entrepreneurs.

## 3. Superseded legacy assumptions

| Legacy statement | Current decision |
|---|---|
| pppdigital.id is the JE-P3 super-app for marketplace, fintech and logistics | pppdigital.id serves party membership, KTA, organization, education and candidate administration |
| pppbisnis.com is mainly a news/investor portal | pppbisnis.com is the business and export platform |
| One shared data platform | Separate data domains and databases with a controlled optional API |
| Blockchain as mandatory truth layer | Evidence provenance, audit and conventional controls first; ledger only if justified |
| E-wallet/escrow/microfinance as early feature | Licensed partner integration after legal and commercial validation |
| Massive national/global targets presented as near-term facts | Treat as long-term aspirations until baseline, source and capacity are proven |

## 4. Claims requiring validation

The legacy PDF includes large population, village, farmer, export, income, investment, employment, platform-revenue and ROI targets, along with market-share claims. They are not reproduced as factual evidence here. Each claim requires a source, calculation, date, method, geography, unit and reviewer before external publication or fundraising.

## 5. Architecture decisions

- Separate product mandates and data stores.
- Canonical concept paper lives in this repository because JE-P3 owns the commercial ecosystem; PPP Digital links to it but retains its own membership and organization specifications.
- EOZ scores region × commodity × destination × time.
- Opportunity score and evidence confidence remain separate.
- Start with narrow MVP and one pilot chain.
- Do not create a proprietary payment wallet or escrow without a confirmed legal/licensing path.
- Candidate administration is outside JE-P3.
- No political attributes in commercial ranking, buyer allocation or price setting.

## 6. Open decisions

- Which legal entity operates JE-P3?
- Which district and commodity are pilot candidates?
- Who owns field-data verification?
- What is the first target market and buyer segment?
- Which exporter, inspection, logistics and payment partners are qualified?
- What are the approved commercial fees and producer price-protection principles?
- Which data sources may be licensed or reused?

These decisions require named owners and documented approval.
