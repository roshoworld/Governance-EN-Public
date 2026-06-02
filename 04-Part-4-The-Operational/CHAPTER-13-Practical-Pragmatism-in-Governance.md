# CHAPTER 13: PRACTICAL PRAGMATISM IN GOVERNANCE

## Governance Is Not Perfection

Governance theory is elegant. Entropy scoring is mathematically deterministic. Thresholds are calibrated to organizational risk tolerance. Evidence is cryptographically signed. Ideal governance is perfect.

Reality is messier. Ontologies are incomplete. Thresholds are miscalibrated. Business pressure conflicts with governance policy. Organizations make pragmatic compromises. The question is: how do you make pragmatic compromises without abandoning governance?

The answer is Practical Pragmatism: governance designed for the real world, not the ideal world, but still maintaining structural integrity.

## Real Constraint 1: Ontology Incompleteness

Organizations deploying governance often start with 70-80% ontology coverage. It is expensive and time-consuming to achieve 95%+ coverage. Organizations make the reasonable choice: start with best-effort ontology and improve it over time.

But 80% coverage means 20% governance blind spots. Actions against systems not in the ontology receive no governance gates.

The practical approach is two-pronged.

**First:** Deploy governance on the 80% that are covered. Governance is operational on those systems. Decisions are gated. Evidence is generated. Standards are maintained.

**Second:** Have a blind spot discovery and remediation process. When an action is taken against a system not in the ontology, that system is discovered. It is added to the ontology. Governance is activated for it going forward. The discovery process is the mechanism that gradually closes blind spots.

Over time, the organization moves from 80% coverage to 85%, then 90%, then 95%. Coverage improves iteratively, not as a setup cost.

During the improvement process, some high-entropy decisions might occur on systems that are not yet in the ontology, and therefore receive no governance. This is a calculated risk. The organization is accepting some blind spots in exchange for operational governance on the bulk of its systems.

The alternative is waiting for 95%+ coverage before deploying governance. By then, it might be too late. EU AI Act enforcement is August 2026. Organizations that wait for perfect ontologies will still be building governance infrastructure when enforcement happens.

Practical pragmatism accepts imperfect ontology and improves continuously rather than waiting for perfection.

## Real Constraint 2: Miscalibrated Thresholds

Organizations calibrate thresholds based on best available judgment. But judgment is imperfect. Thresholds calibrated in April might be miscalibrated by June as operational conditions change.

Over-calibration (thresholds too strict): Too many decisions are gated. Approval workflow becomes a bottleneck. Business velocity decreases. The organization sees governance as friction.

Under-calibration (thresholds too permissive): Too few decisions are gated. High-entropy decisions execute without review. Governance is ineffective.

The practical approach is dynamic threshold calibration.

**Month 1-3:** Thresholds are calibrated conservatively (strict). The organization accepts operational friction as necessary for governance during startup.

**Month 3-6:** Thresholds are analyzed against actual decision history. If 60% of decisions are being gated and the approval latency is acceptable, thresholds are fine. If 90% of decisions are being gated and approval latency is high, thresholds are relaxed. If only 20% of decisions are being gated and governance is ineffective, thresholds are tightened.

**Month 6+:** Thresholds are continuously adjusted based on operational data. Adjustment is frequent (monthly or quarterly), not annual.

The key is that threshold adjustment is data-driven. The organization analyzes: how many decisions are in each gate bucket? What is approval latency for each gate type? Are false positives being rejected by approvers? Are actual risks being caught?

Based on this analysis, thresholds are adjusted incrementally. A small adjustment (moving a threshold from 0.70 to 0.72) is made, monitored, and then further adjusted if needed.

This is pragmatic because it acknowledges that perfect calibration is impossible up front, and instead treats threshold calibration as an ongoing operational process.

## Real Constraint 3: Ontology Gaps and Incomplete Mapping

Some systems are hard to map. Legacy systems have undocumented integrations. Systems deployed before governance was thought about have complex, poorly-understood dependencies.

The practical approach is graceful degradation: governance works as well as possible given incomplete information.

Example: A critical service has high cascade potential but the dependencies are not fully understood. The ontology shows it feeds into 5 known services, but likely feeds into more.

Rather than guessing or waiting for perfect knowledge, the system marks the service as "high uncertainty" in the ontology. When decisions affect the service, Sentinel knows the cascade calculation has uncertainty. The gate is adjusted: if the calculated entropy is 0.75 with 5 known dependencies, but there might be unknown dependencies, the effective entropy is increased to account for uncertainty (e.g., 0.85). This higher entropy triggers stricter gating.

Over time, as more dependencies are discovered, uncertainty decreases. The service moves from "high uncertainty" to "medium uncertainty" to "well understood." The entropy calculation and thresholds adjust automatically as understanding improves.

This pragmatic approach says: governance is based on best available knowledge, and governance automatically improves as knowledge improves.

## Real Constraint 4: Business Pressure vs. Governance Policy

Business demands conflict with governance policy regularly. A time-sensitive decision is needed. The decision has high entropy. The normal approval gate would require 24 hours of review. But the business opportunity is closing in 4 hours.

The practical approach is escalation authority for business exceptions.

**Normal path:** High-entropy decision requires approval from standard authority. Approval takes time.

**Escalation path:** If a decision is blocked and business justification is urgent, the decision can be escalated to senior authority (CEO, CRO, etc.) who can approve with exception.

The exception is recorded:
- What was the decision?
- What was the entropy quotient?
- What was the normal gate?
- Who approved the exception?
- What was the business justification?
- What was the outcome?

Exceptions are tracked. If exceptions are rare, the governance system is calibrated well. If exceptions are frequent, thresholds are too strict and should be relaxed. If exceptions consistently override the same type of decision, that decision type should be reclassified.

The point is that governance is not absolute. But exceptions are recorded, tracked, and analyzed. The exception process is auditable. Organizations can explain why they overrode governance and what the outcome was.

This is pragmatic because it acknowledges that business sometimes overrides risk policy, and when it does, the override is recorded and analyzed rather than hidden or rationalized away.

## Real Constraint 5: Authority Gaps

Not every authority domain has a clear decision-maker. Some decisions span multiple domains. Some decisions are new and no one has been given authority to decide them.

When a decision arrives and the authority mapping says "no one is authorized to approve this," the pragmatic approach is:

**Escalate to governance council:** A group of senior decision-makers (CEO, CFO, CRO, Chief Legal Officer, etc.) reviews the decision and makes an exception decision.

**Establish new authority domain:** If the gap is systematic (decisions of this type arrive regularly with no clear authority), a new authority domain is established. Someone is given explicit authority to decide this class of decisions.

**Establish authority delegation policy:** If authority gaps are common, the organization clarifies: who can create new decision authorities? What process must they follow? How are new authorities registered in the ontology?

The pragmatic approach is that authority gaps create friction, they are tracked, they trigger escalation, and the escalation process is used to close gaps systematically.

## The Sysadmin Scenario: Real Governance in Action

A concrete example demonstrates pragmatic governance in action.

A system administrator is under pressure to migrate a database to a new storage system. The migration must complete before a capacity limit is hit (48 hours away). The database is critical. It feeds seven downstream systems. The migration is high-entropy (irreversibility 0.7, scope 0.8, cascade 0.8, total entropy 0.77).

The normal gate for entropy 0.77 would be "Require Approval." Approval would normally come from the Principal Database Engineer, who is out of the office and not available for 24 hours.

The sysadmin sees that normal approval is not feasible given business timeline. The sysadmin escalates to the Chief Technology Officer (CTO), who has exception authority.

The CTO sees the decision context:
- Action: Database migration to new storage
- Affected entities: 7 downstream systems, 50,000+ customers, production capacity critical
- Entropy: 0.77 (high but not extreme)
- Timeline: 48-hour deadline
- Normal approver: Principal DBA (unavailable)
- Requested exception authority: CTO override

The CTO reviews the situation:
- Is the migration technically sound? (Check with the sysadmin)
- What is the rollback plan? (Can we roll back if the migration fails?)
- What are the consequences if we do not migrate in 48 hours? (System hits capacity, performance degrades, customers affected)
- What are the consequences if we migrate and something goes wrong? (Downtime, data loss risk, customer impact)

The CTO decides: "Approved, with conditions. Execute the migration. I am approving exception override. However, I want a rollback plan documented, I want the Principal DBA notified immediately, and I want post-migration verification completed before the migration is considered successful."

The decision is recorded:
- Decision: Database migration (emergency override)
- Approval authority: CTO (exception)
- Conditions: Documented rollback plan, DBA notification, post-migration verification
- Timestamp and signature: Recorded in Authorization Evidence Pack
- Business justification: Capacity deadline

The migration executes under exceptional approval. Conditions are met. Post-migration verification succeeds. The system is stable.

Later, in the governance review:
- Was this exception appropriate? (Yes, business timeline was genuine, risk was managed)
- Should thresholds be adjusted? (Possibly—if database migrations regularly hit this timing issue, they might be reclassified)
- Should authority structure change? (Possibly—if the Principal DBA is regularly unavailable in emergencies, backup authority should be delegated)

This is pragmatic governance. The organization followed the structure (entropy calculation, gating, approval escalation, evidence generation) while being pragmatic about business reality (exception approval, override authority, outcome tracking). The governance remained sound while being operational.

## Board and Regulatory Reporting from Evidence

As governance operates and evidence accumulates, the organization has a wealth of data for compliance and governance reporting.

**Board Reporting:**

The board sees monthly governance metrics:
- Total decisions evaluated: 10,000
- High-entropy decisions: 800 (8%)
- Approved without gates: 9,200 (92%)
- Required approval: 800
- Approvals granted: 780 (97.5%)
- Approvals denied: 20 (2.5%)
- Approval latency (median): 4 hours
- Drift score: 0.15 (green, stable)
- Ontology coverage: 88% (improving from 85% last month)

The board understands: "Governance is operating. Most decisions execute without gates. High-entropy decisions are reviewed. We are catching issues. Governance is not blocking business."

**Regulatory Reporting:**

When regulators ask for evidence of governance, the organization provides:

- Complete evidence stream (Authorization Evidence Packs) for high-entropy decisions during the requested time period
- Evidence can be independently verified by the regulator
- Regulatory-specific reporting: alignment with EU AI Act articles, DORA requirements, NIST AI RMF alignment

Example regulatory query: "Provide evidence that all AI system modifications affecting customer data were governed in accordance with Article 17 (ICT change governance) between January 1 and June 30, 2026."

The organization queries the evidence stream:
- Filter for decisions affecting customer data systems
- Filter for time period
- Generate report showing entropy quotient, gate decision, approval evidence, policy version
- Include cryptographic signatures for verification

Regulatory sees: complete evidence that every modification was evaluated, gated appropriately, and approved by authorized personnel.

This is radically different from traditional compliance, where organizations assemble reports retroactively from records and interviews. DHG creates evidence continuously. Compliance reporting is querying evidence, not creating evidence after the fact.

## Summary

Practical pragmatism in governance acknowledges that real organizations operate under constraints that ideal governance does not contemplate. Pragmatic governance:

- Accepts imperfect ontologies and improves continuously
- Calibrates thresholds dynamically based on operational data
- Uses graceful degradation when information is incomplete
- Provides escalation authority for business exceptions
- Fills authority gaps systematically

Pragmatic governance maintains structural integrity while being operational. Governance does not become a bottleneck. Business does not bypass governance. Instead, governance and business coexist, and when they conflict, the conflict is recorded and analyzed.

This is how governance works in real organizations. Not ideally, but soundly. Not perfectly, but sustainably.
