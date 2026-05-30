# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Election Campaign Finance Tracker · Created: 2026-05-22

## Philosophy

This model augments a relational operational core with a property-graph layer for relationship-intensive queries. Campaign finance data is inherently a network: donors give to committees, committees support candidates, candidates are connected to parties, joint fundraising committees distribute funds across multiple recipients, earmarked contributions flow through conduits, and PACs share directors and treasurers. Investigating these relationships -- "Show me all entities connected to this donor within two hops" or "Which committees share a treasurer?" -- is where relational JOINs become exponentially expensive but graph traversals remain linear.

The approach uses PostgreSQL as the primary store (for ACID transactions, FEC bulk-data compatibility, and operational CRUD) but adds a `graph_nodes` and `graph_edges` table pair that mirrors the FollowTheMoney entity schema used by OCCRP's Aleph investigative platform. When a committee, contact, or contribution is created in the relational tables, a corresponding graph node and edges are created in the graph layer. The graph layer is queryable via recursive CTEs in PostgreSQL, or can be synced to a dedicated graph database (Neo4j, Amazon Neptune) for complex traversals.

This is the architecture of choice for platforms where relationship discovery, conflict-of-interest analysis, prohibited-source investigation, and network visualization are primary use cases -- not just secondary analytics.

**Best for:** Platforms where donor network analysis, prohibited-source investigation, JFC fund-flow tracking, and relationship visualization are core product features rather than occasional reports.

**Trade-offs:**
- (+) Natural fit for "show me the network" queries: donor webs, fund flows, shared officers
- (+) FollowTheMoney-compatible graph schema enables direct integration with OCCRP Aleph
- (+) Recursive CTEs in PostgreSQL handle 2-3 hop queries without a separate graph DB
- (+) Graph layer is additive -- the relational core works independently if graph features are deferred
- (+) AI-powered entity resolution and network analysis integrate naturally with graph structures
- (-) Dual-write complexity: relational and graph tables must stay in sync
- (-) Graph tables add storage overhead (every relationship is an explicit edge record)
- (-) Deep traversals (4+ hops) may require a dedicated graph database for performance
- (-) ORM support for graph queries is limited; requires raw SQL or specialised libraries
- (-) More complex than pure relational for simple CRUD operations

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| FollowTheMoney Entity Schema | Graph node types and property structures align with FtM schema (Person, Company, Payment, Ownership, Representation) |
| FEC Bulk Data Schema | Relational tables use FEC field conventions for import/export; graph nodes reference relational IDs |
| Open Civic Data (OCD) Division IDs | Jurisdiction graph nodes use OCD-ID as canonical identifiers |
| ISO 3166-1/3166-2 | Country and state codes in both relational and graph node properties |
| OpenSanctions Entity Structure | Graph node schema compatible with OpenSanctions entity format for sanctions/PEP screening |
| FEC Contribution Limits | Limit checking uses relational aggregate tables; graph layer handles relationship-based compliance (shared officers, connected entities) |
| GDPR Article 9 | Graph edges involving political affiliation carry data-processing basis metadata |

---

## Relational Core (Operational CRUD)

```sql
-- ============================================================
-- ORGANIZATIONS & USERS (standard relational)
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
    UNIQUE (user_id, organization_id, role_name)
);

-- ============================================================
-- JURISDICTIONS
-- ============================================================
CREATE TABLE jurisdictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ocd_id          TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    jurisdiction_type TEXT NOT NULL,
    parent_id       UUID REFERENCES jurisdictions(id),
    country_code    CHAR(2) NOT NULL DEFAULT 'US',
    state_code      CHAR(2),
    compliance_rules JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_jurisdictions_ocd ON jurisdictions(ocd_id);

-- ============================================================
-- COMMITTEES
-- ============================================================
CREATE TABLE committees (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    fec_committee_id    TEXT UNIQUE,
    name                TEXT NOT NULL,
    committee_type      TEXT NOT NULL,
    filing_frequency    TEXT NOT NULL DEFAULT 'quarterly',
    jurisdiction_id     UUID NOT NULL REFERENCES jurisdictions(id),
    treasurer_name      TEXT NOT NULL,
    treasurer_user_id   UUID REFERENCES users(id),
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    is_active           BOOLEAN NOT NULL DEFAULT true,
    details             JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_committees_org ON committees(organization_id);
CREATE INDEX idx_committees_fec ON committees(fec_committee_id);

-- ============================================================
-- CANDIDATES
-- ============================================================
CREATE TABLE candidates (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    fec_candidate_id    TEXT UNIQUE,
    full_name           TEXT NOT NULL,
    party_affiliation   TEXT,
    office_sought       TEXT,
    jurisdiction_id     UUID REFERENCES jurisdictions(id),
    election_cycle      INTEGER,
    details             JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_candidates_org ON candidates(organization_id);
CREATE INDEX idx_candidates_fec ON candidates(fec_candidate_id);

-- ============================================================
-- CONTACTS (donors, vendors, payees)
-- ============================================================
CREATE TABLE contacts (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    contact_type        TEXT NOT NULL,
    display_name        TEXT NOT NULL,
    first_name          TEXT,
    last_name           TEXT,
    organization_name   TEXT,
    employer            TEXT,
    occupation          TEXT,
    city                TEXT,
    state               CHAR(2),
    zip_code            TEXT,
    email               TEXT,
    is_prohibited_source BOOLEAN NOT NULL DEFAULT false,
    is_foreign_national  BOOLEAN NOT NULL DEFAULT false,
    lifetime_total       NUMERIC(14,2) NOT NULL DEFAULT 0,
    first_contribution_date DATE,
    last_contribution_date  DATE,
    contribution_count   INTEGER NOT NULL DEFAULT 0,
    extended_data        JSONB NOT NULL DEFAULT '{}',
    created_at           TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at           TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contacts_org ON contacts(organization_id);
CREATE INDEX idx_contacts_name ON contacts(last_name, first_name);
CREATE INDEX idx_contacts_email ON contacts(email);

-- ============================================================
-- CONTRIBUTIONS
-- ============================================================
CREATE TABLE contributions (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    contact_id          UUID NOT NULL REFERENCES contacts(id),
    transaction_type    TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_date    DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'pending',
    aggregate_ytd       NUMERIC(12,2),
    aggregate_cycle     NUMERIC(12,2),
    limit_status        TEXT NOT NULL DEFAULT 'within_limit',
    is_itemized         BOOLEAN NOT NULL DEFAULT true,
    entered_by          UUID NOT NULL REFERENCES users(id),
    transaction_data    JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_contributions_org ON contributions(organization_id);
CREATE INDEX idx_contributions_committee ON contributions(committee_id);
CREATE INDEX idx_contributions_contact ON contributions(contact_id);
CREATE INDEX idx_contributions_date ON contributions(transaction_date);

-- ============================================================
-- DISBURSEMENTS
-- ============================================================
CREATE TABLE disbursements (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    payee_contact_id    UUID REFERENCES contacts(id),
    disbursement_type   TEXT NOT NULL,
    purpose_description TEXT NOT NULL,
    amount              NUMERIC(12,2) NOT NULL,
    transaction_date    DATE NOT NULL,
    status              TEXT NOT NULL DEFAULT 'pending',
    entered_by          UUID NOT NULL REFERENCES users(id),
    transaction_data    JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_disbursements_org ON disbursements(organization_id);
CREATE INDEX idx_disbursements_committee ON disbursements(committee_id);
CREATE INDEX idx_disbursements_date ON disbursements(transaction_date);

-- ============================================================
-- FILINGS (simplified -- see suggestions 1 or 3 for full schema)
-- ============================================================
CREATE TABLE filings (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id     UUID NOT NULL REFERENCES organizations(id),
    committee_id        UUID NOT NULL REFERENCES committees(id),
    fec_file_number     TEXT UNIQUE,
    form_type           TEXT NOT NULL,
    report_type         TEXT NOT NULL,
    election_cycle      INTEGER NOT NULL,
    coverage_start_date DATE NOT NULL,
    coverage_end_date   DATE NOT NULL,
    total_receipts      NUMERIC(14,2) NOT NULL DEFAULT 0,
    total_disbursements NUMERIC(14,2) NOT NULL DEFAULT 0,
    cash_on_hand_end    NUMERIC(14,2) NOT NULL DEFAULT 0,
    status              TEXT NOT NULL DEFAULT 'draft',
    due_date            DATE,
    filing_data         JSONB NOT NULL DEFAULT '{}',
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_filings_org ON filings(organization_id);
CREATE INDEX idx_filings_committee ON filings(committee_id);
CREATE INDEX idx_filings_status ON filings(status);
```

---

## Property Graph Layer

```sql
-- ============================================================
-- GRAPH NODES
-- ============================================================
-- Each node represents an entity in the campaign finance network.
-- Node types align with the FollowTheMoney schema where applicable.
--
CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    -- Type classification (FollowTheMoney-aligned)
    node_type       TEXT NOT NULL
                    CHECK (node_type IN (
                        -- People
                        'person',           -- Individual donor, officer, treasurer
                        -- Organizations
                        'committee',        -- Campaign committee, PAC, party committee
                        'company',          -- Corporation, LLC, partnership
                        'political_party',  -- Democratic, Republican, etc.
                        -- Geography / Structure
                        'jurisdiction',     -- Federal, state, county, municipal
                        'office',           -- President, Senator, Representative, etc.
                        'election',         -- Primary, general, special, runoff
                        -- Financial
                        'payment',          -- Individual contribution or disbursement
                        'bank_account'      -- Committee bank account
                    )),
    -- Display and search
    caption         TEXT NOT NULL,           -- Human-readable label
    -- Link back to relational table
    source_table    TEXT NOT NULL,           -- 'contacts', 'committees', 'candidates', etc.
    source_id       UUID NOT NULL,           -- PK in the source table
    -- FtM-compatible properties
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (person):
    -- {
    --   "schema": "Person",
    --   "name": "John Smith",
    --   "firstName": "John",
    --   "lastName": "Smith",
    --   "country": "us",
    --   "state": "CA",
    --   "employer": "Acme Corp",
    --   "occupation": "CEO",
    --   "topics": ["pol.finance.donor"],
    --   "fec_identifiers": [],
    --   "risk_score": 15,
    --   "is_prohibited": false
    -- }
    --
    -- properties example (committee):
    -- {
    --   "schema": "Organization",
    --   "name": "Smith for Congress",
    --   "registrationNumber": "C00123456",
    --   "country": "us",
    --   "jurisdiction": "ocd-division/country:us/state:ca/cd:12",
    --   "topics": ["pol.finance.committee"],
    --   "committee_type": "candidate_authorized",
    --   "is_active": true
    -- }
    --
    -- properties example (payment):
    -- {
    --   "schema": "Payment",
    --   "amount": "2500.00",
    --   "currency": "USD",
    --   "date": "2026-03-15",
    --   "purpose": "Individual contribution",
    --   "topics": ["pol.finance.contribution"]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (source_table, source_id)
);

CREATE INDEX idx_graph_nodes_org ON graph_nodes(organization_id);
CREATE INDEX idx_graph_nodes_type ON graph_nodes(node_type);
CREATE INDEX idx_graph_nodes_caption ON graph_nodes(caption);
CREATE INDEX idx_graph_nodes_source ON graph_nodes(source_table, source_id);
CREATE INDEX idx_graph_nodes_props ON graph_nodes USING gin(properties);

-- ============================================================
-- GRAPH EDGES
-- ============================================================
-- Each edge represents a typed, directed relationship between two nodes.
-- Edge types align with FollowTheMoney relationship schemata.
--
CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    -- Relationship
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    edge_type       TEXT NOT NULL
                    CHECK (edge_type IN (
                        -- Financial flows
                        'contributed_to',       -- Person/PAC → Committee (donation)
                        'received_from',        -- Committee → Person/PAC (receipt perspective)
                        'disbursed_to',         -- Committee → Person/Company (expenditure)
                        'transferred_to',       -- Committee → Committee (JFC transfer)
                        'earmarked_through',    -- Person → Conduit → Committee (earmarked)
                        'loaned_to',            -- Person → Committee (loan)
                        -- Organisational
                        'authorized_by',        -- Committee → Candidate (authorisation)
                        'affiliated_with',      -- Committee → Party / Connected org
                        'member_of',            -- Person → Committee (officer/director)
                        'treasurer_of',         -- Person → Committee
                        'custodian_of',         -- Person → Committee
                        'employed_by',          -- Person → Company
                        -- Political
                        'supports',             -- Committee → Candidate (IE support)
                        'opposes',              -- Committee → Candidate (IE oppose)
                        'ran_for',              -- Candidate → Office
                        'represents',           -- Candidate → Jurisdiction
                        -- Compliance
                        'has_ownership_in',     -- Person → Company (for prohibited-source checks)
                        'family_of',            -- Person → Person (for aggregate limit checks)
                        'same_as',              -- Deduplication / entity resolution link
                        -- Geography
                        'located_in',           -- Committee/Person → Jurisdiction
                        'filed_in'              -- Filing → Jurisdiction
                    )),
    -- Edge properties
    properties      JSONB NOT NULL DEFAULT '{}',
    -- properties example (contributed_to):
    -- {
    --   "schema": "Payment",
    --   "amount": "2500.00",
    --   "currency": "USD",
    --   "date": "2026-03-15",
    --   "transaction_type": "individual",
    --   "election_type": "primary",
    --   "contribution_id": "uuid-of-contribution-record",
    --   "is_itemized": true,
    --   "aggregate_cycle": "3500.00"
    -- }
    --
    -- properties example (treasurer_of):
    -- {
    --   "schema": "Representation",
    --   "role": "treasurer",
    --   "start_date": "2025-06-01",
    --   "end_date": null,
    --   "source": "fec_registration"
    -- }
    --
    -- properties example (same_as):
    -- {
    --   "confidence": 0.92,
    --   "resolved_by": "ai_entity_resolution",
    --   "resolved_at": "2026-04-01T10:00:00Z",
    --   "match_fields": ["name", "employer", "zip_code"]
    -- }
    weight          NUMERIC(14,2),          -- For financial edges: the amount
    effective_date  DATE,                   -- When the relationship started
    expiry_date     DATE,                   -- When the relationship ended (NULL = current)
    -- Provenance
    source_record   TEXT,                   -- 'contribution:uuid', 'fec_import:file', etc.
    confidence      NUMERIC(3,2) DEFAULT 1.0, -- 1.0 = known fact, <1.0 = inferred
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_edges_org ON graph_edges(organization_id);
CREATE INDEX idx_graph_edges_source ON graph_edges(source_node_id);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_node_id);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_date ON graph_edges(effective_date);
CREATE INDEX idx_graph_edges_props ON graph_edges USING gin(properties);

-- Composite index for bidirectional traversal
CREATE INDEX idx_graph_edges_source_type ON graph_edges(source_node_id, edge_type);
CREATE INDEX idx_graph_edges_target_type ON graph_edges(target_node_id, edge_type);
```

---

## Entity Resolution & Deduplication

```sql
-- ============================================================
-- ENTITY RESOLUTION CANDIDATES
-- ============================================================
-- Stores potential matches identified by AI entity resolution.
-- Approved matches become 'same_as' edges in the graph.
--
CREATE TABLE entity_resolution_candidates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organization_id UUID NOT NULL REFERENCES organizations(id),
    node_a_id       UUID NOT NULL REFERENCES graph_nodes(id),
    node_b_id       UUID NOT NULL REFERENCES graph_nodes(id),
    confidence      NUMERIC(3,2) NOT NULL,  -- 0.00 to 1.00
    match_reasons   JSONB NOT NULL,
    -- match_reasons example:
    -- {
    --   "name_similarity": 0.95,
    --   "employer_match": true,
    --   "zip_match": true,
    --   "occupation_similar": 0.80,
    --   "contribution_pattern_similar": 0.70,
    --   "method": "ai_entity_resolution_v2"
    -- }
    status          TEXT NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','approved','rejected','deferred')),
    reviewed_by     UUID REFERENCES users(id),
    reviewed_at     TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_er_candidates_org ON entity_resolution_candidates(organization_id);
CREATE INDEX idx_er_candidates_status ON entity_resolution_candidates(status);
CREATE INDEX idx_er_candidates_confidence ON entity_resolution_candidates(confidence DESC);
```

---

## Compliance & Audit

```sql
-- ============================================================
-- COMPLIANCE OBLIGATIONS
-- ============================================================
CREATE TABLE compliance_obligations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    committee_id    UUID NOT NULL REFERENCES committees(id),
    jurisdiction_id UUID NOT NULL REFERENCES jurisdictions(id),
    obligation_type TEXT NOT NULL,
    due_date        DATE NOT NULL,
    status          TEXT NOT NULL DEFAULT 'upcoming',
    filing_id       UUID REFERENCES filings(id),
    details         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_obligations_committee ON compliance_obligations(committee_id);
CREATE INDEX idx_obligations_due ON compliance_obligations(due_date);

-- ============================================================
-- CONTRIBUTION LIMITS (reference data)
-- ============================================================
CREATE TABLE contribution_limits (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    jurisdiction_id UUID NOT NULL REFERENCES jurisdictions(id),
    election_cycle  INTEGER NOT NULL,
    contributor_type TEXT NOT NULL,
    recipient_type  TEXT NOT NULL,
    limit_amount    NUMERIC(12,2),
    limit_period    TEXT NOT NULL,
    effective_date  DATE NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (jurisdiction_id, election_cycle, contributor_type, recipient_type, limit_period)
);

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
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
) PARTITION BY RANGE (created_at);

CREATE INDEX idx_audit_org ON audit_log(organization_id);
CREATE INDEX idx_audit_entity ON audit_log(entity_type, entity_id);
CREATE INDEX idx_audit_date ON audit_log(created_at);
```

---

## Example: Graph Traversal Queries

```sql
-- ============================================================
-- 1. "Show me everyone connected to this donor within 2 hops"
-- ============================================================
WITH RECURSIVE network AS (
    -- Start from the donor's graph node
    SELECT
        gn.id AS node_id,
        gn.node_type,
        gn.caption,
        ge.edge_type,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    LEFT JOIN graph_edges ge ON ge.source_node_id = gn.id
    WHERE gn.source_table = 'contacts' AND gn.source_id = '<donor-uuid>'

    UNION ALL

    -- Traverse outgoing edges
    SELECT
        gn2.id,
        gn2.node_type,
        gn2.caption,
        ge2.edge_type,
        n.depth + 1,
        n.path || gn2.id
    FROM network n
    JOIN graph_edges ge2 ON ge2.source_node_id = n.node_id
    JOIN graph_nodes gn2 ON gn2.id = ge2.target_node_id
    WHERE n.depth < 2
      AND NOT (gn2.id = ANY(n.path))  -- Prevent cycles
)
SELECT DISTINCT node_id, node_type, caption, edge_type, depth
FROM network
ORDER BY depth, node_type;

-- ============================================================
-- 2. "Which committees share a treasurer?"
-- ============================================================
SELECT
    c1.caption AS committee_1,
    c2.caption AS committee_2,
    t.caption AS shared_treasurer
FROM graph_edges e1
JOIN graph_edges e2 ON e1.source_node_id = e2.source_node_id
    AND e1.target_node_id != e2.target_node_id
JOIN graph_nodes t ON t.id = e1.source_node_id
JOIN graph_nodes c1 ON c1.id = e1.target_node_id
JOIN graph_nodes c2 ON c2.id = e2.target_node_id
WHERE e1.edge_type = 'treasurer_of'
  AND e2.edge_type = 'treasurer_of'
  AND e1.organization_id = '<org-uuid>';

-- ============================================================
-- 3. "Trace the flow of an earmarked contribution"
-- ============================================================
-- Earmarked: Donor → Conduit (ActBlue) → Destination Committee
SELECT
    donor.caption AS donor_name,
    e1.edge_type AS step_1_type,
    (e1.properties->>'amount')::NUMERIC AS step_1_amount,
    conduit.caption AS conduit_name,
    e2.edge_type AS step_2_type,
    (e2.properties->>'amount')::NUMERIC AS step_2_amount,
    destination.caption AS destination_committee
FROM graph_nodes donor
JOIN graph_edges e1 ON e1.source_node_id = donor.id AND e1.edge_type = 'earmarked_through'
JOIN graph_nodes conduit ON conduit.id = e1.target_node_id
JOIN graph_edges e2 ON e2.source_node_id = conduit.id AND e2.edge_type = 'transferred_to'
JOIN graph_nodes destination ON destination.id = e2.target_node_id
WHERE donor.source_id = '<donor-uuid>';

-- ============================================================
-- 4. "Find donors who gave to opposing candidates"
-- (useful for opposition research / anomaly detection)
-- ============================================================
SELECT
    d.caption AS donor_name,
    c1.caption AS committee_1,
    cand1.caption AS candidate_1,
    c2.caption AS committee_2,
    cand2.caption AS candidate_2,
    (e1.properties->>'amount')::NUMERIC AS amount_1,
    (e2.properties->>'amount')::NUMERIC AS amount_2
FROM graph_nodes d
JOIN graph_edges e1 ON e1.source_node_id = d.id AND e1.edge_type = 'contributed_to'
JOIN graph_nodes c1 ON c1.id = e1.target_node_id
JOIN graph_edges a1 ON a1.source_node_id = c1.id AND a1.edge_type = 'authorized_by'
JOIN graph_nodes cand1 ON cand1.id = a1.target_node_id
JOIN graph_edges e2 ON e2.source_node_id = d.id AND e2.edge_type = 'contributed_to'
JOIN graph_nodes c2 ON c2.id = e2.target_node_id
JOIN graph_edges a2 ON a2.source_node_id = c2.id AND a2.edge_type = 'authorized_by'
JOIN graph_nodes cand2 ON cand2.id = a2.target_node_id
WHERE d.node_type = 'person'
  AND d.organization_id = '<org-uuid>'
  AND cand1.id != cand2.id;

-- ============================================================
-- 5. "Find potential prohibited-source connections"
-- (donor employed by company that has government contracts)
-- ============================================================
SELECT
    donor.caption AS donor_name,
    employer.caption AS employer_name,
    employer.properties->>'government_contractor' AS is_govt_contractor,
    (e_contrib.properties->>'amount')::NUMERIC AS contribution_amount,
    committee.caption AS recipient_committee
FROM graph_nodes donor
JOIN graph_edges e_employ ON e_employ.source_node_id = donor.id
    AND e_employ.edge_type = 'employed_by'
JOIN graph_nodes employer ON employer.id = e_employ.target_node_id
JOIN graph_edges e_contrib ON e_contrib.source_node_id = donor.id
    AND e_contrib.edge_type = 'contributed_to'
JOIN graph_nodes committee ON committee.id = e_contrib.target_node_id
WHERE employer.properties->>'government_contractor' = 'true'
  AND donor.organization_id = '<org-uuid>';

-- ============================================================
-- 6. "Aggregate fund flow through a JFC"
-- ============================================================
SELECT
    jfc.caption AS jfc_name,
    dest.caption AS destination_committee,
    SUM((e.properties->>'amount')::NUMERIC) AS total_transferred,
    COUNT(*) AS transfer_count
FROM graph_nodes jfc
JOIN graph_edges e ON e.source_node_id = jfc.id AND e.edge_type = 'transferred_to'
JOIN graph_nodes dest ON dest.id = e.target_node_id
WHERE jfc.source_id = '<jfc-committee-uuid>'
  AND jfc.node_type = 'committee'
GROUP BY jfc.caption, dest.caption
ORDER BY total_transferred DESC;
```

---

## Graph Sync Triggers

```sql
-- ============================================================
-- AUTO-SYNC: Create graph nodes when relational records are inserted
-- ============================================================

-- When a contact is created, create a graph node
CREATE OR REPLACE FUNCTION sync_contact_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_nodes (organization_id, node_type, caption, source_table, source_id, properties)
    VALUES (
        NEW.organization_id,
        CASE
            WHEN NEW.contact_type = 'individual' THEN 'person'
            WHEN NEW.contact_type IN ('corporation','llc','partnership') THEN 'company'
            WHEN NEW.contact_type IN ('pac','party_committee') THEN 'committee'
            ELSE 'person'
        END,
        NEW.display_name,
        'contacts',
        NEW.id,
        jsonb_build_object(
            'schema', CASE WHEN NEW.contact_type = 'individual' THEN 'Person' ELSE 'Organization' END,
            'name', NEW.display_name,
            'country', COALESCE(NEW.extended_data->>'country_code', 'us'),
            'state', NEW.state,
            'employer', NEW.employer,
            'occupation', NEW.occupation,
            'is_prohibited', NEW.is_prohibited_source
        )
    );
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_contact_graph_sync
    AFTER INSERT ON contacts
    FOR EACH ROW EXECUTE FUNCTION sync_contact_to_graph();

-- When a contribution is created, create a graph edge (donor → committee)
CREATE OR REPLACE FUNCTION sync_contribution_to_graph()
RETURNS TRIGGER AS $$
DECLARE
    v_donor_node_id UUID;
    v_committee_node_id UUID;
BEGIN
    SELECT id INTO v_donor_node_id FROM graph_nodes
    WHERE source_table = 'contacts' AND source_id = NEW.contact_id;

    SELECT id INTO v_committee_node_id FROM graph_nodes
    WHERE source_table = 'committees' AND source_id = NEW.committee_id;

    IF v_donor_node_id IS NOT NULL AND v_committee_node_id IS NOT NULL THEN
        INSERT INTO graph_edges (
            organization_id, source_node_id, target_node_id, edge_type,
            properties, weight, effective_date, source_record
        ) VALUES (
            NEW.organization_id,
            v_donor_node_id,
            v_committee_node_id,
            'contributed_to',
            jsonb_build_object(
                'schema', 'Payment',
                'amount', NEW.amount::TEXT,
                'currency', 'USD',
                'date', NEW.transaction_date::TEXT,
                'transaction_type', NEW.transaction_type,
                'contribution_id', NEW.id::TEXT,
                'is_itemized', NEW.is_itemized
            ),
            NEW.amount,
            NEW.transaction_date,
            'contribution:' || NEW.id::TEXT
        );
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_contribution_graph_sync
    AFTER INSERT ON contributions
    FOR EACH ROW EXECUTE FUNCTION sync_contribution_to_graph();

-- Similar triggers would be created for:
-- committees → graph_nodes (node_type='committee')
-- candidates → graph_nodes (node_type='person' with candidate properties)
-- disbursements → graph_edges (edge_type='disbursed_to')
-- committee-candidate links → graph_edges (edge_type='authorized_by')
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Identity & Multi-Tenancy | 3 | organizations, users, user_organization_roles |
| Reference Data | 2 | jurisdictions, contribution_limits |
| Committees & Candidates | 2 | committees, candidates |
| Contacts / Donors | 1 | contacts |
| Financial Transactions | 2 | contributions, disbursements |
| FEC Filing | 1 | filings |
| Compliance | 1 | compliance_obligations |
| Graph Layer | 3 | graph_nodes, graph_edges, entity_resolution_candidates |
| Audit | 1 | audit_log |
| **Total** | **16** | Compact relational core + dedicated graph layer |

---

## Key Design Decisions

1. **Graph layer is additive, not replacing.** The relational tables are fully functional on their own. The graph layer adds network-query capabilities without disrupting standard CRUD operations. Teams can ship the MVP without the graph layer and add it later.

2. **FollowTheMoney-compatible node properties.** Graph nodes store `schema`, `name`, `country`, and `topics` properties matching the FollowTheMoney entity schema. This enables direct export to OCCRP Aleph for investigative analysis without transformation.

3. **Trigger-based sync from relational to graph.** When a contact, committee, contribution, or disbursement is created in the relational tables, PostgreSQL triggers automatically create the corresponding graph nodes and edges. This eliminates dual-write application logic.

4. **Edge types are a closed vocabulary** (CHECK constraint) rather than free-form strings. This prevents edge-type proliferation and makes graph queries predictable. New relationship types require a schema migration, which is intentional -- each new edge type should be a deliberate design decision.

5. **Confidence scores on edges** enable AI-inferred relationships (entity resolution, prohibited-source inference) to coexist with known-fact relationships. Queries can filter by `confidence >= 0.9` to exclude low-confidence inferences.

6. **Entity resolution is a first-class table** rather than an ad-hoc process. AI-identified potential duplicates are stored in `entity_resolution_candidates` for human review. Approved matches become `same_as` edges in the graph, preserving both original nodes.

7. **Financial edges carry `weight`** (the monetary amount) as a top-level column for efficient aggregation queries. This avoids extracting the amount from JSONB properties in SUM/GROUP BY operations.

8. **Temporal edges** use `effective_date` and `expiry_date` to model relationships that change over time (e.g., a treasurer serving from 2025 to 2026). Graph queries can filter by time window to see the network "as of" a specific date.

9. **Cycle prevention in recursive CTEs** uses the `path` array to detect and skip already-visited nodes. This is essential for campaign finance networks where circular relationships exist (e.g., JFC → Committee A → JFC).

10. **The graph layer can be synced to Neo4j or Amazon Neptune** for production-scale deep traversals. The PostgreSQL graph tables serve as the authoritative store; the external graph DB is a read replica for complex analytics. For most campaign-scale networks (thousands of nodes, tens of thousands of edges), PostgreSQL recursive CTEs are sufficient.
