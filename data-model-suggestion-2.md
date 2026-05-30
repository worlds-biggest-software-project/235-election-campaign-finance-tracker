# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Election Campaign Finance Tracker · Created: 2026-05-22

## Philosophy

This model treats every change to campaign finance data as an immutable event appended to an event store. The event log is the single source of truth; all queryable state (committee balances, aggregate contribution totals, filing summaries) is derived by replaying or projecting events into materialised read models. This is the Command Query Responsibility Segregation (CQRS) pattern applied to political finance compliance.

The approach is inspired by how major investment banks and fintech platforms handle regulatory compliance: every trade, modification, and settlement is captured as an immutable event, providing the complete audit trails required by financial regulators. In the campaign finance domain, the FEC already requires committees to maintain "an account of total contributions and expenditures" with full attribution -- event sourcing makes this structurally guaranteed rather than bolted on via triggers or audit tables.

This architecture excels at temporal queries ("What was this donor's aggregate contribution on March 15th?"), retroactive compliance checks ("If we apply the new state rule, which past contributions would have been flagged?"), and AI-powered pattern analysis over the full history of changes. The cost is greater complexity in read-path queries and the need for a projection/snapshot infrastructure.

**Best for:** Organisations where regulatory audit trails and temporal compliance analysis are the primary concerns, and where AI-driven analytics over historical change patterns are a strategic priority.

**Trade-offs:**
- (+) Complete, immutable audit trail is structurally guaranteed -- no separate audit table needed
- (+) Temporal queries ("as-of date X") are natural and performant via event replay
- (+) Retroactive rule application: replay events against new compliance rules to find historical violations
- (+) AI/ML analytics can process the full event stream for pattern detection
- (+) Event replay enables perfect data recovery and debugging
- (-) Read queries are more complex (must query projections, not raw events)
- (-) Eventual consistency between event store and read models adds latency and complexity
- (-) Storage grows monotonically (events are never deleted); requires archival strategy
- (-) Steeper learning curve for developers unfamiliar with CQRS
- (-) Projections must be carefully maintained; schema changes require re-projection

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FEC Bulk Data Schema | Event payloads include FEC field names (CMTE_ID, CAND_ID, SUB_ID) for seamless export |
| FEC Form 3/3P/3X Schedules | Read-model projections produce schedule-specific views matching FEC form line items |
| FEC Contribution Limits | Limit-checking projections maintain running aggregates per donor-committee-election tuple |
| Open Civic Data (OCD) Division IDs | Jurisdiction references in events use OCD-ID format for interoperability |
| ISO 8601 | All event timestamps in TIMESTAMPTZ; event ordering uses monotonic sequence numbers |
| OCSF (Open Cybersecurity Schema Framework) | Event envelope structure inspired by OCSF's common event attributes (actor, action, resource, timestamp) |
| CloudEvents v1.0 | Event envelope follows CloudEvents specification for interoperability with event-driven infrastructure |

---

## Event Store (Source of Truth)

```sql
-- ============================================================
-- EVENT STORE (immutable, append-only)
-- ============================================================
CREATE TABLE events (
    sequence_number BIGSERIAL PRIMARY KEY,      -- Global ordering
    event_id        UUID NOT NULL UNIQUE DEFAULT gen_random_uuid(),
    -- Stream identification
    stream_type     TEXT NOT NULL,               -- 'committee', 'contribution', 'contact', 'filing', etc.
    stream_id       UUID NOT NULL,               -- The aggregate root ID
    stream_version  INTEGER NOT NULL,            -- Per-stream version (optimistic concurrency)
    -- Event metadata
    event_type      TEXT NOT NULL,               -- e.g. 'ContributionReceived', 'ContributionReturned'
    -- CloudEvents-compatible envelope
    source          TEXT NOT NULL DEFAULT '/campaign-finance-tracker',
    spec_version    TEXT NOT NULL DEFAULT '1.0',
    content_type    TEXT NOT NULL DEFAULT 'application/json',
    -- Event payload
    data            JSONB NOT NULL,              -- The full event data
    metadata        JSONB NOT NULL DEFAULT '{}', -- Actor, IP, user agent, correlation IDs
    -- Tenant isolation
    organization_id UUID NOT NULL,
    -- Causation chain
    correlation_id  UUID,                        -- Links related events across streams
    causation_id    UUID,                        -- The event that caused this event
    -- Timestamp
    occurred_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    recorded_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, stream_version)
);

-- Primary access patterns
CREATE INDEX idx_events_stream ON events(stream_id, stream_version);
CREATE INDEX idx_events_org ON events(organization_id, sequence_number);
CREATE INDEX idx_events_type ON events(event_type, occurred_at);
CREATE INDEX idx_events_correlation ON events(correlation_id);
CREATE INDEX idx_events_occurred ON events(occurred_at);

-- Prevent any modification to existing events
-- (Enforced via application-level controls and optionally a trigger)
CREATE OR REPLACE FUNCTION prevent_event_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'Events are immutable. Cannot UPDATE or DELETE from events table.';
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_events_immutable
    BEFORE UPDATE OR DELETE ON events
    FOR EACH ROW EXECUTE FUNCTION prevent_event_mutation();
```

---

## Event Type Catalogue

```sql
-- ============================================================
-- EVENT TYPE REGISTRY (documentation, not enforcement)
-- ============================================================
CREATE TABLE event_type_registry (
    event_type      TEXT PRIMARY KEY,
    stream_type     TEXT NOT NULL,
    description     TEXT NOT NULL,
    schema_version  INTEGER NOT NULL DEFAULT 1,
    payload_schema  JSONB NOT NULL,     -- JSON Schema for validation
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Key event types and their payload structures:
--
-- COMMITTEE LIFECYCLE:
--   'CommitteeRegistered'     { fec_committee_id, name, committee_type, jurisdiction_ocd_id, treasurer_name, ... }
--   'CommitteeUpdated'        { changed_fields: { field: { old, new } } }
--   'CommitteeTerminated'     { termination_date, reason }
--
-- CONTRIBUTION LIFECYCLE:
--   'ContributionReceived'    { contact_id, amount, transaction_date, transaction_type, payment_method,
--                               election_id, aggregate_ytd, aggregate_cycle, fec_transaction_id, ... }
--   'ContributionVerified'    { verified_by, verified_at }
--   'ContributionFlagged'     { flag_reason, flag_type: 'limit_exceeded'|'prohibited_source'|'missing_info' }
--   'ContributionReturned'    { return_date, return_amount, return_reason }
--   'ContributionRedesignated' { from_election_id, to_election_id, amount }
--   'ContributionVoided'      { void_reason }
--
-- DISBURSEMENT LIFECYCLE:
--   'DisbursementCreated'     { payee_contact_id, amount, purpose, disbursement_type, ... }
--   'DisbursementApproved'    { approved_by, approved_at }
--   'DisbursementPaid'        { payment_date, check_number, payment_method }
--   'DisbursementVoided'      { void_reason }
--
-- CONTACT/DONOR LIFECYCLE:
--   'ContactCreated'          { contact_type, first_name, last_name, organization_name, employer, ... }
--   'ContactUpdated'          { changed_fields: { field: { old, new } } }
--   'ContactFlaggedProhibited' { prohibition_reason, flagged_by }
--   'ContactCleared'          { cleared_by, cleared_at }
--
-- FILING LIFECYCLE:
--   'FilingDraftCreated'      { form_type, report_type, coverage_start, coverage_end, ... }
--   'FilingLineItemAdded'     { schedule, line_number, source_event_id, amount }
--   'FilingValidated'         { error_count, warning_count, issues: [...] }
--   'FilingApproved'          { approved_by, approved_at }
--   'FilingSubmitted'         { submitted_at, fec_file_number }
--   'FilingAccepted'          { fec_accepted_at }
--   'FilingRejected'          { rejection_reason }
--   'FilingAmended'           { original_filing_id, amendment_number }
--
-- COMPLIANCE:
--   'LimitViolationDetected'  { contact_id, committee_id, election_id, limit_type, limit_amount,
--                               current_aggregate, excess_amount }
--   'LimitViolationResolved'  { resolution_type: 'returned'|'redesignated'|'waived', resolution_detail }
--   'ComplianceRuleChanged'   { jurisdiction_id, rule_type, old_value, new_value, effective_date }
--
-- BANK INTEGRATION:
--   'BankTransactionImported' { external_id, amount, date, description, bank_account_id }
--   'BankTransactionReconciled' { bank_transaction_id, matched_contribution_id|matched_disbursement_id }
--
-- RECURRING DONATIONS:
--   'RecurringDonationCreated' { contact_id, amount, frequency, start_date }
--   'RecurringDonationCharged' { charge_amount, contribution_event_id }
--   'RecurringDonationPaused'  { paused_by, reason }
--   'RecurringDonationCancelled' { cancelled_by, reason }
```

---

## Snapshots (Performance Optimisation)

```sql
-- ============================================================
-- SNAPSHOTS (periodic state captures for fast replay)
-- ============================================================
CREATE TABLE snapshots (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_type     TEXT NOT NULL,
    stream_id       UUID NOT NULL,
    stream_version  INTEGER NOT NULL,      -- Version at snapshot time
    state           JSONB NOT NULL,         -- Serialised aggregate state
    organization_id UUID NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, stream_version)
);

CREATE INDEX idx_snapshots_stream ON snapshots(stream_id, stream_version DESC);

-- Snapshots are taken every N events (e.g. every 100 events per stream)
-- to avoid replaying the full event history for each read.
```

---

## Read Model Projections (Materialised Views)

```sql
-- ============================================================
-- PROJECTION: COMMITTEE STATE (current state of each committee)
-- ============================================================
CREATE TABLE proj_committees (
    committee_id        UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    fec_committee_id    TEXT,
    name                TEXT NOT NULL,
    committee_type      TEXT NOT NULL,
    designation         TEXT,
    filing_frequency    TEXT NOT NULL,
    jurisdiction_ocd_id TEXT NOT NULL,
    treasurer_name      TEXT NOT NULL,
    address             JSONB,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    formation_date      DATE,
    termination_date    DATE,
    last_event_version  INTEGER NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_committees_org ON proj_committees(organization_id);
CREATE INDEX idx_proj_committees_fec ON proj_committees(fec_committee_id);

-- ============================================================
-- PROJECTION: CONTACT STATE (current donor/payee state)
-- ============================================================
CREATE TABLE proj_contacts (
    contact_id          UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    contact_type        TEXT NOT NULL,
    display_name        TEXT NOT NULL,       -- Computed: "Last, First" or org name
    first_name          TEXT,
    last_name           TEXT,
    organization_name   TEXT,
    employer            TEXT,
    occupation          TEXT,
    address             JSONB,
    is_prohibited_source BOOLEAN NOT NULL DEFAULT false,
    prohibition_reason  TEXT,
    donor_score         INTEGER,
    first_contribution_date DATE,
    last_contribution_date  DATE,
    lifetime_total      NUMERIC(14,2) NOT NULL DEFAULT 0,
    contribution_count  INTEGER NOT NULL DEFAULT 0,
    last_event_version  INTEGER NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_contacts_org ON proj_contacts(organization_id);
CREATE INDEX idx_proj_contacts_name ON proj_contacts(display_name);
CREATE INDEX idx_proj_contacts_prohibited ON proj_contacts(is_prohibited_source) WHERE is_prohibited_source;

-- ============================================================
-- PROJECTION: CONTRIBUTION AGGREGATES (real-time limit checking)
-- ============================================================
CREATE TABLE proj_contribution_aggregates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL,
    contact_id          UUID NOT NULL,
    committee_id        UUID NOT NULL,
    election_id         UUID,
    -- Aggregates
    aggregate_per_election  NUMERIC(14,2) NOT NULL DEFAULT 0,
    aggregate_ytd           NUMERIC(14,2) NOT NULL DEFAULT 0,
    aggregate_cycle         NUMERIC(14,2) NOT NULL DEFAULT 0,
    contribution_count      INTEGER NOT NULL DEFAULT 0,
    -- Limit comparison
    applicable_limit        NUMERIC(12,2),
    limit_remaining         NUMERIC(12,2),
    limit_status            TEXT NOT NULL DEFAULT 'within_limit'
                            CHECK (limit_status IN ('within_limit','approaching_limit',
                                                     'at_limit','over_limit','exempt')),
    last_contribution_date  DATE,
    last_event_sequence     BIGINT NOT NULL,
    projected_at            TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (contact_id, committee_id, election_id)
);

CREATE INDEX idx_proj_agg_org ON proj_contribution_aggregates(organization_id);
CREATE INDEX idx_proj_agg_contact ON proj_contribution_aggregates(contact_id);
CREATE INDEX idx_proj_agg_committee ON proj_contribution_aggregates(committee_id);
CREATE INDEX idx_proj_agg_status ON proj_contribution_aggregates(limit_status);

-- ============================================================
-- PROJECTION: CONTRIBUTION LEDGER (queryable transaction list)
-- ============================================================
CREATE TABLE proj_contributions (
    contribution_id     UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    committee_id        UUID NOT NULL,
    contact_id          UUID NOT NULL,
    election_id         UUID,
    fec_transaction_id  TEXT,
    transaction_type    TEXT NOT NULL,
    receipt_type        TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_date    DATE NOT NULL,
    memo_text           TEXT,
    payment_method      TEXT,
    status              TEXT NOT NULL,
    aggregate_ytd       NUMERIC(12,2),
    aggregate_cycle     NUMERIC(12,2),
    limit_status        TEXT,
    verified_by         UUID,
    verified_at         TIMESTAMPTZ,
    entered_by          UUID NOT NULL,
    last_event_sequence BIGINT NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_contrib_org ON proj_contributions(organization_id);
CREATE INDEX idx_proj_contrib_committee ON proj_contributions(committee_id);
CREATE INDEX idx_proj_contrib_contact ON proj_contributions(contact_id);
CREATE INDEX idx_proj_contrib_date ON proj_contributions(transaction_date);
CREATE INDEX idx_proj_contrib_status ON proj_contributions(status);

-- ============================================================
-- PROJECTION: DISBURSEMENT LEDGER
-- ============================================================
CREATE TABLE proj_disbursements (
    disbursement_id     UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    committee_id        UUID NOT NULL,
    payee_contact_id    UUID,
    election_id         UUID,
    disbursement_type   TEXT NOT NULL,
    purpose_description TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_date    DATE NOT NULL,
    candidate_id        UUID,
    support_oppose      TEXT,
    status              TEXT NOT NULL,
    approved_by         UUID,
    approved_at         TIMESTAMPTZ,
    last_event_sequence BIGINT NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_disb_org ON proj_disbursements(organization_id);
CREATE INDEX idx_proj_disb_committee ON proj_disbursements(committee_id);
CREATE INDEX idx_proj_disb_date ON proj_disbursements(transaction_date);

-- ============================================================
-- PROJECTION: FILING STATE (current filing status)
-- ============================================================
CREATE TABLE proj_filings (
    filing_id               UUID PRIMARY KEY,
    organization_id         UUID NOT NULL,
    committee_id            UUID NOT NULL,
    fec_file_number         TEXT,
    form_type               TEXT NOT NULL,
    report_type             TEXT NOT NULL,
    election_cycle          INTEGER NOT NULL,
    coverage_start_date     DATE NOT NULL,
    coverage_end_date       DATE NOT NULL,
    total_receipts          NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_disbursements     NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_start      NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_end        NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_debt              NUMERIC(14,2) NOT NULL DEFAULT 0,
    status                  TEXT NOT NULL,
    error_count             INTEGER NOT NULL DEFAULT 0,
    warning_count           INTEGER NOT NULL DEFAULT 0,
    is_amendment            BOOLEAN NOT NULL DEFAULT false,
    amends_filing_id        UUID,
    due_date                DATE,
    submitted_at            TIMESTAMPTZ,
    fec_accepted_at         TIMESTAMPTZ,
    last_event_sequence     BIGINT NOT NULL,
    projected_at            TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proj_filings_org ON proj_filings(organization_id);
CREATE INDEX idx_proj_filings_committee ON proj_filings(committee_id);
CREATE INDEX idx_proj_filings_status ON proj_filings(status);
CREATE INDEX idx_proj_filings_due ON proj_filings(due_date);

-- ============================================================
-- PROJECTION: CASH POSITION (running balance per committee)
-- ============================================================
CREATE TABLE proj_cash_position (
    committee_id        UUID PRIMARY KEY,
    organization_id     UUID NOT NULL,
    cash_on_hand        NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_receipts_ytd  NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_disbursements_ytd NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_debt          NUMERIC(14,2) NOT NULL DEFAULT 0,
    as_of_date          DATE NOT NULL,
    last_event_sequence BIGINT NOT NULL,
    projected_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Projection Infrastructure

```sql
-- ============================================================
-- PROJECTION CHECKPOINTS (tracks last processed event per projection)
-- ============================================================
CREATE TABLE projection_checkpoints (
    projection_name     TEXT PRIMARY KEY,
    last_sequence       BIGINT NOT NULL DEFAULT 0,
    last_processed_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    is_rebuilding       BOOLEAN NOT NULL DEFAULT false,
    error_message       TEXT,
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- SUBSCRIPTION POSITIONS (for external consumers of the event stream)
-- ============================================================
CREATE TABLE subscription_positions (
    subscription_id     TEXT PRIMARY KEY,
    consumer_group      TEXT NOT NULL,
    last_sequence       BIGINT NOT NULL DEFAULT 0,
    last_processed_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Reference Data (Shared)

```sql
-- ============================================================
-- REFERENCE: JURISDICTIONS
-- ============================================================
CREATE TABLE ref_jurisdictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ocd_id          TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    jurisdiction_type TEXT NOT NULL,
    parent_id       UUID REFERENCES ref_jurisdictions(id),
    country_code    CHAR(2) NOT NULL DEFAULT 'US',
    state_code      CHAR(2),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- REFERENCE: CONTRIBUTION LIMITS
-- ============================================================
CREATE TABLE ref_contribution_limits (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id     UUID NOT NULL REFERENCES ref_jurisdictions(id),
    election_cycle      INTEGER NOT NULL,
    contributor_type    TEXT NOT NULL,
    recipient_type      TEXT NOT NULL,
    limit_amount        NUMERIC(12,2),
    limit_period        TEXT NOT NULL,
    effective_date      DATE NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (jurisdiction_id, election_cycle, contributor_type, recipient_type, limit_period)
);

-- ============================================================
-- REFERENCE: ELECTIONS
-- ============================================================
CREATE TABLE ref_elections (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id UUID NOT NULL REFERENCES ref_jurisdictions(id),
    election_type   TEXT NOT NULL,
    election_date   DATE NOT NULL,
    election_cycle  INTEGER NOT NULL,
    office_title    TEXT,
    district        TEXT,
    filing_deadline DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- IDENTITY & ACCESS (operational, not event-sourced)
-- ============================================================
CREATE TABLE organizations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan_tier       TEXT NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    password_hash   TEXT NOT NULL,
    full_name       TEXT NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_organization_roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    role_name       TEXT NOT NULL,
    permissions     TEXT[] NOT NULL DEFAULT '{}',
    granted_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    granted_by      UUID REFERENCES users(id),
    UNIQUE (user_id, organization_id, role_name)
);
```

---

## Example: Temporal Query (As-Of-Date Aggregate)

```sql
-- "What was this donor's aggregate contribution to this committee
--  as of March 15, 2026?"
--
-- This query replays ContributionReceived events up to a point in time.

SELECT
    SUM((e.data->>'amount')::NUMERIC) AS aggregate_as_of_date
FROM events e
WHERE e.stream_type = 'contribution'
  AND e.event_type = 'ContributionReceived'
  AND e.organization_id = '...'
  AND e.data->>'contact_id' = '...'
  AND e.data->>'committee_id' = '...'
  AND e.occurred_at <= '2026-03-15T23:59:59Z'
  AND NOT EXISTS (
      -- Exclude contributions that were later returned or voided
      SELECT 1 FROM events e2
      WHERE e2.stream_id = e.stream_id
        AND e2.event_type IN ('ContributionReturned', 'ContributionVoided')
        AND e2.occurred_at <= '2026-03-15T23:59:59Z'
  );
```

## Example: Retroactive Compliance Check

```sql
-- "If we apply a new contribution limit rule, which past contributions
--  would have violated it?"
--
-- Replay all contribution events and compare running aggregates against
-- the new limit.

WITH running_aggregates AS (
    SELECT
        e.stream_id AS contribution_id,
        e.data->>'contact_id' AS contact_id,
        e.data->>'committee_id' AS committee_id,
        (e.data->>'amount')::NUMERIC AS amount,
        e.occurred_at,
        SUM((e.data->>'amount')::NUMERIC) OVER (
            PARTITION BY e.data->>'contact_id', e.data->>'committee_id'
            ORDER BY e.occurred_at
        ) AS running_aggregate
    FROM events e
    WHERE e.event_type = 'ContributionReceived'
      AND e.organization_id = '...'
      AND e.occurred_at >= '2025-11-06'  -- Start of 2025-2026 cycle
)
SELECT *
FROM running_aggregates
WHERE running_aggregate > 3500.00;  -- New hypothetical limit
```

## Example: Event Stream for AI Pattern Detection

```sql
-- Feed the AI model a donor's full event history for anomaly detection.

SELECT
    e.event_type,
    e.occurred_at,
    e.data
FROM events e
WHERE e.organization_id = '...'
  AND (
      (e.stream_type = 'contribution' AND e.data->>'contact_id' = '...')
      OR (e.stream_type = 'contact' AND e.stream_id = '...')
  )
ORDER BY e.sequence_number;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store | 1 | events (immutable, append-only, partitioned) |
| Event Infrastructure | 3 | event_type_registry, snapshots, projection_checkpoints + subscription_positions |
| Read Projections | 7 | proj_committees, proj_contacts, proj_contribution_aggregates, proj_contributions, proj_disbursements, proj_filings, proj_cash_position |
| Reference Data | 3 | ref_jurisdictions, ref_contribution_limits, ref_elections |
| Identity & Access | 3 | organizations, users, user_organization_roles |
| **Total** | **17** | Plus projected tables can be dropped and rebuilt from events |

---

## Key Design Decisions

1. **The `events` table is the single source of truth.** All projected tables can be dropped and rebuilt from scratch by replaying the event stream. This means data migration is replay, not ALTER TABLE.

2. **Events are immutable by trigger enforcement.** The `prevent_event_mutation` trigger raises an exception on any UPDATE or DELETE, making the audit trail structurally tamper-proof.

3. **Optimistic concurrency via `(stream_id, stream_version)` uniqueness.** When two users try to modify the same aggregate simultaneously, one will fail with a unique constraint violation and must retry with the latest version.

4. **CloudEvents-compatible envelope** (`source`, `spec_version`, `content_type`) means events can be published to external event brokers (Kafka, EventBridge, NATS) without transformation.

5. **Projections track their own checkpoint** via `projection_checkpoints`, enabling exactly-once processing and independent rebuild of any single projection without affecting others.

6. **Contribution aggregates are a dedicated projection** (`proj_contribution_aggregates`) optimised for the hot path of real-time limit checking. This projection is updated synchronously on write to avoid limit-check races.

7. **Temporal queries are first-class operations.** Because every state change is an event with a timestamp, "as-of-date" queries are a natural replay rather than requiring bi-temporal columns on every table.

8. **Identity and access management are NOT event-sourced.** Users, organisations, and roles use traditional CRUD tables because they are operational concerns that do not benefit from event replay, and password hash rotation should not be in an immutable log.

9. **The event store should be partitioned by `occurred_at` (monthly or quarterly)** for performance as the event volume grows. Older partitions can be moved to cold storage.

10. **Fewer tables overall (17 vs. 26+ in normalized)** because the event store replaces separate contribution, disbursement, loan, debt, and audit tables. The trade-off is that read-model projections must be maintained and kept in sync.
