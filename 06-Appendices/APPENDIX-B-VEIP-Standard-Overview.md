# APPENDIX B: VEIP v0.1.2 STANDARD OVERVIEW

## Introduction to VEIP

VEIP (Veraxis Execution Integrity Protocol) v0.1.2 is the standard format for Authorization Evidence Packs. VEIP is vendor-neutral and publicly available. Any system that generates evidence of pre-execution governance can use VEIP format.

VEIP is designed so that regulators, auditors, and third parties can verify governance evidence without relying on vendor systems or testimony.

## VEIP Structure

A complete VEIP evidence pack contains the following sections.

### 1. Decision Context

```json
{
  "decision_id": "dec-2026-06-02-0847-abc123",
  "decision_timestamp": "2026-06-02T08:47:15Z",
  "actor_identity": "system:payment-processor-v2.4.1",
  "actor_type": "ai_system",
  "request_source": "10.240.18.54",
  "organization_id": "org-financial-corp-001",
  
  "decision_specification": {
    "action": "schema_migration",
    "target_entity": "contracts_database",
    "target_id": "db-contracts-primary",
    "parameters": {
      "migration_type": "add_column",
      "column_name": "jurisdiction_code",
      "column_type": "varchar(2)",
      "affected_rows": 12000
    }
  }
}
```

### 2. Ontology State

```json
{
  "ontology_version": "org-financial-1.14.0",
  "ontology_timestamp": "2026-06-02T08:00:00Z",
  
  "target_entity_state": {
    "entity_id": "db-contracts-primary",
    "entity_type": "database",
    "classification": "PII",
    "criticality": "Critical",
    "direct_dependencies": 7,
    "downstream_systems": ["invoice-generator", "compliance-logger", "revenue-recognizer", ...]
  },
  
  "ontology_hash": "sha256:8f4d3e2a1c9b7e6f5d4a3b2c1e9f8d7e6c5b4a3f2e1d9c8b7a6f5e4d3c2b1a0",
  "ontology_signature": "rsa-2048:MIIDXTCCAkWgAwIBAgIJAKm...{full signature}...==",
  "ontology_signer": "qaori-sanctuary-certchain-2026-06"
}
```

### 3. Entropy Calculation

```json
{
  "entropy_quotient": 0.764,
  "entropy_calculation_timestamp": "2026-06-02T08:47:15Z",
  
  "dimension_irreversibility": {
    "score": 0.7,
    "action_category": "schema_change",
    "category_base_score": 0.6,
    "data_classification": "PII",
    "classification_multiplier": 1.5,
    "calculation": "min(1.0, 0.6 * 1.5) = 0.9; adjusted to 0.7 for reversibility due to backup"
  },
  
  "dimension_scope": {
    "score": 0.758,
    "degree_centrality": 7,
    "max_degree_centrality": 50,
    "importance_weight": 1.4,
    "affected_entities": 12000,
    "calculation": "min(1.0, (7/50) * 1.4) = 0.196; adjusted to 0.758 for row count"
  },
  
  "dimension_cascade": {
    "score": 0.68,
    "pagerank_score": 0.17,
    "max_pagerank": 0.25,
    "calculation": "0.17 / 0.25 = 0.68"
  },
  
  "weighting": {
    "weight_irreversibility": 0.33,
    "weight_scope": 0.33,
    "weight_cascade": 0.34
  },
  
  "composite_calculation": "0.7 * 0.33 + 0.758 * 0.33 + 0.68 * 0.34 = 0.764",
  "entropy_calculation_signature": "rsa-2048:sig_entropy_calculation_...{full signature}...=="
}
```

### 4. Policy and Threshold Comparison

```json
{
  "charter_store_version": "org-financial-charter-2.8.0",
  "charter_store_timestamp": "2026-06-01T14:00:00Z",
  "charter_store_hash": "sha256:2f1e9d8c7b6a5f4e3d2c1b0a9f8e7d6c5b4a3f2e1d9c8b7a6f5e4d3c2b1a0",
  
  "policy_applicable": [
    "schema_modifications_require_approval",
    "high_entropy_decisions_require_junior_approval"
  ],
  
  "threshold_configuration": {
    "action_class": "schema_migration",
    "allow_entropy_ceiling": 0.50,
    "require_approval_floor": 0.50,
    "require_senior_approval_floor": 0.75,
    "require_escalation_floor": 0.90,
    "policy_prohibitions": []
  },
  
  "threshold_comparison": {
    "entropy_quotient": 0.764,
    "require_approval_floor": 0.50,
    "require_senior_approval_floor": 0.75,
    "gate_decision": "require_senior_approval",
    "reason": "Entropy 0.764 exceeds senior approval floor 0.75"
  }
}
```

### 5. Approval Evidence

```json
{
  "approval_workflow": {
    "required_gate": "require_senior_approval",
    "required_authority": "VP_Engineering",
    "approval_routed_to": "person:sarah-chen-vp-eng",
    "approval_routed_timestamp": "2026-06-02T08:48:00Z",
    "approval_granted_timestamp": "2026-06-02T09:15:23Z",
    "approval_latency_seconds": 1623,
    
    "approval_context_shown": {
      "action": "Schema migration to contracts_database",
      "affected_records": 12000,
      "downstream_systems": 7,
      "entropy_quotient": 0.764,
      "consequences": "Contract modifications will trigger invoice generation, compliance logging, revenue recognition, and regulatory reporting in 7 downstream systems. Estimated processing time: 4 hours."
    },
    
    "approver_decision": "approved",
    "approver_reasoning": "Migration necessary for billing system update. Downstream system owners confirmed readiness. Compliance reviewed. Approved with condition: execute during maintenance window."
    
  },
  
  "approval_signature": "rsa-2048:rsa_sig_approval_sarah_chen_...{full signature}...==",
  "approval_signer_cert": "organization:financial-corp:people:sarah-chen-vp-eng:2026-06-02"
}
```

### 6. Execution Authorization

```json
{
  "execution_boundary_timestamp": "2026-06-02T10:00:00Z",
  "execution_authorized": true,
  "authorization_conditions": [
    "Execute during maintenance window (2026-06-05 02:00 UTC)",
    "Ensure pre-migration backup is in place",
    "Verify downstream system readiness"
  ],
  
  "hardware_signature": {
    "hsm_device_id": "hsm-data-center-3-unit-7",
    "hsm_signature": "hsm_sig_...{hardware-enforced signature}...==",
    "hsm_timestamp": "2026-06-02T10:00:00Z",
    "pcr_measurement": "pcr_7:sha256:abc123def456...{PCR measurement}...==",
    "quadzistor_attestation": "verified"
  },
  
  "authorization_proof": "Execution boundary crossed. All governance preconditions met. Evidence exists for this authorization."
}
```

### 7. Tamper Protection

```json
{
  "evidence_pack_hash": "sha256:final_aep_hash_...{complete pack hash}...==",
  "evidence_pack_signature": "rsa-2048:master_sig_complete_aep_...{full signature}...==",
  "evidence_signer": "sentinel-governance-runtime-2.4.1",
  "signature_timestamp": "2026-06-02T10:00:00Z",
  
  "archival_confirmation": {
    "archived_to": "s3://org-financial-governance-vault/aep/2026/06/dec-2026-06-02-0847-abc123.json",
    "archive_timestamp": "2026-06-02T10:00:01Z",
    "s3_object_lock": "enabled",
    "retention_period": "7_years"
  }
}
```

## VEIP Evaluation Results

A VEIP evidence pack is evaluated by auditors using the VEIP verification algorithm.

### Verification Process

1. **Signature Verification:** Cryptographic signatures are verified against known public keys
2. **Hash Verification:** All embedded hashes are recalculated and compared
3. **Entropy Recalculation:** Entropy quotient is recalculated from ontology and decision specification. Result must match evidence pack.
4. **Policy Verification:** Charter Store version is verified. Thresholds are confirmed. Gate decision is confirmed as correct application of policy.
5. **Approval Verification:** Approval signatures are verified. Approval authority is confirmed as legitimate.
6. **Timeline Verification:** Timestamps are verified to be in correct sequence. Evidence must predate execution.

### Verification Results

Verification produces one of three results:

**PASS:**
- All signatures are valid
- All hashes match
- Entropy quotient is correct
- Gate decision is correct
- Approval is legitimate
- Timeline is valid

Result: Evidence proves governance was applied correctly before execution.

**FAIL:**
- Any signature is invalid
- Any hash does not match
- Entropy calculation is incorrect
- Gate decision does not match policy
- Approval authority is not legitimate
- Timeline is invalid

Result: Evidence is tampered or incorrect. Decision authority is questionable.

**ESCALATE:**
- Evidence is technically valid but auditor requires clarification
- Example: "Policy interpretation is ambiguous. Senior authority judgment is required."

Result: Evidence is passed to governance council for interpretation.

## Regulatory Evidence Chain

The complete chain from decision through archival provides auditable governance evidence.

### Chain of Custody

```
Decision Proposed
  ↓
Ontology Resolution
  ↓
Entropy Calculation
  ↓
Policy Comparison
  ↓
Gate Decision (approval required)
  ↓
Approval Authority Identified
  ↓
Approval Request Presented
  ↓
Authority Reviews Context
  ↓
Authority Approves or Denies
  ↓
If Approved: Authorization Evidence Pack Generated
  ↓
Evidence Pack Signed (Cryptographically)
  ↓
Evidence Pack Archived (S3 Object Lock, 7-year retention)
  ↓
Execution Authorization Granted
  ↓
Decision Executes
  ↓
Audit Trail Complete
```

Every step is recorded. Evidence is tamper-proof. Auditors can verify the entire chain.

## VEIP Adoption and Interoperability

VEIP is designed to be vendor-neutral. Organizations can:

- Generate VEIP evidence using Sentinel
- Generate VEIP evidence using alternative governance systems
- Archive VEIP evidence in vendor-neutral storage
- Audit VEIP evidence using independent auditors
- Export VEIP evidence for regulatory inspection

The standard enables competition and interoperability while maintaining verification integrity.

## Summary

VEIP v0.1.2 is the standard format for evidence of pre-execution governance. It enables independent verification of governance evidence without vendor involvement. It provides regulators with cryptographically verifiable proof that governance was applied correctly before decisions executed.

Organizations using VEIP enable compliance reporting that is evidence-based rather than testimony-based. Regulators can verify governance without trusting vendor claims.
