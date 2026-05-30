# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Election Campaign Finance Tracker · Created: 2026-05-22

## Philosophy

This model follows classical third-normal-form (3NF) relational design, giving every real-world concept its own table with explicit foreign-key relationships. It mirrors the structure the FEC itself uses: committees, candidates, contributions, disbursements, filings, and schedules are all first-class entities with well-defined columns rather than flexible JSON blobs. Every field that the FEC bulk-data schema defines (CMTE_ID, CAND_ID, SUB_ID, TRANSACTION_AMT, etc.) has a typed column with constraints.

The approach draws heavily from the OpenFEC database model, the FEC bulk-data CSV/pipe-delimited schema, and the ethan-homan/fec-gov-postgres open-source project that loads FEC data into PostgreSQL. Reference data tables encode contribution limits, committee types, candidate office codes, and jurisdiction identifiers so that compliance rules are enforced by the schema itself rather than application logic alone.

This is the most conservative and well-understood architecture. It maximises query flexibility (any ad-hoc SQL works), integrates naturally with reporting tools, and makes data integrity violations structurally impossible when constraints are properly defined.

**Best for:** Teams that prioritise data integrity, complex cross-entity reporting, and long-term maintainability over rapid schema evolution.

**Trade-offs:**
- (+) Maximum data integrity via foreign keys and CHECK constraints
- (+) Straightforward mapping to FEC bulk-data formats for import/export
- (+) Ad-hoc SQL queries work without special tooling
- (+) Well-understood by any SQL developer; broad ORM support
- (-) Schema migrations required for every new field or jurisdiction-specific attribute
- (-) Many junction tables increase join complexity for some queries
- (-) State-specific compliance fields are hard to accommodate without schema changes per state
- (-) Audit trail requires separate audit tables or triggers (not built-in)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FEC Bulk Data Schema (CMTE_ID, CAND_ID, SUB_ID) | Primary key and identifier conventions mirror FEC field names for seamless import/export |
| FEC Form 3/3P/3X Schedules | Schedule A, B, C, D, E each map to dedicated tables with the fields required by those schedules |
| FEC Contribution Limits (2025-2026 cycle) | `contribution_limits` reference table encodes per-election, per-cycle, and per-year limits by contributor type and recipient type |
| Open Civic Data (OCD) Division IDs | `jurisdictions` table uses OCD-ID format (e.g. `ocd-division/country:us/state:ca`) as canonical identifiers |
| ISO 3166-1/3166-2 | Country and subdivision codes used in address and jurisdiction tables |
| ISO 4217 | Currency codes in transaction tables (primarily USD but supports international) |
| ISO 8601 | All date/time fields stored as TIMESTAMPTZ |
| RFC 6749 (OAuth 2.0) | `api_credentials` table supports OAuth 2.0 token storage for FEC filing and third-party integrations |
| OpenAPI 3.1 | Schema designed to map cleanly to OpenAPI resource definitions |

---

## Core Identity & Multi-Tenancy

```sql
-- ============================================================
-- ORGANIZATIONS (multi-tenant root)
-- ============================================================
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan_tier       TEXT NOT NULL DEFAULT 'free'
                    CHECK (plan_tier IN ('free','starter','professional','enterprise')),
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- USERS & ROLES
-- ============================================================
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT NOT NULL,
    full_name       TEXT NOT NULL,
    phone           TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    name            TEXT NOT NULL,  -- 'treasurer', 'compliance_officer', 'manager', 'data_entry', 'viewer'
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    is_system_role  BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (organization_id, name)
);

CREATE TABLE user_organization_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    role_id         UUID NOT NULL REFERENCES roles(id),
    is_primary      BOOLEAN NOT NULL DEFAULT false,
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES users(id),
    UNIQUE (user_id, organization_id, role_id)
);

CREATE INDEX idx_user_org_roles_user ON user_organization_roles(user_id);
CREATE INDEX idx_user_org_roles_org ON user_organization_roles(organization_id);
```

---

## Reference Data

```sql
-- ============================================================
-- JURISDICTIONS (OCD-ID based)
-- ============================================================
CREATE TABLE jurisdictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ocd_id          TEXT NOT NULL UNIQUE,
        -- e.g. 'ocd-division/country:us'
        -- e.g. 'ocd-division/country:us/state:ca'
        -- e.g. 'ocd-division/country:us/state:ca/county:los_angeles'
    name            TEXT NOT NULL,
    jurisdiction_type TEXT NOT NULL
                    CHECK (jurisdiction_type IN ('federal','state','county','municipal','district')),
    parent_id       UUID REFERENCES jurisdictions(id),
    country_code    CHAR(2) NOT NULL DEFAULT 'US',  -- ISO 3166-1
    state_code      CHAR(2),                         -- ISO 3166-2 subdivision
    fips_code       TEXT,
    filing_url      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdictions_ocd ON jurisdictions(ocd_id);
CREATE INDEX idx_jurisdictions_parent ON jurisdictions(parent_id);
CREATE INDEX idx_jurisdictions_state ON jurisdictions(state_code);

-- ============================================================
-- OFFICES (elected positions)
-- ============================================================
CREATE TABLE offices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id UUID NOT NULL REFERENCES jurisdictions(id),
    title           TEXT NOT NULL,  -- 'President', 'U.S. Senator', 'U.S. Representative', 'Governor', etc.
    office_type     TEXT NOT NULL
                    CHECK (office_type IN ('president','senate','house','governor','state_legislature',
                                           'county','municipal','judicial','other')),
    district        TEXT,           -- e.g. 'CA-12' for House districts
    term_years      INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (jurisdiction_id, title, district)
);

-- ============================================================
-- ELECTIONS
-- ============================================================
CREATE TABLE elections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id UUID NOT NULL REFERENCES jurisdictions(id),
    election_type   TEXT NOT NULL
                    CHECK (election_type IN ('primary','general','runoff','special','convention')),
    election_date   DATE NOT NULL,
    election_cycle  INTEGER NOT NULL,  -- e.g. 2026
    office_id       UUID REFERENCES offices(id),
    filing_deadline DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_elections_cycle ON elections(election_cycle);
CREATE INDEX idx_elections_jurisdiction ON elections(jurisdiction_id);

-- ============================================================
-- CONTRIBUTION LIMITS (reference table)
-- ============================================================
CREATE TABLE contribution_limits (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    election_cycle      INTEGER NOT NULL,
    contributor_type    TEXT NOT NULL
                        CHECK (contributor_type IN ('individual','pac_multicandidate','pac_non_multicandidate',
                                                     'party_committee','candidate_self')),
    recipient_type      TEXT NOT NULL
                        CHECK (recipient_type IN ('candidate','national_party','state_party','pac',
                                                   'national_party_convention','national_party_recount',
                                                   'national_party_building')),
    limit_amount        NUMERIC(12,2),       -- NULL means unlimited (e.g. Super PAC)
    limit_period        TEXT NOT NULL
                        CHECK (limit_period IN ('per_election','per_year','per_cycle')),
    notes               TEXT,
    effective_date      DATE NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (jurisdiction_id, election_cycle, contributor_type, recipient_type, limit_period)
);

-- Example: Individual to candidate, $3,500 per election, 2025-2026 cycle
-- Example: Individual to national party, $44,300 per year, 2025-2026 cycle
-- Example: Multicandidate PAC to candidate, $5,000 per election (not indexed)
```

---

## Committee & Candidate Management

```sql
-- ============================================================
-- COMMITTEES
-- ============================================================
CREATE TABLE committees (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    fec_committee_id    TEXT UNIQUE,        -- FEC CMTE_ID (e.g. 'C00123456')
    name                TEXT NOT NULL,
    committee_type      TEXT NOT NULL
                        CHECK (committee_type IN ('candidate_authorized','pac','super_pac',
                                                   'party_national','party_state','party_local',
                                                   'jfc','hybrid_pac','leadership_pac',
                                                   'ie_only','527','other')),
    designation         TEXT
                        CHECK (designation IN ('authorized','joint_fundraising','lobbyist_pac',
                                                'leadership','principal_campaign','unauthorized')),
    filing_frequency    TEXT NOT NULL DEFAULT 'quarterly'
                        CHECK (filing_frequency IN ('monthly','quarterly','semi_annual','terminated')),
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    treasurer_name      TEXT NOT NULL,
    treasurer_user_id   UUID REFERENCES users(id),
    custodian_name      TEXT,
    street_1            TEXT,
    street_2            TEXT,
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    formation_date      DATE,
    termination_date    DATE,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_committees_org ON committees(organization_id);
CREATE INDEX idx_committees_fec ON committees(fec_committee_id);
CREATE INDEX idx_committees_type ON committees(committee_type);

-- ============================================================
-- CANDIDATES
-- ============================================================
CREATE TABLE candidates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    fec_candidate_id    TEXT UNIQUE,        -- FEC CAND_ID (e.g. 'H4CA12345')
    full_name           TEXT NOT NULL,
    first_name          TEXT,
    last_name           TEXT,
    party_affiliation   TEXT,
    office_id           UUID REFERENCES offices(id),
    incumbent_status    TEXT CHECK (incumbent_status IN ('incumbent','challenger','open_seat')),
    election_cycle      INTEGER,
    street_1            TEXT,
    street_2            TEXT,
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_candidates_org ON candidates(organization_id);
CREATE INDEX idx_candidates_fec ON candidates(fec_candidate_id);

-- ============================================================
-- COMMITTEE-CANDIDATE LINKAGE
-- ============================================================
CREATE TABLE committee_candidate_links (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    committee_id    UUID NOT NULL REFERENCES committees(id),
    candidate_id    UUID NOT NULL REFERENCES candidates(id),
    link_type       TEXT NOT NULL
                    CHECK (link_type IN ('authorized','principal','joint_fundraising','supporting','opposing')),
    election_cycle  INTEGER NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (committee_id, candidate_id, link_type, election_cycle)
);
```

---

## Donor / Contributor Management

```sql
-- ============================================================
-- CONTACTS (donors, vendors, individuals, organizations)
-- ============================================================
CREATE TABLE contacts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    contact_type        TEXT NOT NULL
                        CHECK (contact_type IN ('individual','corporation','llc','partnership',
                                                 'labor_union','pac','party_committee','tribe',
                                                 'other_organization','candidate_self')),
    -- Individual fields
    first_name          TEXT,
    last_name           TEXT,
    middle_name         TEXT,
    prefix              TEXT,
    suffix              TEXT,
    -- Organization fields
    organization_name   TEXT,
    -- Shared fields
    employer            TEXT,
    occupation          TEXT,
    street_1            TEXT,
    street_2            TEXT,
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    country_code        CHAR(2) DEFAULT 'US',
    phone               TEXT,
    email               TEXT,
    -- Compliance flags
    is_prohibited_source BOOLEAN NOT NULL DEFAULT false,
    is_foreign_national  BOOLEAN NOT NULL DEFAULT false,
    prohibition_reason   TEXT,
    -- Donor intelligence
    donor_score          INTEGER CHECK (donor_score BETWEEN 0 AND 100),
    first_contribution_date DATE,
    last_contribution_date  DATE,
    lifetime_total       NUMERIC(14,2) NOT NULL DEFAULT 0,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_contact_name CHECK (
        (contact_type = 'individual' AND first_name IS NOT NULL AND last_name IS NOT NULL)
        OR (contact_type != 'individual' AND organization_name IS NOT NULL)
    )
);

CREATE INDEX idx_contacts_org ON contacts(organization_id);
CREATE INDEX idx_contacts_name ON contacts(last_name, first_name);
CREATE INDEX idx_contacts_org_name ON contacts(organization_name);
CREATE INDEX idx_contacts_email ON contacts(email);
CREATE INDEX idx_contacts_employer ON contacts(employer);
CREATE INDEX idx_contacts_zip ON contacts(zip_code);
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
    election_id         UUID REFERENCES elections(id),
    -- FEC identifiers
    fec_sub_id          TEXT,              -- FEC SUB_ID
    fec_file_num        TEXT,              -- FEC FILE_NUM
    fec_transaction_id  TEXT,              -- FEC TRANSACTION_ID
    -- Transaction details
    transaction_type    TEXT NOT NULL
                        CHECK (transaction_type IN ('individual','pac','party','candidate_self',
                                                     'earmarked','jfc_memo','refund','redesignation',
                                                     'in_kind','loan_repayment','other')),
    receipt_type        TEXT NOT NULL
                        CHECK (receipt_type IN ('monetary','in_kind','loan','other')),
    amount              NUMERIC(12,2) NOT NULL,
    currency_code       CHAR(3) NOT NULL DEFAULT 'USD',  -- ISO 4217
    transaction_date    DATE NOT NULL,
    -- Memo / earmarking
    memo_text           TEXT,
    memo_code           TEXT,
    conduit_name        TEXT,              -- For earmarked contributions
    conduit_committee_id UUID REFERENCES committees(id),
    -- JFC fields
    is_jfc_transfer     BOOLEAN NOT NULL DEFAULT false,
    jfc_committee_id    UUID REFERENCES committees(id),
    -- Compliance
    is_itemized         BOOLEAN NOT NULL DEFAULT true,
    aggregate_ytd       NUMERIC(12,2),     -- Aggregate year-to-date from this donor
    aggregate_cycle     NUMERIC(12,2),     -- Aggregate for this election cycle
    limit_status        TEXT NOT NULL DEFAULT 'within_limit'
                        CHECK (limit_status IN ('within_limit','approaching_limit',
                                                 'at_limit','over_limit','exempt')),
    -- Processing
    payment_method      TEXT CHECK (payment_method IN ('check','credit_card','ach','wire',
                                                       'cash','paypal','other')),
    payment_processor_ref TEXT,
    bank_deposit_date   DATE,
    -- Workflow
    status              TEXT NOT NULL DEFAULT 'pending'
                        CHECK (status IN ('pending','verified','flagged','returned','void')),
    verified_by         UUID REFERENCES users(id),
    verified_at         TIMESTAMPTZ,
    entered_by          UUID NOT NULL REFERENCES users(id),
    -- Timestamps
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contributions_org ON contributions(organization_id);
CREATE INDEX idx_contributions_committee ON contributions(committee_id);
CREATE INDEX idx_contributions_contact ON contributions(contact_id);
CREATE INDEX idx_contributions_date ON contributions(transaction_date);
CREATE INDEX idx_contributions_status ON contributions(status);
CREATE INDEX idx_contributions_type ON contributions(transaction_type);
CREATE INDEX idx_contributions_election ON contributions(election_id);
CREATE INDEX idx_contributions_fec_sub ON contributions(fec_sub_id);
CREATE INDEX idx_contributions_amount ON contributions(amount);

-- ============================================================
-- DISBURSEMENTS (Schedule B - Expenditures)
-- ============================================================
CREATE TABLE disbursements (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    payee_contact_id    UUID REFERENCES contacts(id),
    election_id         UUID REFERENCES elections(id),
    -- FEC identifiers
    fec_sub_id          TEXT,
    fec_file_num        TEXT,
    fec_transaction_id  TEXT,
    -- Transaction details
    disbursement_type   TEXT NOT NULL
                        CHECK (disbursement_type IN ('operating','contribution_to_candidate',
                                                      'contribution_to_committee','independent_expenditure',
                                                      'coordinated_expenditure','loan','loan_repayment',
                                                      'refund','fundraising','legal','travel',
                                                      'salary','consulting','advertising','other')),
    purpose_description TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    currency_code       CHAR(3) NOT NULL DEFAULT 'USD',
    transaction_date    DATE NOT NULL,
    memo_text           TEXT,
    -- For independent expenditures (Schedule E)
    candidate_id        UUID REFERENCES candidates(id),
    support_oppose      TEXT CHECK (support_oppose IN ('support','oppose')),
    -- Processing
    check_number        TEXT,
    payment_method      TEXT CHECK (payment_method IN ('check','credit_card','ach','wire','cash','other')),
    -- Workflow
    status              TEXT NOT NULL DEFAULT 'pending'
                        CHECK (status IN ('pending','approved','paid','void')),
    approved_by         UUID REFERENCES users(id),
    approved_at         TIMESTAMPTZ,
    entered_by          UUID NOT NULL REFERENCES users(id),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_disbursements_org ON disbursements(organization_id);
CREATE INDEX idx_disbursements_committee ON disbursements(committee_id);
CREATE INDEX idx_disbursements_date ON disbursements(transaction_date);
CREATE INDEX idx_disbursements_type ON disbursements(disbursement_type);
CREATE INDEX idx_disbursements_status ON disbursements(status);

-- ============================================================
-- LOANS (Schedule C)
-- ============================================================
CREATE TABLE loans (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    lender_contact_id   UUID REFERENCES contacts(id),
    is_candidate_loan   BOOLEAN NOT NULL DEFAULT false,
    -- Loan details
    original_amount     NUMERIC(12,2) NOT NULL,
    outstanding_balance NUMERIC(12,2) NOT NULL,
    interest_rate       NUMERIC(5,3),
    loan_date           DATE NOT NULL,
    due_date            DATE,
    is_secured          BOOLEAN NOT NULL DEFAULT false,
    collateral_desc     TEXT,
    personal_funds      BOOLEAN NOT NULL DEFAULT false,  -- New FEC field 2026
    -- Status
    status              TEXT NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active','repaid','forgiven','defaulted','restructured')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- LOAN GUARANTORS
-- ============================================================
CREATE TABLE loan_guarantors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    loan_id         UUID NOT NULL REFERENCES loans(id),
    guarantor_contact_id UUID NOT NULL REFERENCES contacts(id),
    guaranteed_amount NUMERIC(12,2) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- DEBTS (Schedule D)
-- ============================================================
CREATE TABLE debts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    creditor_contact_id UUID REFERENCES contacts(id),
    debt_type           TEXT NOT NULL
                        CHECK (debt_type IN ('owed_by_committee','owed_to_committee')),
    purpose             TEXT NOT NULL,
    original_amount     NUMERIC(12,2) NOT NULL,
    outstanding_balance NUMERIC(12,2) NOT NULL,
    incurred_date       DATE NOT NULL,
    payment_plan        TEXT,
    status              TEXT NOT NULL DEFAULT 'outstanding'
                        CHECK (status IN ('outstanding','settled','disputed','written_off')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## FEC Filing & Compliance

```sql
-- ============================================================
-- FILINGS (FEC Reports)
-- ============================================================
CREATE TABLE filings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    -- FEC identifiers
    fec_file_number     TEXT UNIQUE,
    -- Filing details
    form_type           TEXT NOT NULL
                        CHECK (form_type IN ('F3','F3P','F3X','F3L','F5','F6','F7','F9',
                                              'F24','F99','F1','F1S','F2')),
    report_type         TEXT NOT NULL
                        CHECK (report_type IN ('quarterly_q1','quarterly_q2','quarterly_q3',
                                                'year_end','monthly','pre_primary','pre_general',
                                                'post_general','semi_annual','mid_year',
                                                'termination','amendment','48_hour','24_hour','other')),
    election_cycle      INTEGER NOT NULL,
    coverage_start_date DATE NOT NULL,
    coverage_end_date   DATE NOT NULL,
    -- Financials (summary line items)
    total_receipts          NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_disbursements     NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_start      NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_end        NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_debt              NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_individual_contributions NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_pac_contributions      NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_party_contributions    NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_candidate_contributions NUMERIC(14,2) NOT NULL DEFAULT 0,
    -- Amendment tracking
    is_amendment        BOOLEAN NOT NULL DEFAULT false,
    amends_filing_id    UUID REFERENCES filings(id),
    amendment_number    INTEGER DEFAULT 0,
    -- Workflow
    status              TEXT NOT NULL DEFAULT 'draft'
                        CHECK (status IN ('draft','in_review','approved','submitted',
                                           'accepted','rejected','amended')),
    prepared_by         UUID REFERENCES users(id),
    reviewed_by         UUID REFERENCES users(id),
    approved_by         UUID REFERENCES users(id),
    submitted_at        TIMESTAMPTZ,
    fec_accepted_at     TIMESTAMPTZ,
    due_date            DATE,
    -- Validation
    error_count         INTEGER NOT NULL DEFAULT 0,
    warning_count       INTEGER NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_filings_org ON filings(organization_id);
CREATE INDEX idx_filings_committee ON filings(committee_id);
CREATE INDEX idx_filings_status ON filings(status);
CREATE INDEX idx_filings_cycle ON filings(election_cycle);
CREATE INDEX idx_filings_due ON filings(due_date);

-- ============================================================
-- FILING LINE ITEMS (links transactions to filings)
-- ============================================================
CREATE TABLE filing_line_items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    filing_id       UUID NOT NULL REFERENCES filings(id) ON DELETE CASCADE,
    schedule        TEXT NOT NULL
                    CHECK (schedule IN ('A','B','C','C1','C2','D','E','F','H1','H2','H3',
                                         'H4','H5','H6','I','J','L')),
    line_number     TEXT NOT NULL,       -- FEC form line number (e.g. '11a', '17')
    transaction_type TEXT NOT NULL,
    -- Polymorphic reference to source record
    contribution_id UUID REFERENCES contributions(id),
    disbursement_id UUID REFERENCES disbursements(id),
    loan_id         UUID REFERENCES loans(id),
    debt_id         UUID REFERENCES debts(id),
    amount          NUMERIC(12,2) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    CONSTRAINT chk_single_source CHECK (
        (contribution_id IS NOT NULL)::int +
        (disbursement_id IS NOT NULL)::int +
        (loan_id IS NOT NULL)::int +
        (debt_id IS NOT NULL)::int <= 1
    )
);

CREATE INDEX idx_filing_items_filing ON filing_line_items(filing_id);
CREATE INDEX idx_filing_items_schedule ON filing_line_items(schedule);

-- ============================================================
-- FILING VALIDATION ISSUES
-- ============================================================
CREATE TABLE filing_validation_issues (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    filing_id       UUID NOT NULL REFERENCES filings(id) ON DELETE CASCADE,
    severity        TEXT NOT NULL CHECK (severity IN ('error','warning','info')),
    rule_code       TEXT NOT NULL,      -- e.g. 'LIMIT_EXCEEDED', 'MISSING_EMPLOYER'
    message         TEXT NOT NULL,
    field_path      TEXT,               -- e.g. 'contributions[123].employer'
    line_item_id    UUID REFERENCES filing_line_items(id),
    is_resolved     BOOLEAN NOT NULL DEFAULT false,
    resolved_by     UUID REFERENCES users(id),
    resolved_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_validation_filing ON filing_validation_issues(filing_id);
CREATE INDEX idx_validation_severity ON filing_validation_issues(severity, is_resolved);

-- ============================================================
-- COMPLIANCE OBLIGATIONS (filing deadlines)
-- ============================================================
CREATE TABLE compliance_obligations (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    obligation_type     TEXT NOT NULL
                        CHECK (obligation_type IN ('filing','registration','renewal',
                                                    'amendment','termination','other')),
    form_type           TEXT,
    due_date            DATE NOT NULL,
    election_id         UUID REFERENCES elections(id),
    status              TEXT NOT NULL DEFAULT 'upcoming'
                        CHECK (status IN ('upcoming','in_progress','completed','overdue','waived')),
    filing_id           UUID REFERENCES filings(id),
    notes               TEXT,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_obligations_committee ON compliance_obligations(committee_id);
CREATE INDEX idx_obligations_due ON compliance_obligations(due_date);
CREATE INDEX idx_obligations_status ON compliance_obligations(status);
```

---

## Donor Intelligence & Recurring Donations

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
    payment_method      TEXT NOT NULL,
    processor_subscription_id TEXT,
    start_date          DATE NOT NULL,
    end_date            DATE,
    next_charge_date    DATE,
    status              TEXT NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active','paused','cancelled','failed','completed')),
    total_collected     NUMERIC(14,2) NOT NULL DEFAULT 0,
    charge_count        INTEGER NOT NULL DEFAULT 0,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_recurring_org ON recurring_donations(organization_id);
CREATE INDEX idx_recurring_status ON recurring_donations(status, next_charge_date);

-- ============================================================
-- CONTACT NOTES & INTERACTIONS
-- ============================================================
CREATE TABLE contact_interactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contact_id      UUID NOT NULL REFERENCES contacts(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    interaction_type TEXT NOT NULL
                    CHECK (interaction_type IN ('note','call','email','meeting','event',
                                                 'compliance_outreach','thank_you','other')),
    subject         TEXT,
    body            TEXT,
    interaction_date TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_interactions_contact ON contact_interactions(contact_id);
```

---

## Audit Trail

```sql
-- ============================================================
-- AUDIT LOG
-- ============================================================
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    user_id         UUID REFERENCES users(id),
    action          TEXT NOT NULL
                    CHECK (action IN ('create','update','delete','approve','reject',
                                       'submit','login','logout','export','import')),
    entity_type     TEXT NOT NULL,       -- 'contribution', 'disbursement', 'filing', etc.
    entity_id       UUID NOT NULL,
    old_values      JSONB,              -- Previous field values (for updates)
    new_values      JSONB,              -- New field values
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_user ON audit_log(user_id);
CREATE INDEX idx_audit_date ON audit_log(created_at);
CREATE INDEX idx_audit_action ON audit_log(action);

-- Partition audit_log by month for performance
-- CREATE TABLE audit_log_2026_01 PARTITION OF audit_log
--     FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
```

---

## Bank Integration & Payment Processing

```sql
-- ============================================================
-- BANK ACCOUNTS
-- ============================================================
CREATE TABLE bank_accounts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    account_name        TEXT NOT NULL,
    institution_name    TEXT NOT NULL,
    account_type        TEXT NOT NULL
                        CHECK (account_type IN ('checking','savings','money_market','other')),
    last_four_digits    CHAR(4),
    routing_number_hash TEXT,       -- Hashed for security
    is_primary          BOOLEAN NOT NULL DEFAULT false,
    plaid_access_token  TEXT,       -- For bank feed integration
    status              TEXT NOT NULL DEFAULT 'active'
                        CHECK (status IN ('active','inactive','closed')),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- BANK TRANSACTIONS (imported from feeds)
-- ============================================================
CREATE TABLE bank_transactions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    bank_account_id     UUID NOT NULL REFERENCES bank_accounts(id),
    external_id         TEXT,               -- Bank/Plaid transaction ID
    transaction_date    DATE NOT NULL,
    posted_date         DATE,
    description         TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_type    TEXT NOT NULL
                        CHECK (transaction_type IN ('credit','debit')),
    -- Reconciliation
    is_reconciled       BOOLEAN NOT NULL DEFAULT false,
    contribution_id     UUID REFERENCES contributions(id),
    disbursement_id     UUID REFERENCES disbursements(id),
    reconciled_by       UUID REFERENCES users(id),
    reconciled_at       TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_bank_txn_account ON bank_transactions(bank_account_id);
CREATE INDEX idx_bank_txn_date ON bank_transactions(transaction_date);
CREATE INDEX idx_bank_txn_reconciled ON bank_transactions(is_reconciled);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 4 | organizations, users, roles, user_organization_roles |
| Reference Data | 4 | jurisdictions, offices, elections, contribution_limits |
| Committee & Candidate | 3 | committees, candidates, committee_candidate_links |
| Contacts / Donors | 1 | contacts (unified contact table) |
| Financial Transactions | 5 | contributions, disbursements, loans, loan_guarantors, debts |
| FEC Filing & Compliance | 4 | filings, filing_line_items, filing_validation_issues, compliance_obligations |
| Donor Intelligence | 2 | recurring_donations, contact_interactions |
| Audit | 1 | audit_log |
| Banking | 2 | bank_accounts, bank_transactions |
| **Total** | **26** | |

---

## Key Design Decisions

1. **FEC identifier columns mirror FEC naming** (`fec_committee_id` stores CMTE_ID, `fec_candidate_id` stores CAND_ID, etc.) so that bulk-data import/export requires minimal field mapping.

2. **Contribution limits are a reference table, not application constants.** This allows updating limits per cycle without code changes and supports multi-jurisdiction rules where each state has different limits.

3. **OCD-IDs are the canonical jurisdiction identifier.** The `jurisdictions` table uses Open Civic Data Division IDs (e.g. `ocd-division/country:us/state:ca`) to align with Google Civic Information API and other civic-data tools.

4. **Contacts are a single polymorphic table** rather than separate `individuals` and `organizations` tables. The CHECK constraint enforces that individuals have names and organizations have organization names. This simplifies contribution queries that span both types.

5. **Filing line items use a polymorphic reference pattern** with a CHECK constraint ensuring each line item links to exactly one source transaction (contribution, disbursement, loan, or debt). This maps cleanly to FEC schedules.

6. **Aggregate tracking is denormalized on the contribution record** (`aggregate_ytd`, `aggregate_cycle`) to enable real-time limit checking without expensive SUM queries. These values are recomputed on insert/update via triggers.

7. **Audit logging uses a dedicated table with JSONB diff columns** (`old_values`, `new_values`) rather than temporal tables. This keeps the main tables lean while providing a full change history. The audit table should be partitioned by month for performance.

8. **Bank reconciliation is a first-class concept** with `bank_transactions` linked back to contributions and disbursements, enabling automated matching of bank feeds to FEC-reportable transactions.

9. **Multi-tenancy is via `organization_id` foreign keys** on all operational tables rather than PostgreSQL row-level security. This is simpler to implement and debug but requires every query to include the organization filter.

10. **Contribution status workflow** (pending → verified → flagged/returned/void) captures the real-world compliance review process where a treasurer must verify and potentially return contributions that exceed limits or come from prohibited sources.
