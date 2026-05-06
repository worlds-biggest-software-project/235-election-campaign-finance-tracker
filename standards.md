# Standards & API Reference

> Project: Election Campaign Finance Tracker · Generated: 2026-05-03

## Industry Standards & Specifications

### ISO Standards

No ISO standard specifically governs political finance data exchange. The closest applicable standards are:

- **ISO/IEC 27001 — Information Security Management**
  URL: https://www.iso.org/isoiec-27001-information-security.html
  Relevant for any platform handling sensitive donor and financial data. Provides a framework for establishing, implementing, maintaining, and continually improving an information security management system.

- **ISO/IEC 27018 — Protection of Personally Identifiable Information (PII) in Public Clouds**
  URL: https://www.iso.org/standard/76559.html
  Relevant when cloud-hosting contributor records. Extends ISO 27001 with controls specifically targeting PII in cloud environments — directly applicable to donor data storage.

- **ISO 20022 — Universal Financial Industry Message Scheme**
  URL: https://www.iso20022.org/
  The global financial messaging standard used by payment networks. Relevant for integrating ACH, credit card, and digital payment processing into donation workflows, as FEC-compliant platforms must reconcile actual financial transactions against reported contributions.

### W3C & IETF Standards

- **RFC 8259 — The JavaScript Object Notation (JSON) Data Interchange Format**
  URL: https://tools.ietf.org/html/rfc8259
  The normative standard for JSON, the de-facto serialisation format for all major campaign finance APIs (OpenFEC, ProPublica, FollowTheMoney, NGP VAN). Any API built for this project must conform to RFC 8259.

- **RFC 7807 — Problem Details for HTTP APIs**
  URL: https://datatracker.ietf.org/doc/rfc7807/
  Defines a standard error-response envelope for HTTP APIs. Should be adopted to provide consistent error responses across all endpoints.

- **RFC 6749 — The OAuth 2.0 Authorization Framework**
  URL: https://tools.ietf.org/html/rfc6749
  The foundational standard for delegated API access. The NGP VAN API and the Google Civic Information API both use OAuth 2.0 for authentication. Any third-party integrations should support OAuth 2.0 flows.

- **RFC 7617 — The 'Basic' HTTP Authentication Scheme**
  URL: https://tools.ietf.org/html/rfc7617
  Used by NGP VAN API for authentication (Application Name + API Key via HTTP Basic Auth). Relevant for compatibility with existing campaign finance tooling.

- **W3C Linked Data / DCAT — Data Catalog Vocabulary**
  URL: https://www.w3.org/TR/vocab-dcat-3/
  The W3C Government Linked Data Working Group recommends DCAT for publishing government dataset metadata. EU and national open-data portals (including political finance disclosures) increasingly publish metadata in DCAT/RDF. Supporting DCAT export improves interoperability with open-government data ecosystems.

- **SPARQL 1.1 — Query Language for RDF**
  URL: https://www.w3.org/TR/sparql11-query/
  W3C recommendation underpinning Linked Open Data queries. Several government transparency portals expose SPARQL endpoints. Not a primary concern for an MVP but relevant if the platform targets the linked-data ecosystem.

### Data Model & API Specifications

- **OpenAPI Specification v3.1 (OAS 3.1)**
  URL: https://spec.openapis.org/oas/v3.1.1.html
  The de-facto standard for documenting RESTful APIs. NGP VAN publishes OpenAPI/Swagger specs for its VAN API. Any public API built for this project should ship an OAS 3.1 document to enable automatic SDK generation and integration testing.

- **Open Civic Data (OCD) Identifiers & Schemas**
  URL: https://open-civic-data.readthedocs.io / https://github.com/opencivicdata
  A collaborative standard defining schemas for government organisations, people, jurisdictions, elections, bills, and votes. OCD Division IDs (e.g. `ocd-division/country:us/state:ca`) are widely used as canonical identifiers for electoral districts. Google's Civic Information API is migrating to OCD-IDs as its primary identifier scheme. Adopting OCD identifiers for jurisdictions and candidates improves interoperability with every other civic-data tool.

- **FEC Electronic Filing Format (.fec)**
  URL: https://www.fec.gov/help-candidates-and-committees/filing-reports/electronic-filing/
  The Federal Election Commission's proprietary ASCII-28-delimited filing format, used for all electronic submissions post-January 2008. Raw `.fec` files are the canonical source of truth for federal campaign finance data. The project must be able to ingest and parse this format. Conversion tools (CSV, XML) are available via the FEC's Data Conversion Tools page.

- **FEC Bulk Data CSV / XML Schema**
  URL: https://www.fec.gov/data/ · https://www.fec.gov/resources/cms-content/documents/rawdatainst.pdf
  The FEC publishes itemised bulk data as pipe-delimited files and cycle-level CSV/XML archives. These schemas define contribution, expenditure, committee, and candidate data structures — the core domain model any campaign finance tool must implement.

- **CAL-ACCESS (California Electronic Disclosure Format)**
  URL: https://www.sos.ca.gov/campaign-lobbying
  California's CAL 2.01 data format governs state-level electronic campaign finance filings. Significant because California is the largest state-disclosure system; tools targeting state-level data must support this format alongside FEC formats.

### Security & Authentication Standards

- **OWASP API Security Top 10 (2023 edition)**
  URL: https://owasp.org/API-Security/editions/2023/en/0x11-t10/
  The most widely referenced checklist for API security. Key risks for a campaign finance platform include Broken Object Level Authorization (BOLA) — preventing unauthorised access to other organisations' financial data — and Unrestricted Resource Consumption, relevant given the large bulk-download use case.

- **NIST SP 800-63 — Digital Identity Guidelines**
  URL: https://pages.nist.gov/800-63-3/
  NIST's authoritative framework for digital identity, authentication, and federation. Includes OAuth 2.0 / OpenID Connect guidance. Relevant for any government-facing deployment or integration.

- **GDPR — General Data Protection Regulation (EU) 2016/679, Article 9**
  URL: https://gdpr-info.eu/art-9-gdpr/
  Political opinions are classified as **special category data** under GDPR Article 9. Processing donor political-affiliation data requires explicit lawful basis. Campaign finance software operating in EU jurisdictions or handling EU citizen data must implement stringent controls: data minimisation, purpose limitation, and explicit consent mechanisms. UK GDPR (post-Brexit) carries identical requirements. See also GDPR Recital 56 for the political-party derogation.

### MCP Server Specifications

There is no established MCP server specification specific to election or campaign finance data. However, the **FollowTheMoney data model** (`followthemoney` Python library, https://followthemoney.tech/python/) defines a generic investigative entity schema (Person, Company, Payment, Asset, etc.) that can serve as the basis for an MCP-style structured entity graph over political finance data. OCCRP's Aleph platform (https://docs.aleph.occrp.org/) uses this schema and exposes a REST API for cross-border investigative data queries — a directly relevant model for AI-native entity resolution over campaign finance records.

---

## Similar Products — Developer Documentation & APIs

### OpenFEC (Federal Election Commission)

- **Description:** The FEC's official RESTful API providing access to all federal campaign finance filings, committee data, candidate information, and contribution/expenditure records.
- **API Documentation:** https://api.open.fec.gov/developers/
- **SDKs/Libraries:** No official SDK; community wrappers exist in Python and R. Microsoft Power Platform connector available via Data.gov.
- **Developer Guide:** https://github.com/fecgov/openFEC · https://catalog.data.gov/dataset/fec-api
- **Standards:** REST/JSON, API key authentication via API Umbrella. Responses cached with `Cache-Control: public, max-age=3600`.
- **Authentication:** API Key (request via api.data.gov registration). Rate limiting enforced by API Umbrella middleware.
- **Notes:** The eFiling system is undergoing a phased rollout in 2025–2026. Bulk data (pipe-delimited, CSV, XML) also available via FTP for offline analysis.

### ProPublica Campaign Finance API

- **Description:** REST API providing access to FEC data for US federal elections, originally developed at The New York Times in 2008. Updated daily; electronic filings refreshed every 15 minutes.
- **API Documentation:** https://propublica.github.io/campaign-finance-api-docs/ · https://projects.propublica.org/api-docs/campaign-finance/
- **SDKs/Libraries:** R package `ProPublicaR` (CRAN); no official Python SDK. Microsoft Power Platform connector available.
- **Developer Guide:** https://github.com/propublica/campaign-finance-api-docs
- **Standards:** REST/JSON and XML. Base URL: `https://api.propublica.org/campaign-finance/v1/`. GET-only.
- **Authentication:** API Key via `X-API-Key` request header. Keys obtained by emailing apihelp@propublica.org. Rate limit: 5,000 requests/day.

### NGP VAN API

- **Description:** The dominant campaign management and FEC compliance platform for Democratic campaigns in the US. Exposes a REST API covering voter files, contribution records, event management, and compliance workflows.
- **API Documentation:** https://docs.ngpvan.com/reference/overview · https://developers.ngpvan.com/van-api
- **SDKs/Libraries:** OpenAPI/Swagger spec available; Postman collection provided. Python Social Auth supports NGP VAN ActionID (OAuth2).
- **Developer Guide:** https://docs.ngpvan.com/docs · https://github.com/NGPVAN
- **Standards:** REST/JSON. OpenAPI 3.x spec published. Webhooks supported.
- **Authentication:** HTTP Basic Auth (Application Name as username, API Key as password). API Key format: `{GUID}|{0 or 1}`. Endpoints: `https://api.securevan.com/v4` (US); `https://intlapi.securevan.com/v4` (international).

### FollowTheMoney (National Institute on Money in Politics)

- **Description:** State-level campaign finance data aggregator covering all 50 US states. Provides an Ask Anything API and Entity Details API for contributions, expenditures, and donor records.
- **API Documentation:** https://www.followthemoney.org/our-data/apis/documentation · https://www.followthemoney.org/assets/FollowTheMoney-API.pdf
- **SDKs/Libraries:** R package `followr` (GitHub: jhollist/followr). Python library `followthemoney` (alephdata) implements the entity schema.
- **Developer Guide:** https://www.followthemoney.org/our-data/apis
- **Standards:** REST/XML (primary); limited JSON support. Entity API not suitable for flat/tabular export.
- **Authentication:** API Key obtained via myFollowTheMoney.org account. Key appended to requests as `&APIKey=XXXX`.

### OpenSecrets (Open Data Bulk Download)

- **Description:** Previously offered a REST API for federal campaign finance, lobbying, and personal financial disclosure data. API discontinued April 15, 2025. Open Data bulk download now the primary access mechanism.
- **API Documentation:** https://www.opensecrets.org/api (legacy, deprecated)
- **SDKs/Libraries:** Legacy R and Python wrappers exist on GitHub but are no longer maintained against an active API.
- **Developer Guide:** https://www.opensecrets.org/open-data — bulk CSV downloads for educational use.
- **Standards:** Was REST/XML and JSON. Bulk data is CSV (FEC-derived).
- **Authentication:** API key (no longer issued). Contact datasolutions@opensecrets.org for custom data arrangements.
- **Notes:** The API shutdown is significant — downstream tools that relied on OpenSecrets endpoints must migrate to OpenFEC or direct FEC bulk data.

### FARA API (US Department of Justice)

- **Description:** REST API for the Foreign Agents Registration Act filing system, providing access to registrant data and filing documents for foreign lobbying activity — adjacent to campaign finance for tracking foreign influence.
- **API Documentation:** https://efile.fara.gov/api · https://efile.fara.gov/ords/fara/r/fara_ws/api/fara-api
- **SDKs/Libraries:** No official SDKs. Raw CSV exports available via efile.fara.gov.
- **Developer Guide:** https://www.justice.gov/nsd-fara
- **Standards:** REST. Rate limit: 5 requests per 10 seconds.
- **Authentication:** Public/unauthenticated read access for basic queries; API key may be required for higher-volume requests.

### Google Civic Information API

- **Description:** Provides US election data including polling places, early vote locations, candidate data, and electoral district identifiers (OCD-IDs) for any US residential address.
- **API Documentation:** https://developers.google.com/civic-information · https://developers.google.com/civic-information/docs/v2
- **SDKs/Libraries:** Official client libraries for Python, Java, Ruby, JavaScript, Go via Google APIs client library ecosystem.
- **Developer Guide:** https://developers.google.com/civic-information/docs/using_api
- **Standards:** REST/JSON. OpenAPI-compatible. Google Discovery format.
- **Authentication:** API Key for public data; OAuth 2.0 for user-specific requests.
- **Notes:** The Representatives API was shut down on April 30, 2025 and replaced by a new Divisions API method returning OCD-IDs. Tools using the old Representatives endpoint must migrate.

### OCCRP Aleph / Aleph Pro

- **Description:** Investigative data platform used by journalists globally to track people, companies, and financial flows across document and structured datasets. Directly applicable for cross-border campaign finance investigation and entity resolution.
- **API Documentation:** https://docs.aleph.occrp.org/developers/
- **SDKs/Libraries:** `alephclient` Python CLI/library (GitHub: alephdata/alephclient). `followthemoney` Python library for entity schema.
- **Developer Guide:** https://docs.aleph.occrp.org/developers/getting-started/find-datasets/
- **Standards:** REST/JSON. Uses the FollowTheMoney entity schema (Person, Company, Payment, etc.).
- **Authentication:** API Key. Public instance at aleph.occrp.org; self-hostable under the MIT licence.
- **Notes:** Aleph Pro (rewritten platform) launched October 2025. The open-source self-hosted version remains available.

---

## International Standards & Frameworks for Political Finance

### Transparency International — Standards for Integrity in Political Finance
URL: https://www.transparency.org/en/publications/standards-for-integrity-in-political-finance-global-policy-position
Over 50 actionable recommendations organised around six principles: Transparency, Clean money, Level playing field, Gender equality, State neutrality, and Accountability. Provides a policy benchmark against which to evaluate any jurisdiction's disclosure requirements — useful context for a tool that targets multi-jurisdiction support.

### International IDEA — Political Finance Database
URL: https://www.idea.int/data-tools/data/political-finance-database
Covers 180 countries across 58 questions in four domains: bans and limits on private income, public funding, regulations on spending, and reporting/oversight/sanctions. No public programmatic API; data is downloadable. Valuable as a reference for modelling jurisdiction-specific disclosure rules.

### OSCE/ODIHR — Handbook for the Observation of Campaign Finance
URL: https://odihr.osce.org/odihr/elections/135516 · PDF: https://www.osce.org/files/f/documents/f/8/135516.pdf
The definitive international observer methodology for evaluating campaign finance legal frameworks and their implementation. Defines what fields and categories an election observation mission captures — directly useful as a data model reference for non-US jurisdictions.

### OECD — Regulatory Framework for Transparency in Political Finance
URL: https://oecd-public-integrity-indicators.org/indicators/1000097/subindicators/1000402/
Part of the OECD Public Integrity Indicators. Covers lobbying transparency, conflict-of-interest, and political finance regulations across OECD member states. Provides a comparative benchmark for building multi-jurisdiction compliance features.

### G20 Anti-Corruption Open Data Principles
URL: https://www.opengovpartnership.org/open-gov-guide/anti-corruption-political-finance/
Establishes open-data principles for political finance: standardised templates, centralised publication, timely disclosure. Relevant for designing export formats and public-access APIs that conform to international transparency expectations.

---

## Notes

1. **OpenSecrets API sunset (April 2025)** is the most significant recent change in the ecosystem. Tools and workflows depending on that API need to migrate to OpenFEC bulk data or direct FEC downloads.

2. **Google's Representatives API shutdown (April 2025)** consolidates the civic-data ecosystem around OCD-IDs. Adopting OCD identifiers from the start future-proofs the platform against further API deprecations.

3. **No global ISO standard** exists for political finance data exchange. The closest analogues are the FEC's proprietary `.fec` format (US federal), CAL-ACCESS (California), and the OSCE/ODIHR observation framework (international). A well-designed open-source tool has an opportunity to define a de-facto interoperability standard across jurisdictions.

4. **GDPR Article 9 compliance** is a hard requirement for any European deployment. Political opinions are special-category data; the platform must implement purpose limitation, data minimisation, and — in most member states — explicit consent before storing donor political-affiliation inferences.

5. **FollowTheMoney entity schema** (alephdata/followthemoney) is the closest thing to a lingua franca for investigative entity data. Adopting it as the internal domain model would enable seamless integration with Aleph Pro, OCCRP's tooling, and the broader investigative journalism ecosystem.
