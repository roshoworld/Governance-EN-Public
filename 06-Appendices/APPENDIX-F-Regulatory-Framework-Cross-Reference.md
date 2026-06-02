# APPENDIX F: REGULATORY FRAMEWORK CROSS-REFERENCE

## EU AI Act Alignment

### Article 9: Risk Management System

**Requirement:** High-risk AI systems must have a risk management system that identifies and mitigates risks throughout lifecycle.

**DHG Implementation:**
- Entropy scoring identifies risks continuously
- Thresholds enforce mitigation
- Evidence generation documents identification and mitigation
- Lifecycle coverage: deployment through decommissioning

**Evidence for Compliance:** Authorization Evidence Packs for every high-entropy decision show risk was identified, measured, and mitigated through governance gate.

### Article 12: Record-Keeping

**Requirement:** Organizations must keep records of all high-risk AI decisions.

**DHG Implementation:**
- Sentinel generates AEPs for high-entropy decisions
- AEPs are archived in S3 Object Lock (7-year retention)
- Records include: decision, entropy, policy, approval, timestamp, signature

**Evidence for Compliance:** Complete, timestamped, signed records of every high-risk decision.

### Article 14: Human Oversight

**Requirement:** High-risk AI systems must have effective human oversight.

**DHG Implementation:**
- High-entropy decisions routed to approval authority before execution
- Authority has full context: decision, consequences, entropy, policy
- Authority makes informed decision to approve or deny

**Evidence for Compliance:** Approval records showing human reviewed and authorized each high-risk decision.

### Article 17: Quality Management

**Requirement:** Documented governance and quality management throughout lifecycle.

**DHG Implementation:**
- Charter Store documents policies
- Drift Score measures governance accuracy
- Ontology represents current state
- Evidence shows governance applied

**Evidence for Compliance:** Complete documentation of governance approach and audit trail proving it was applied.

## EU DORA Article 17 Alignment

### Requirement: ICT Change Governance

"Significant ICT changes" (including AI decisions) must be preceded by evidence of proper governance.

**DHG Alignment:**
- Pre-execution evidence (AEP) proves governance was evaluated before decision executed
- HSM signatures prove evidence is valid
- Policy verification proves correct Charter Store was in force
- Approval evidence proves authority approved

**Evidence for Compliance:** Pre-execution Authorization Evidence Pack for every significant ICT change. Independently verifiable.

## NIST AI Risk Management Framework Alignment

| NIST Framework Component | DHG Implementation |
|---|---|
| **Map:** Know the scope of AI impact | Entropositive Ontology maps all AI systems and dependencies |
| **Identify:** Identify AI risks | Entropy quotient identifies decision risks structurally |
| **Govern:** Govern AI with policies | Charter Store codifies governance policies |
| **Measure:** Measure AI risk and performance | Drift Score measures governance accuracy |
| **Manage:** Manage AI risks through controls | Thresholds and gates enforce governance controls |

## MAS FEAT (Singapore) Alignment

### Requirement: Accountability and Transparency

Financial institutions must be able to trace decisions to policies and authority.

**DHG Alignment:**
- Custody chain from decision to authorization
- Ontology shows decision context
- Policy shows governance rules
- Approval shows authority authorization
- Evidence shows complete chain

**Evidence for Compliance:** Complete audit trail from decision through authorization showing governance applied.

## SEC AI Governance Guidance (Emerging)

The U.S. Securities and Exchange Commission has issued guidance on AI governance (2024-2025).

**SEC Requirement (Emerging):** Organizations must disclose AI governance approach and demonstrate governance is applied.

**DHG Alignment:**
- Governance approach is clearly defined
- Evidence demonstrates governance is applied
- Metrics show governance effectiveness
- Drift Score shows governance is maintained

**Evidence for Compliance:** Documentation of governance approach + evidence of application + ongoing measurement.

## Mapping by Decision Type

Different decision types trigger different regulatory frameworks.

### Financial Decisions

| Decision Type | Applicable Framework | DHG Evidence |
|---|---|---|
| Loan approval | EU AI Act Art. 9, DORA Art. 17, MAS FEAT | AEP showing entropy evaluation, policy applied, approval granted |
| Trading | EU AI Act Art. 9, DORA Art. 17 | Complete entropy history for decision |
| Pricing | EU AI Act Art. 9, NIST Framework | Entropy calculation and policy compliance |

### Data Decisions

| Decision Type | Applicable Framework | DHG Evidence |
|---|---|---|
| PII Processing | EU AI Act Art. 9, GDPR | Ontology shows data classification, gate decision respects classification |
| Data Deletion | EU AI Act Art. 9, GDPR | AEP shows deletion was authorized under policy |
| Data Export | EU AI Act Art. 9, GDPR | Gate shows encryption requirement enforced |

### Operational Decisions

| Decision Type | Applicable Framework | DHG Evidence |
|---|---|---|
| System Deployment | DORA Art. 17, NIST Framework | AEP shows change was evaluated and approved |
| Configuration Change | DORA Art. 17 | Evidence shows change governance was applied |
| Access Control Change | DORA Art. 17, Security Standards | Gate shows approval authority was verified |

## Multi-Framework Compliance Example

Consider a single decision type: "AI system makes credit limit decision for customer."

**Applicable Frameworks:**
1. EU AI Act (Art. 9: risk management, Art. 14: human oversight)
2. DORA Article 17 (significant ICT change governance)
3. GDPR (personal data processing)
4. National financial regulation (credit decisions)

**DHG Evidence Satisfies All:**

The single Authorization Evidence Pack (AEP) generated for the decision includes:

1. **EU AI Act Art. 9:** Entropy calculation shows risk was identified and measured
2. **EU AI Act Art. 14:** Approval routing shows human oversight authority was involved
3. **DORA Art. 17:** Pre-execution AEP proves governance was applied before decision executed
4. **GDPR:** Ontology classification shows PII was recognized and gate decision respected data protection
5. **Financial Regulation:** Policy verification shows governance policies were consistent with regulatory requirements

Single evidence provides compliance proof across all applicable frameworks.

## Regulatory Audit Scenario

### Regulator Audit Request

A financial regulator audits the organization: "Provide evidence that all high-risk AI decisions from January-June 2026 were governed in accordance with Article 9 (risk management) and Article 17 (quality management)."

### DHG Response

Organization queries evidence archive:

```
SELECT aep FROM evidence_archive
WHERE decision_classification = 'high_risk'
  AND decision_timestamp BETWEEN '2026-01-01' AND '2026-06-30'
ORDER BY decision_timestamp
```

Result: 12,847 Authorization Evidence Packs matching criteria.

Organization provides:
1. **Summary report:** Breakdown of decisions by type, approval status, entropy distribution
2. **Sample evidence:** 100 random AEPs showing complete evidence (decision, entropy calculation, policy, approval, signature)
3. **Metrics:** Drift Score trends, approval success rate, false positive rate
4. **Methodology documentation:** How entropy is calculated, how policy is applied, how approval is routed

### Regulator Verification

Regulator selects 20 AEPs for deep verification:

1. **Signature verification:** Are cryptographic signatures valid?
2. **Hash verification:** Are embedded hashes correct?
3. **Entropy recalculation:** Regulator re-calculates entropy quotient from provided ontology and decision specification. Does it match AEP?
4. **Policy verification:** Regulator loads Charter Store version from provided archive. Does policy support gate decision shown in AEP?
5. **Timeline verification:** Is AEP timestamp before decision execution timestamp?

All 20 spot-checked AEPs pass verification.

**Regulator Conclusion:** "Organization has demonstrated systematic governance of high-risk AI decisions. Evidence is complete, independently verifiable, and consistent with Article 9 and Article 17 requirements."

## Regulatory Advantage: Pre-Execution vs. Post-Hoc

Organizations using traditional post-hoc governance have a regulatory disadvantage:

**Traditional:** "We log AI decisions and review them afterward to ensure they followed policy."
- Regulator skeptical: "But the decision already executed. How was governance a constraint?"

**DHG:** "We generate evidence before decisions execute. Authorization Evidence Packs prove governance was applied as precondition."
- Regulator satisfied: "Governance was structural constraint, not post-hoc documentation."

## Summary

DHG satisfies every major regulatory framework because it provides evidence-based proof of governance:

- **EU AI Act:** Covers risk management, human oversight, quality management
- **DORA:** Covers ICT change governance with pre-execution evidence
- **NIST Framework:** Covers mapping, identifying, governing, measuring AI
- **MAS FEAT:** Covers accountability and transparency
- **GDPR:** Covered through data classification in ontology
- **Sector-specific regulations:** Covered through charter store policy customization

Single governance approach satisfies multiple regulatory frameworks simultaneously. This is why early adoption is strategically advantageous. Organizations with proven governance infrastructure are ahead of the regulatory curve.
