# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Election Campaign Finance Tracker · Created: 2026-05-22

## Philosophy

This model uses PostgreSQL's JSONB columns strategically alongside traditional relational tables. Core entities (committees, contacts, contributions, filings) have typed relational columns for fields that are queried, filtered, or aggregated constantly, while variable, jurisdiction-specific, or extensible fields are stored in JSONB columns. This "relational spine with flexible edges" approach is well-suited to campaign finance because state-level compliance rules vary enormously: California's CAL-ACCESS format requires different fields than New York or Texas, and new jurisdictions can be supported without schema migrations.

The pattern is widely used in modern SaaS platforms (Stripe stores payment metadata in JSONB, Shopify uses JSONB for custom attributes) and PostgreSQL's GIN indexes on JSONB columns make these fields queryable at scale. The design also accommodates the rapid iteration typical of an MVP: when a new compliance field is needed for a specific state, it can be added to the JSONB column immediately rather than waiting for a migration cycle.

This is the pragmatic middle ground between the rigidity of full normalisation and the chaos of a document database. The relational spine ensures referential integrity for core relationships, while JSONB columns absorb the long tail of jurisdiction-specific, form-specific, and donor-specific metadata.

**Best for:** Teams building an MVP that must support multi-jurisdiction compliance quickly, where schema evolution speed is more important than perfect normalisation, and where the number of state-specific fields is large and unpredictable.

**Trade-offs:**
- (+) Fast schema evolution: new fields can be added to JSONB without migrations
- (+) Multi-jurisdiction support without a separate table per state
- (+) JSONB GIN indexes make flexible fields queryable
- (+) Reduces table count by absorbing one-off fields into parent records
- (+) Natural fit for API responses (JSONB columns serialize directly to JSON)
- (-) JSONB fields bypass CHECK constraints and foreign key enforcement
- (-) Data integrity for JSONB content must be enforced at application level or via JSON Schema validation
- (-) Complex JSONB queries can be slower than indexed relational columns
- (-) ORM support for JSONB varies; some frameworks treat it as opaque
- (-) Documentation discipline required to keep JSONB field definitions discoverable

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FEC Bulk Data Schema | Core FEC fields (CMTE_ID, CAND_ID, amount, date) are relational columns; schedule-specific fields stored in JSONB |
| FEC Form 3/3P/3X Schedules | `schedule_data` JSONB column on contributions/disbursements stores form-specific fields that vary by schedule type |
| CAL-ACCESS (California) | State-specific filing fields stored in `state_filing_data` JSONB on filings table |
| Open Civic Data (OCD) Division IDs | `ocd_id` is a relational TEXT column on jurisdictions; state-specific rule details in JSONB |
| FEC Contribution Limits | Core limits are relational; limit exceptions, special rules, and state-specific thresholds in JSONB |
| ISO 3166-1/3166-2 | Country and state codes as relational columns; sub-state geography in JSONB |
| GDPR Article 9 | `privacy_settings` JSONB on contacts stores consent records and data-processing bases per jurisdiction |
| FollowTheMoney Entity Schema | `ftm_properties` JSONB on contacts stores FollowTheMoney-compatible entity properties for investigative interop |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATIONS
-- ============================================================
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan_tier       TEXT NOT NULL DEFAULT 'free'
                    CHECK (plan_tier IN ('free','starter','professional','enterprise')),
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example:
    -- {
    --   "default_jurisdiction": "ocd-division/country:us",
    --   "timezone": "America/New_York",
    --   "branding": { "logo_url": "...", "primary_color": "#1a56db" },
    --   "features_enabled": ["ai_screening", "bank_feeds", "state_filing"],
    --   "notification_prefs": { "filing_reminders_days": [30, 14, 7, 1] }
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- USERS & ACCESS
-- ============================================================
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT NOT NULL,
    full_name       TEXT NOT NULL,
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example:
    -- {
    --   "phone": "+1-555-0123",
    --   "avatar_url": "...",
    --   "preferences": { "theme": "dark", "locale": "en-US" },
    --   "mfa_enabled": true,
    --   "mfa_methods": ["totp", "sms"]
    -- }
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_organization_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    role            TEXT NOT NULL
                    CHECK (role IN ('owner','treasurer','compliance_officer',
                                    'manager','data_entry','viewer')),
    permissions     JSONB NOT NULL DEFAULT '[]',
    -- permissions example:
    -- ["contributions:read", "contributions:write", "filings:submit",
    --  "contacts:read", "contacts:write", "reports:export"]
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES users(id),
    UNIQUE (user_id, organization_id, role)
);

CREATE INDEX idx_user_org_roles_user ON user_organization_roles(user_id);
CREATE INDEX idx_user_org_roles_org ON user_organization_roles(organization_id);
```

---

## Jurisdictions & Compliance Rules

```sql
-- ============================================================
-- JURISDICTIONS (with JSONB for state-specific rules)
-- ============================================================
CREATE TABLE jurisdictions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ocd_id              TEXT NOT NULL UNIQUE,
    name                TEXT NOT NULL,
    jurisdiction_type   TEXT NOT NULL
                        CHECK (jurisdiction_type IN ('federal','state','county','municipal','district')),
    parent_id           UUID REFERENCES jurisdictions(id),
    country_code        CHAR(2) NOT NULL DEFAULT 'US',
    state_code          CHAR(2),
    -- Flexible jurisdiction-specific rules and metadata
    compliance_rules    JSONB NOT NULL DEFAULT '{}',
    -- compliance_rules example (state-level):
    -- {
    --   "filing_system": "cal_access",
    --   "filing_url": "https://cal-access.sos.ca.gov/",
    --   "api_endpoint": "https://api.sos.ca.gov/...",
    --   "contribution_limits": {
    --     "individual_to_candidate": { "amount": 5500, "period": "per_election" },
    --     "individual_to_pac": { "amount": null, "period": "unlimited" },
    --     "pac_to_candidate": { "amount": 10000, "period": "per_election" }
    --   },
    --   "disclosure_thresholds": {
    --     "itemization_threshold": 100,
    --     "ie_24hour_threshold": 1000,
    --     "ie_48hour_threshold": null
    --   },
    --   "required_fields": ["employer", "occupation", "principal_place_of_business"],
    --   "prohibited_sources": ["foreign_nationals", "corporations", "government_contractors"],
    --   "filing_schedules": [
    --     { "report_type": "semi_annual_1", "due_date_rule": "july_31" },
    --     { "report_type": "semi_annual_2", "due_date_rule": "january_31" },
    --     { "report_type": "pre_election", "due_date_rule": "12_days_before_election" }
    --   ],
    --   "electronic_filing_required_threshold": 25000,
    --   "data_format": "cal_2.01",
    --   "special_rules": [
    --     { "rule": "bundling_disclosure", "threshold": 5000, "description": "..." }
    --   ]
    -- }
    filing_metadata     JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdictions_ocd ON jurisdictions(ocd_id);
CREATE INDEX idx_jurisdictions_parent ON jurisdictions(parent_id);
CREATE INDEX idx_jurisdictions_state ON jurisdictions(state_code);
CREATE INDEX idx_jurisdictions_rules ON jurisdictions USING gin(compliance_rules);
```

---

## Committees & Candidates

```sql
-- ============================================================
-- COMMITTEES
-- ============================================================
CREATE TABLE committees (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    fec_committee_id    TEXT UNIQUE,
    name                TEXT NOT NULL,
    committee_type      TEXT NOT NULL
                        CHECK (committee_type IN ('candidate_authorized','pac','super_pac',
                                                   'party_national','party_state','party_local',
                                                   'jfc','hybrid_pac','leadership_pac',
                                                   'ie_only','527','other')),
    filing_frequency    TEXT NOT NULL DEFAULT 'quarterly',
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    treasurer_name      TEXT NOT NULL,
    treasurer_user_id   UUID REFERENCES users(id),
    -- Core address fields (relational for querying)
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    -- Flexible committee-specific data
    details             JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "designation": "principal_campaign",
    --   "street_1": "123 Main St",
    --   "street_2": "Suite 400",
    --   "custodian_name": "Jane Doe",
    --   "connected_org": { "name": "ACME PAC", "type": "trade_association" },
    --   "state_registrations": [
    --     { "state": "CA", "registration_id": "CA-12345", "registered_date": "2025-06-01" },
    --     { "state": "NY", "registration_id": "NY-67890", "registered_date": "2025-07-15" }
    --   ],
    --   "jfc_participants": [
    --     { "committee_id": "...", "allocation_pct": 50 },
    --     { "committee_id": "...", "allocation_pct": 30 },
    --     { "committee_id": "...", "allocation_pct": 20 }
    --   ],
    --   "bank_info": { "institution": "Chase", "routing_last4": "1234" },
    --   "formation_date": "2025-01-15",
    --   "termination_date": null
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_committees_org ON committees(organization_id);
CREATE INDEX idx_committees_fec ON committees(fec_committee_id);
CREATE INDEX idx_committees_type ON committees(committee_type);
CREATE INDEX idx_committees_details ON committees USING gin(details);

-- ============================================================
-- CANDIDATES
-- ============================================================
CREATE TABLE candidates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    fec_candidate_id    TEXT UNIQUE,
    full_name           TEXT NOT NULL,
    party_affiliation   TEXT,
    office_sought       TEXT,           -- 'President', 'U.S. Senate', 'U.S. House CA-12', etc.
    jurisdiction_id     UUID REFERENCES jurisdictions(id),
    election_cycle      INTEGER,
    -- Flexible candidate data
    details             JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "first_name": "John",
    --   "last_name": "Smith",
    --   "middle_name": "Q",
    --   "suffix": "Jr.",
    --   "incumbent_status": "challenger",
    --   "district": "CA-12",
    --   "address": { "street": "...", "city": "...", "state": "CA", "zip": "90210" },
    --   "authorized_committees": ["cmte-uuid-1", "cmte-uuid-2"],
    --   "state_candidate_ids": {
    --     "CA": "CA-CAND-12345",
    --     "NY": "NY-CAND-67890"
    --   }
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_candidates_org ON candidates(organization_id);
CREATE INDEX idx_candidates_fec ON candidates(fec_candidate_id);
CREATE INDEX idx_candidates_name ON candidates(full_name);
```

---

## Contacts / Donors

```sql
-- ============================================================
-- CONTACTS (donors, vendors, payees)
-- ============================================================
CREATE TABLE contacts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    contact_type        TEXT NOT NULL
                        CHECK (contact_type IN ('individual','corporation','llc','partnership',
                                                 'labor_union','pac','party_committee','tribe',
                                                 'other_organization','candidate_self')),
    -- Core queryable fields (relational)
    display_name        TEXT NOT NULL,       -- Computed on insert: "Last, First" or org name
    first_name          TEXT,
    last_name           TEXT,
    organization_name   TEXT,
    employer            TEXT,
    occupation          TEXT,
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    email               TEXT,
    -- Compliance flags (relational for fast filtering)
    is_prohibited_source BOOLEAN NOT NULL DEFAULT false,
    is_foreign_national  BOOLEAN NOT NULL DEFAULT false,
    -- Donor metrics (denormalized for dashboard queries)
    lifetime_total       NUMERIC(14,2) NOT NULL DEFAULT 0,
    first_contribution_date DATE,
    last_contribution_date  DATE,
    contribution_count   INTEGER NOT NULL DEFAULT 0,
    donor_score          INTEGER CHECK (donor_score BETWEEN 0 AND 100),
    -- Flexible contact data
    extended_data        JSONB NOT NULL DEFAULT '{}',
    -- extended_data example:
    -- {
    --   "middle_name": "J",
    --   "prefix": "Dr.",
    --   "suffix": "III",
    --   "phone": "+1-555-0199",
    --   "street_1": "456 Oak Ave",
    --   "street_2": "Apt 2B",
    --   "country_code": "US",
    --   "prohibition_reason": null,
    --   "vetting_results": {
    --     "last_vetted": "2026-04-15T10:30:00Z",
    --     "source": "ai_screening",
    --     "risk_flags": [],
    --     "foreign_connection_check": "clear"
    --   },
    --   "giving_patterns": {
    --     "preferred_amount": 250,
    --     "preferred_method": "credit_card",
    --     "avg_days_between_gifts": 45,
    --     "seasonal_preference": "Q4"
    --   },
    --   "privacy": {
    --     "gdpr_consent": true,
    --     "consent_date": "2026-01-10",
    --     "data_processing_basis": "legitimate_interest",
    --     "do_not_solicit": false
    --   },
    --   "ftm_properties": {
    --     "schema": "Person",
    --     "name": "Dr. John J Smith III",
    --     "country": "us",
    --     "topics": ["pol.finance.donor"]
    --   },
    --   "tags": ["major_donor", "event_attendee", "volunteer"]
    -- }
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contacts_org ON contacts(organization_id);
CREATE INDEX idx_contacts_name ON contacts(last_name, first_name);
CREATE INDEX idx_contacts_display ON contacts(display_name);
CREATE INDEX idx_contacts_org_name ON contacts(organization_name);
CREATE INDEX idx_contacts_email ON contacts(email);
CREATE INDEX idx_contacts_zip ON contacts(zip_code);
CREATE INDEX idx_contacts_prohibited ON contacts(is_prohibited_source) WHERE is_prohibited_source;
CREATE INDEX idx_contacts_extended ON contacts USING gin(extended_data);
```

---

## Financial Transactions

```sql
-- ============================================================
-- CONTRIBUTIONS (Schedule A - Receipts)
-- ============================================================
CREATE TABLE contributions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    -- Core relational fields (heavily queried/filtered/aggregated)
    transaction_type    TEXT NOT NULL
                        CHECK (transaction_type IN ('individual','pac','party','candidate_self',
                                                     'earmarked','jfc_memo','refund','redesignation',
                                                     'in_kind','loan_repayment','other')),
    amount              NUMERIC(12,2) NOT NULL,
    transaction_date    DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'pending'
                        CHECK (status IN ('pending','verified','flagged','returned','void')),
    -- Aggregate tracking (denormalized for real-time limit checks)
    aggregate_ytd       NUMERIC(12,2),
    aggregate_cycle     NUMERIC(12,2),
    limit_status        TEXT NOT NULL DEFAULT 'within_limit'
                        CHECK (limit_status IN ('within_limit','approaching_limit',
                                                 'at_limit','over_limit','exempt')),
    is_itemized         BOOLEAN NOT NULL DEFAULT true,
    entered_by          UUID NOT NULL REFERENCES users(id),
    -- Flexible transaction data (schedule-specific, payment details, memos)
    transaction_data    JSONB NOT NULL DEFAULT '{}',
    -- transaction_data example:
    -- {
    --   "fec_sub_id": "...",
    --   "fec_file_num": "...",
    --   "fec_transaction_id": "CONTRIB-2026-00123",
    --   "receipt_type": "monetary",
    --   "currency_code": "USD",
    --   "memo_text": "Earmarked for Smith for Congress",
    --   "memo_code": "X",
    --   "payment_method": "credit_card",
    --   "payment_processor_ref": "ch_3MqBKj2eZvKYlo2C01mSGA",
    --   "bank_deposit_date": "2026-03-16",
    --   "election_id": "...",
    --   "election_type": "primary",
    --   "conduit": {
    --     "name": "ActBlue",
    --     "committee_id": "C00401224"
    --   },
    --   "jfc": {
    --     "is_jfc_transfer": true,
    --     "source_committee_id": "...",
    --     "allocation": { "committee_a": 50, "committee_b": 30, "committee_c": 20 }
    --   },
    --   "in_kind_description": null,
    --   "verified_by": "user-uuid",
    --   "verified_at": "2026-03-16T14:30:00Z",
    --   "flag_reasons": [],
    --   "state_specific": {
    --     "CA": { "cal_access_form_type": "460", "schedule": "A" },
    --     "NY": { "cf_form": "CF-01", "doing_business_flag": false }
    --   }
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contributions_org ON contributions(organization_id);
CREATE INDEX idx_contributions_committee ON contributions(committee_id);
CREATE INDEX idx_contributions_contact ON contributions(contact_id);
CREATE INDEX idx_contributions_date ON contributions(transaction_date);
CREATE INDEX idx_contributions_status ON contributions(status);
CREATE INDEX idx_contributions_type ON contributions(transaction_type);
CREATE INDEX idx_contributions_limit ON contributions(limit_status);
CREATE INDEX idx_contributions_data ON contributions USING gin(transaction_data);

-- ============================================================
-- DISBURSEMENTS (Schedule B - Expenditures)
-- ============================================================
CREATE TABLE disbursements (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    payee_contact_id    UUID REFERENCES contacts(id),
    -- Core relational fields
    disbursement_type   TEXT NOT NULL
                        CHECK (disbursement_type IN ('operating','contribution_to_candidate',
                                                      'contribution_to_committee','independent_expenditure',
                                                      'coordinated_expenditure','loan','loan_repayment',
                                                      'refund','fundraising','other')),
    purpose_description TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_date    DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'pending'
                        CHECK (status IN ('pending','approved','paid','void')),
    entered_by          UUID NOT NULL REFERENCES users(id),
    -- Flexible disbursement data
    transaction_data    JSONB NOT NULL DEFAULT '{}',
    -- transaction_data example:
    -- {
    --   "fec_transaction_id": "DISB-2026-00456",
    --   "payment_method": "check",
    --   "check_number": "10234",
    --   "election_id": "...",
    --   "memo_text": "...",
    --   "approved_by": "user-uuid",
    --   "approved_at": "2026-03-20T09:00:00Z",
    --   "ie_details": {
    --     "candidate_id": "...",
    --     "support_oppose": "support",
    --     "communication_date": "2026-10-01",
    --     "communication_type": "television_ad"
    --   },
    --   "beneficiary_committee_id": "C00789012",
    --   "state_specific": {}
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_disbursements_org ON disbursements(organization_id);
CREATE INDEX idx_disbursements_committee ON disbursements(committee_id);
CREATE INDEX idx_disbursements_date ON disbursements(transaction_date);
CREATE INDEX idx_disbursements_status ON disbursements(status);
CREATE INDEX idx_disbursements_data ON disbursements USING gin(transaction_data);

-- ============================================================
-- LOANS & DEBTS (combined with JSONB for less-frequent data)
-- ============================================================
CREATE TABLE financial_obligations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    obligation_type     TEXT NOT NULL
                        CHECK (obligation_type IN ('loan_received','loan_made',
                                                    'debt_owed_by','debt_owed_to')),
    counterparty_contact_id UUID REFERENCES contacts(id),
    original_amount     NUMERIC(12,2) NOT NULL,
    outstanding_balance NUMERIC(12,2) NOT NULL,
    incurred_date       DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active','repaid','forgiven','defaulted',
                                           'settled','written_off')),
    -- Flexible obligation-specific data
    details             JSONB NOT NULL DEFAULT '{}',
    -- details example (loan):
    -- {
    --   "interest_rate": 3.5,
    --   "due_date": "2027-01-15",
    --   "is_secured": true,
    --   "collateral_desc": "Personal residence",
    --   "is_candidate_loan": true,
    --   "personal_funds": true,
    --   "guarantors": [
    --     { "contact_id": "...", "guaranteed_amount": 50000 }
    --   ],
    --   "payment_schedule": [
    --     { "date": "2026-07-01", "amount": 5000, "paid": true },
    --     { "date": "2026-10-01", "amount": 5000, "paid": false }
    --   ]
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_obligations_org ON financial_obligations(organization_id);
CREATE INDEX idx_obligations_committee ON financial_obligations(committee_id);
CREATE INDEX idx_obligations_status ON financial_obligations(status);
```

---

## FEC Filings

```sql
-- ============================================================
-- FILINGS
-- ============================================================
CREATE TABLE filings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    -- Core relational fields
    fec_file_number     TEXT UNIQUE,
    form_type           TEXT NOT NULL,
    report_type         TEXT NOT NULL,
    election_cycle      INTEGER NOT NULL,
    coverage_start_date DATE NOT NULL,
    coverage_end_date   DATE NOT NULL,
    -- Summary financials (relational for dashboard queries)
    total_receipts          NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_disbursements     NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_start      NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_end        NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_debt              NUMERIC(14,2) NOT NULL DEFAULT 0,
    -- Workflow
    status              TEXT NOT NULL DEFAULT 'draft'
                        CHECK (status IN ('draft','in_review','approved','submitted',
                                           'accepted','rejected','amended')),
    due_date            DATE,
    error_count         INTEGER NOT NULL DEFAULT 0,
    warning_count       INTEGER NOT NULL DEFAULT 0,
    -- Flexible filing data (amendment chains, validation, state-specific)
    filing_data         JSONB NOT NULL DEFAULT '{}',
    -- filing_data example:
    -- {
    --   "is_amendment": false,
    --   "amends_filing_id": null,
    --   "amendment_number": 0,
    --   "prepared_by": "user-uuid",
    --   "reviewed_by": "user-uuid",
    --   "approved_by": "user-uuid",
    --   "submitted_at": "2026-04-15T16:00:00Z",
    --   "fec_accepted_at": "2026-04-15T16:05:00Z",
    --   "summary_lines": {
    --     "11a_individual_itemized": 125000.00,
    --     "11a_individual_unitemized": 15000.00,
    --     "11b_political_party": 5000.00,
    --     "11c_other_committees": 35000.00,
    --     "11d_candidate": 0,
    --     "17_operating_expenditures": 85000.00
    --   },
    --   "validation_issues": [
    --     { "severity": "warning", "code": "MISSING_EMPLOYER", "message": "...", "field": "..." }
    --   ],
    --   "state_filings": {
    --     "CA": { "cal_access_filing_id": "...", "form": "460", "status": "submitted" },
    --     "NY": { "ny_filing_id": "...", "form": "CF-01", "status": "draft" }
    --   }
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_filings_org ON filings(organization_id);
CREATE INDEX idx_filings_committee ON filings(committee_id);
CREATE INDEX idx_filings_status ON filings(status);
CREATE INDEX idx_filings_cycle ON filings(election_cycle);
CREATE INDEX idx_filings_due ON filings(due_date);
CREATE INDEX idx_filings_data ON filings USING gin(filing_data);

-- ============================================================
-- FILING LINE ITEMS (links transactions to specific filing schedules)
-- ============================================================
CREATE TABLE filing_line_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    filing_id       UUID NOT NULL REFERENCES filings(id) ON DELETE CASCADE,
    schedule        TEXT NOT NULL,
    line_number     TEXT NOT NULL,
    contribution_id UUID REFERENCES contributions(id),
    disbursement_id UUID REFERENCES disbursements(id),
    obligation_id   UUID REFERENCES financial_obligations(id),
    amount          NUMERIC(12,2) NOT NULL,
    line_data       JSONB NOT NULL DEFAULT '{}',
    -- line_data stores schedule-specific field values that vary by form type
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_filing_items_filing ON filing_line_items(filing_id);
```

---

## Compliance & Scheduling

```sql
-- ============================================================
-- COMPLIANCE OBLIGATIONS (filing deadlines and requirements)
-- ============================================================
CREATE TABLE compliance_obligations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    obligation_type     TEXT NOT NULL
                        CHECK (obligation_type IN ('filing','registration','renewal',
                                                    'amendment','termination','other')),
    due_date            DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'upcoming'
                        CHECK (status IN ('upcoming','in_progress','completed','overdue','waived')),
    filing_id           UUID REFERENCES filings(id),
    details             JSONB NOT NULL DEFAULT '{}',
    -- details example:
    -- {
    --   "form_type": "F3",
    --   "report_type": "quarterly_q1",
    --   "election_id": "...",
    --   "auto_generated": true,
    --   "reminder_sent": true,
    --   "notes": "Pre-primary report due 12 days before CA primary"
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_obligations_committee ON compliance_obligations(committee_id);
CREATE INDEX idx_obligations_due ON compliance_obligations(due_date);
CREATE INDEX idx_obligations_status ON compliance_obligations(status);
```

---

## Recurring Donations & Banking

```sql
-- ============================================================
-- RECURRING DONATIONS
-- ============================================================
CREATE TABLE recurring_donations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    amount              NUMERIC(12,2) NOT NULL,
    frequency           TEXT NOT NULL
                        CHECK (frequency IN ('weekly','biweekly','monthly','quarterly','annual')),
    status              TEXT NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active','paused','cancelled','failed','completed')),
    start_date          DATE NOT NULL,
    next_charge_date    DATE,
    total_collected     NUMERIC(14,2) NOT NULL DEFAULT 0,
    charge_count        INTEGER NOT NULL DEFAULT 0,
    subscription_data   JSONB NOT NULL DEFAULT '{}',
    -- subscription_data example:
    -- {
    --   "payment_method": "credit_card",
    --   "processor_subscription_id": "sub_1MowQV...",
    --   "end_date": null,
    --   "failure_count": 0,
    --   "last_failure_reason": null
    -- }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recurring_org ON recurring_donations(organization_id);
CREATE INDEX idx_recurring_status ON recurring_donations(status, next_charge_date);

-- ============================================================
-- BANK ACCOUNTS & TRANSACTIONS
-- ============================================================
CREATE TABLE bank_accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    committee_id    UUID NOT NULL REFERENCES committees(id),
    account_name    TEXT NOT NULL,
    institution_name TEXT NOT NULL,
    last_four_digits CHAR(4),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    status          TEXT NOT NULL DEFAULT 'active',
    connection_data JSONB NOT NULL DEFAULT '{}',
    -- connection_data: { "plaid_access_token": "...", "plaid_item_id": "...", "last_sync": "..." }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE bank_transactions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bank_account_id     UUID NOT NULL REFERENCES bank_accounts(id),
    external_id         TEXT,
    transaction_date    DATE NOT NULL,
    description         TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_type    TEXT NOT NULL CHECK (transaction_type IN ('credit','debit')),
    is_reconciled       BOOLEAN NOT NULL DEFAULT false,
    contribution_id     UUID REFERENCES contributions(id),
    disbursement_id     UUID REFERENCES disbursements(id),
    match_data          JSONB NOT NULL DEFAULT '{}',
    -- match_data: { "confidence": 0.95, "matched_by": "auto", "match_reasons": ["amount", "date"] }
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bank_txn_account ON bank_transactions(bank_account_id);
CREATE INDEX idx_bank_txn_reconciled ON bank_transactions(is_reconciled);
```

---

## Audit Trail

```sql
-- ============================================================
-- AUDIT LOG
-- ============================================================
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL,
    user_id         UUID REFERENCES users(id),
    action          TEXT NOT NULL,
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    changes         JSONB NOT NULL DEFAULT '{}',
    -- changes example:
    -- {
    --   "old": { "status": "pending", "amount": 1000 },
    --   "new": { "status": "verified", "amount": 1000 },
    --   "ip_address": "192.168.1.1",
    --   "user_agent": "Mozilla/5.0..."
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
CREATE INDEX idx_audit_date ON audit_log(created_at);

-- Create monthly partitions
-- CREATE TABLE audit_log_2026_01 PARTITION OF audit_log
--     FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

---

## Example: JSONB Queries

```sql
-- Find all contacts tagged as "major_donor"
SELECT * FROM contacts
WHERE organization_id = '...'
  AND extended_data @> '{"tags": ["major_donor"]}';

-- Find all contributions with JFC transfers
SELECT c.*, c.transaction_data->'jfc' AS jfc_details
FROM contributions c
WHERE c.organization_id = '...'
  AND c.transaction_data @> '{"jfc": {"is_jfc_transfer": true}}';

-- Find jurisdictions that require employer/occupation disclosure
SELECT j.name, j.ocd_id
FROM jurisdictions j
WHERE j.compliance_rules @> '{"required_fields": ["employer"]}';

-- Find all filings with California state filing data
SELECT f.*, f.filing_data->'state_filings'->'CA' AS ca_filing
FROM filings f
WHERE f.organization_id = '...'
  AND f.filing_data ? 'state_filings'
  AND f.filing_data->'state_filings' ? 'CA';

-- Aggregate contributions by payment method (stored in JSONB)
SELECT
    c.transaction_data->>'payment_method' AS payment_method,
    COUNT(*) AS count,
    SUM(c.amount) AS total
FROM contributions c
WHERE c.organization_id = '...'
  AND c.transaction_date >= '2026-01-01'
GROUP BY c.transaction_data->>'payment_method';
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organizations, users, user_organization_roles |
| Jurisdictions & Rules | 1 | jurisdictions (compliance rules in JSONB) |
| Committees & Candidates | 2 | committees, candidates |
| Contacts / Donors | 1 | contacts |
| Financial Transactions | 3 | contributions, disbursements, financial_obligations |
| FEC Filing | 2 | filings, filing_line_items |
| Compliance | 1 | compliance_obligations |
| Recurring & Banking | 3 | recurring_donations, bank_accounts, bank_transactions |
| Audit | 1 | audit_log |
| **Total** | **17** | Fewer tables than normalized; JSONB absorbs variable fields |

---

## Key Design Decisions

1. **JSONB columns have explicit, documented example values.** Every JSONB column includes a commented example showing the expected structure. This compensates for the lack of DDL-level enforcement with developer-facing documentation.

2. **Core query dimensions are always relational columns.** Fields used in WHERE clauses, GROUP BY, ORDER BY, or JOIN conditions (amount, date, status, committee_id, contact_id, limit_status) are never buried in JSONB. Only supplementary, variable, or jurisdiction-specific data goes in JSONB.

3. **GIN indexes on all JSONB columns** enable containment queries (`@>`) at production scale. The trade-off is slightly slower writes and larger index storage.

4. **Jurisdiction compliance rules are JSONB, not a separate rules table.** This is a deliberate choice: each state's rules structure is different enough that a relational rules table would either be too generic (key-value) or require per-state columns. JSONB lets each jurisdiction define its own rules shape.

5. **Loans and debts are combined into a single `financial_obligations` table** with `obligation_type` discriminator and JSONB for type-specific details (guarantors, payment schedules, collateral). This reduces table count without sacrificing expressiveness.

6. **State-specific filing data is nested in `filing_data.state_filings`** rather than separate state-filing tables. When a committee files in CA and NY simultaneously, both states' data lives on the same filing record, queryable via JSONB path operators.

7. **Contact `extended_data` includes a `ftm_properties` key** compatible with the FollowTheMoney entity schema, enabling export to investigative platforms (Aleph/OCCRP) without transformation.

8. **Contribution `transaction_data` includes a `state_specific` key** that stores per-state form field values. When generating a California CAL-ACCESS filing, the application reads `transaction_data.state_specific.CA`; for a New York filing, it reads `.NY`. New states are supported without schema changes.

9. **Audit log uses JSONB `changes` column** instead of separate `old_values`/`new_values` columns, keeping the schema simpler while still capturing the full diff.

10. **The total table count (17) matches the event-sourced model** but for different reasons: event-sourcing reduces tables by collapsing writes into an event store; the hybrid model reduces tables by collapsing variable fields into JSONB. The development velocity trade-off favours JSONB for MVP speed.
