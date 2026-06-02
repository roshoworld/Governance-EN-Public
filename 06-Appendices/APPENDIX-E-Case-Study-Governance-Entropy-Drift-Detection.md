# APPENDIX E: CASE STUDY – GOVERNANCE ENTROPY DRIFT DETECTION

## Scenario: Financial Services Organization, 18-Month Drift

A mid-size financial services organization (1,200 employees, €500M annual revenue) deployed governance infrastructure in January 2025. Initial governance was effective. But over 18 months, governance drifted invisibly. By June 2026, the organization's governance entropy gap had reached critical levels.

This case study documents the drift vectors, how they accumulated, consequences that resulted, and how entropy scoring would have detected the problem nightly.

## Timeline: The 18-Month Drift

### January 2025: Initial Governance Deployment

Organization deploys Sentinel and Entropositive Ontology v1.0:

- 94% ontology coverage
- Entropy thresholds calibrated conservatively
- Charter Store v1.0.0 in place
- Authority structure mapped
- Drift score: 0.08 (green, excellent)

### April 2025: First Drift Vector - Personnel Changes

Over three months, three key governance stakeholders leave:
- Chief Governance Officer (retirement)
- Principal DBA (moves to competitor)
- Compliance Officer (family relocation)

Replacements are hired but:
- Replacements lack historical context (why were thresholds set this way?)
- Replacements are less engaged (new to organization)
- Institutional knowledge departs with departing employees

**Governance impact:** Authority domain mapping becomes inaccurate (who has authority is still the same roles, but people in those roles are different and less experienced).

**Drift score:** Increases to 0.12 (still green, but elevated).

### July 2025: Second Drift Vector - Volume Compression

Organization expands AI usage. Decision volumes increase:
- January 2025: 200 significant decisions per day
- July 2025: 2,000 significant decisions per day

Approval gates that worked for 200 decisions per day create bottlenecks for 2,000 decisions per day.

Approvers are overwhelmed. Approval latency grows:
- January: 2 hours average approval latency
- July: 16 hours average approval latency

Business pressure mounts. Operations team asks: "Can we raise thresholds to reduce approval volume?"

Governance team is understaffed. Charter Store v1.0.0 thresholds are never formally reviewed. Informally, approvers start approving decisions that technically would require escalation, with the reasoning: "It's probably fine."

**Governance impact:** Thresholds are no longer being enforced (they exist in Charter Store, but are not consistently applied in practice).

**Drift score:** Increases to 0.28 (amber threshold, review needed).

### October 2025: Third Drift Vector - Tool Updates

The organization updates its primary AI system (the recommendation engine that drives 30% of decisions):

- New version added image analysis capability
- New version added multi-language support
- New version changed decision latency from 500ms to 50ms

Ontology is not updated. The ontology still says the recommendation engine can "classify text and make routing decisions." The updated version can also "analyze images and recognize faces in images."

New capability creates new decision types that are not in the ontology. Entropy scoring cannot evaluate decisions using the new capabilities because the ontology does not represent them.

A decision using the new image analysis capability falls through: entropy calculation returns null (capability not in ontology). Sentinel treats it as unknown and applies default gate (deny). But business users override this: "This is just the normal system, use it." Decisions execute without governance.

**Governance impact:** Ontology gap creates governance blind spot for new capabilities.

**Drift score:** Increases to 0.34 (amber, rising).

### December 2025: Fourth Drift Vector - Workflow Extension

Teams using the AI system find new applications:
- Marketing uses recommendation engine for customer segmentation
- Product uses it for feature prioritization
- Operations uses it for resource allocation

Each use case is locally reasonable. No one is deliberately circumventing policy. But cumulatively, scope of AI system expands far beyond its original design.

Authority structure was designed for "recommendation engine makes routing decisions." It was not designed for "recommendation engine makes decisions affecting resource allocation across the organization."

Yet there is no formal review of authority expansion. Expansion happens through usage.

**Governance impact:** Authority structure becomes misaligned with actual decision scope.

**Drift score:** Increases to 0.42 (amber, significant).

### March 2026: Fifth Drift Vector - Policy Erosion

Charter Store v1.0.0 is reviewed. Team notes that initial thresholds seem "too conservative." Rather than formally update the Charter Store (which requires going through governance process), team members quietly suggest to approvers: "These thresholds were probably set too low."

Charter Store version is never updated. But Charter Store version 1.0.0 is no longer being applied consistently. Approvers interpret thresholds loosely.

**Governance impact:** Charter Store policies are no longer enforced (exist on paper, not in practice).

**Drift score:** Increases to 0.52 (red, critical).

### June 2026: The Incident

In early June 2026, an incident occurs. The recommendation engine (now expanded far beyond its original scope, updated with new capabilities, operated under governance that has drifted) makes a series of automated decisions that:

1. Recommend allocation of resources to a project that has not been approved
2. Result in a project starting without budget authorization
3. Cascade: Project hires contractors, incurs costs, commits organization to spending

The incident: €2.5M in unbudgeted spending before anyone notices.

Immediate investigation reveals:
- "How did this happen? This decision should have required approval."
- "Why wasn't it approved?"
- "Our governance should have caught this."

Incident post-mortem identifies the four drift vectors:
1. Personnel changes eroded institutional knowledge
2. Volume compression created approval bottlenecks
3. Tool updates created ontology gaps
4. Workflow extension expanded scope beyond governance
5. Policy erosion made Charter Store guidance ignored

## How Entropy Scoring Would Have Detected Drift

If the organization had maintained continuous entropy drift measurement (Drift Score nightly monitoring), the drift would have been visible and actionable.

### Drift Score Daily Readings

**January 2025:** Drift Score = 0.08 (green) — Governance accurate
**April 2025:** Drift Score = 0.12 (green) — Minor drift, within tolerance
**July 2025:** Drift Score = 0.28 (amber) — ALERT: Governance accuracy declining
  - Alert: "Approval latency >8 hours detected. Consider threshold adjustment."
**October 2025:** Drift Score = 0.34 (amber) — ALERT: Drift accelerating
  - Alert: "Unknown entity in entropy calculation detected. Ontology gap. Add entity immediately."
**December 2025:** Drift Score = 0.42 (amber) — CRITICAL: Drift serious
  - Alert: "Authority scope mismatch detected. Authority structure should be reviewed."
**March 2026:** Drift Score = 0.52 (red) — CRITICAL: Governance separation from reality
  - Alert: "Charter Store version mismatch. Decisions are not following current policies. Immediate review required."
**June 2026:** Drift Score would have been >0.70 (critical)
  - Alert: "Governance is substantially inaccurate. Recommendation: halt high-entropy decisions until governance is corrected."

### Corrective Actions Based on Drift Score

**At July 2025 (Drift Score 0.28):**
- Review: Why is approval latency high?
- Action: Either raise thresholds formally (through Charter Store update) or add more approvers
- Prevents: Volume compression drift from continuing

**At October 2025 (Drift Score 0.34):**
- Alert: Unknown entity in entropy calculation
- Action: Immediately identify the unknown entity, add to ontology
- Investigation reveals: Recommendation engine has new capabilities
- Action: Update ontology to include image analysis, multi-language support
- Prevents: Tool update drift from creating governance blind spot

**At December 2025 (Drift Score 0.42):**
- Review: Authority structure scope mismatch
- Investigation reveals: Recommendation engine scope has expanded to resource allocation
- Action: Either restrict system scope back to original design or expand authority structure to match new scope
- Prevents: Workflow extension drift from creating uncontrolled scope

**At March 2026 (Drift Score 0.52):**
- Critical alert: Charter Store policies are not being followed
- Investigation reveals: Approvers are using loose interpretation, thresholds not enforced
- Action: Either enforce Charter Store v1.0.0 strictly or formally update Charter Store
- Prevents: Policy erosion from continuing

**At June 2026:**
- If drift had been detected and corrected in March, the incident would not have occurred
- If drift had been allowed to continue, the critical drift alert would have been so severe that decision-making would be halted until governance was fixed

## Key Learning: Drift Is Inevitable Without Measurement

The organization's core mistake was not that governance drifted. Drift is inevitable in organizational systems—it is entropy. The mistake was not measuring drift.

With measurement:
- Drift is visible nightly
- Corrective action triggers automatically
- Drift accelerates are detected immediately
- Governance is self-correcting

Without measurement:
- Drift is invisible
- Corrective action never happens
- Drift accelerates unnoticed
- Governance silently separates from reality

## The Financial Impact

The €2.5M incident was preventable:

**Incident cost:** €2.5M direct spending + €500K investigation + €1M reputation + €2M regulatory investigation = €6M total

**Prevention cost (measuring drift):** ~€100K/year in monitoring infrastructure and governance team labor

**ROI of drift monitoring:** Prevented one incident in 18 months, prevented 60x cost of monitoring infrastructure.

Even one prevented incident justifies the investment in continuous drift measurement.

## Conclusion

This case study demonstrates why Drift Score is essential, not optional. Governance that is not measured drifts invisibly. Governance that is measured self-corrects.

Organizations deploying governance must commit to measuring drift nightly. The measurement is the governance. Without measurement, governance is compliance theater.
