# FG-TIDA WG1 Deliverable 6 outline proposal

Deliverable 6 (charter): "Technical governance of trust domains with changing composition" (Technical Report). Outline due in Geneva, 26-27 January 2027. No contribution of its own yet (Henk Birkholz, WG1 list, 18 Dec 2026).

Proposed contribution: an outline section, or co-authorship of the outline, covering the accountability and records side of composition change. Author: Eshaan Jain, Independent Researcher.

## Why this fits, and where it does not overlap

Trust domains for agentic AI change composition in practice: agents are admitted, models and tools are substituted by suppliers, credentials are rotated or revoked, agents are suspended or removed. Each change is a governance event as much as a technical one. The outline proposed here covers who may decide each kind of change, what record of the decision is kept, and how Evidence and Attestation Results stay meaningful across the change. That is the author's existing lane (delegated action, decision records, accountable roles) applied to trust domain composition.

It does not overlap the claimed work: Deliverable 2 (requirements, Jia/Choo merged text with Zhao and Banga/Wu input), Deliverable 5 (Thales APX), the Chapter 04 white paper inputs, or the two open charter topics (location of an agent's platform; intermittent connectivity), for which Yunpeng Li volunteered an outline on 18 Dec 2026. It also stays inside the charter scope: technical governance of trust domains, not AI governance policy, which the charter excludes.

## Proposed outline structure

1. Composition change events: admission of an agent or operator; substitution of model, tool or data source; credential issuance, rotation and revocation; suspension; removal and exit, including return or destruction of records.
2. Decision rights: which role may approve each event type, at what threshold of materiality, and how that authority is itself evidenced.
3. Decision records for composition change: the minimum record for each event (what changed, who approved, under which authority, on what evidence), and record integrity over time.
4. Continuity of attestation across change: which prior Evidence and Attestation Results remain valid after each event type, which must be refreshed, and how relying parties learn that composition changed.
5. Accountable roles: named accountable official for the domain and for each member agent; escalation and suspension routes that do not depend on the agent being suspended.
6. Interfaces: inputs from Deliverable 1 (challenges) and Deliverable 3 (architecture model); requirements handed to Deliverable 2; terminology aligned with WG0.

## Sources

E. Jain, "Procurement and commissioning of agentic AI in city DPI: governance safeguards for the DPI lifecycle", U4SSC WG1 contribution DOC010, November 2026 (commissioning items include substitution notice, material-change evaluation, exit and record return). A. Chaudhary and E. Jain, "CAIRA: Governance-First Reference Architecture Toward Trustworthy Agentic AI in Enterprise CRM", BCS SGAI-26, Springer LNCS 17245, 2026. Candidate terms proposed to FG-TIDA WG0, December 2026.
