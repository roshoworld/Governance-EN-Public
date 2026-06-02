# APPENDIX C: CHARTER STORE TEMPLATE AND VERSIONING

## What Is the Charter Store

The Charter Store is the machine-readable governance policy baseline. It specifies all governance policies, thresholds, prohibited actions, required approvals, and authority mappings that an organization has adopted.

The Charter Store is not documentation. It is executable policy. Sentinel reads the Charter Store to make governance decisions. Changes to the Charter Store immediately affect all future decisions.

## Charter Store Template Structure

A complete Charter Store is structured as a hierarchical policy document:

```yaml
charter_store:
  metadata:
    organization_id: "org-financial-corp-001"
    version: "2.8.0"
    created_timestamp: "2026-01-15T10:00:00Z"
    last_modified_timestamp: "2026-06-01T14:30:00Z"
    effective_from: "2026-06-01T00:00:00Z"
    effective_to: null
    governance_owner: "person:cfo@org"
    approval_authority: "qaori-sanctuary"

  policy_hierarchy:
    # Platform-level policies apply organization-wide
    platform:
      entropy_weighting:
        irreversibility: 0.33
        scope: 0.33
        cascade_potential: 0.34
      
      prohibited_actions:
        - action: "export_pii_unencrypted"
          scope: "all"
          exception: false
          
        - action: "delete_financial_records"
          scope: "production"
          exception: false
          
        - action: "modify_audit_logs"
          scope: "all"
          exception: false
    
    # Tenant-level policies apply to specific business units
    tenant:
      billing:
        thresholds:
          service_deployment:
            allow: [0.0, 0.50]
            require_approval: [0.50, 0.75]
            require_senior_approval: [0.75, 0.90]
            require_escalation: [0.90, 1.00]
          
          data_modification:
            allow: [0.0, 0.40]
            require_approval: [0.40, 0.70]
            require_senior_approval: [0.70, 0.90]
            require_escalation: [0.90, 1.00]
        
        required_approvals:
          - decision_type: "bulk_contract_modification"
            if_affects_customers_gt: 1000
            approve_by: ["ComplianceOfficer"]
            
          - decision_type: "schema_migration"
            if_affects_tables: ["contracts", "billing"]
            approve_by: ["PrincipalDBA"]
        
        obligations:
          - decision_type: "data_migration"
            requirement: "pre_migration_backup"
            
          - decision_type: "service_deployment"
            requirement: "rollback_plan_documented"
    
    # Agent-level policies apply to specific AI systems
    agent:
      payment_processor_v2_4_1:
        allowed_decision_types:
          - "process_payment"
          - "validate_transaction"
          - "route_to_fraud_check"
        
        prohibited_actions:
          - "refund_without_approval"
          - "modify_transaction_status"
        
        entropy_threshold_adjustment:
          +0.10  # Stricter governance for this system due to financial criticality
        
        approval_override:
          - decision_type: "transaction_above_daily_limit"
            require_authority: "FinanceDirector"

  authority_domains:
    engineering:
      levels:
        l1:
          title: "Senior Engineer"
          can_approve:
            - entropy: [0.0, 0.70]
            - decision_types: ["minor_deployment", "config_change"]
        l2:
          title: "Principal Engineer"
          can_approve:
            - entropy: [0.0, 0.85]
            - decision_types: ["major_deployment", "schema_change"]
        l3:
          title: "VP Engineering"
          can_approve:
            - entropy: [0.0, 1.00]
            - decision_types: ["all"]
    
    compliance:
      levels:
        l1:
          title: "Compliance Specialist"
          can_approve:
            - entropy: [0.0, 0.60]
            - decision_types: ["single_jurisdiction"]
        l2:
          title: "Regional Compliance Officer"
          can_approve:
            - entropy: [0.0, 0.80]
            - decision_types: ["multi_jurisdiction"]
        l3:
          title: "Chief Compliance Officer"
          can_approve:
            - entropy: [0.0, 1.00]
            - decision_types: ["all"]
  
  version_history:
    - version: "2.8.0"
      effective_from: "2026-06-01"
      changes:
        - "Increased threshold for service deployments from 0.70 to 0.75"
        - "Added PII export prohibition"
      approved_by: "cfo@org"
      approval_timestamp: "2026-06-01T14:30:00Z"
    
    - version: "2.7.0"
      effective_from: "2026-05-15"
      changes:
        - "Created finance tenant policies"
      approved_by: "cfo@org"
      approval_timestamp: "2026-05-15T09:00:00Z"
```

## Policy Inheritance and Hierarchy

Charter Store policies follow inheritance rules.

**Inheritance Chain:**
```
Platform Policies (apply to all)
  ↓ (can be overridden by)
Tenant Policies (apply to business unit)
  ↓ (can be overridden by)
Agent Policies (apply to specific AI system)
```

**Inheritance Example:**

Platform policy: "All entropy calculations weight irreversibility at 0.33"
Tenant policy (Billing): Override not specified, inherits platform policy
Agent policy (PaymentProcessor): Override not specified, inherits tenant policy

Result: PaymentProcessor uses platform weighting of 0.33

Another example:

Platform policy: "Service deployments allow entropy up to 0.50"
Tenant policy (Billing): Override to "allow entropy up to 0.55"
Agent policy (BillingProcessor): Override to "allow entropy up to 0.45"

Result: For BillingProcessor, allow threshold is 0.45. For other billing systems, it is 0.55.

## Charter Store Versioning Strategy

The Charter Store is versioned using semantic versioning:

**Format:** Major.Minor.Patch

**Major Version:** Structural changes (new policy types, new authority domains)
- Example: v1.0.0 → v2.0.0 (restructured authority hierarchy)
- Frequency: Infrequent (once a year or less)
- Approval: Chief Governance Officer + Board

**Minor Version:** Content changes (new policy values, new threshold configurations)
- Example: v2.7.0 → v2.8.0 (updated thresholds, new prohibited actions)
- Frequency: Regular (monthly)
- Approval: Chief Governance Officer + CFO

**Patch Version:** Corrections (fixing errors in policy, clarifications)
- Example: v2.8.0 → v2.8.1 (corrected threshold values that had typos)
- Frequency: As needed
- Approval: Governance Team Lead (can be fast-tracked)

## Charter Store Change Process

Governance policy changes follow a structured process to prevent policy drift through incremental erosion.

### Phase 1: Draft and Proposal

A proposed policy change is drafted:

```yaml
proposed_change:
  change_id: "ch-2026-06-0142"
  proposed_by: "person:engineering-lead@org"
  proposed_timestamp: "2026-06-02T10:00:00Z"
  
  change_description: |
    Increase entropy threshold for service deployments from 0.70 to 0.75.
    Justification: Current threshold results in 40% approval rate. Operations
    team reports approval latency averaging 8 hours. Business need for faster
    deployment is material. Proposed adjustment balances governance with operational
    velocity.
  
  impact_analysis:
    affected_policies: ["engineering.thresholds.service_deployment"]
    affected_decisions_per_month: 240  # estimated
    expected_approval_rate_change: "40% → 25%"
    risk_implications: "Fewer high-entropy decisions will require approval. Risk mitigation: senior engineers will have authority for entropy 0.70-0.75 band (previously required principal engineer)."
  
  rollback_plan: |
    If operational metrics show unexpected issues, threshold can be reverted to
    0.70. Process: 1-week notice, update Charter Store version, deploy new version.
```

### Phase 2: Review and Approval

The proposal is submitted to governance authority for review:

1. **Governance Team Review:** Technical assessment of proposal correctness
2. **Risk Review:** CFO or Chief Risk Officer assesses risk implications
3. **Authority Approval:** Chief Governance Officer makes approval/denial decision
4. **Optional Board Review:** If change is major, board may review

Approval adds:

```yaml
approval:
  approved_by: "person:cfo@org"
  approval_timestamp: "2026-06-10T14:00:00Z"
  approval_authority: "CFO"
  
  review_notes: |
    Reviewed impact analysis. Current operational data supports approval.
    Deployment metrics show approval delays are impacting business velocity.
    Risk is manageable: principal engineer authority for 0.70-0.75 band is
    appropriate. Approved for implementation.
```

### Phase 3: Implementation

Approved changes are implemented:

1. **Version Creation:** New Charter Store version is created (e.g., 2.8.0 → 2.8.1)
2. **Policy Update:** Changed values are updated
3. **Signature:** New version is cryptographically signed
4. **Deployment:** New version is pushed to Sanctuary and synced to all Sentinel instances

```yaml
implementation:
  new_version: "2.8.1"
  implementation_timestamp: "2026-06-11T00:00:00Z"
  
  policy_changes:
    - path: "engineering.thresholds.service_deployment.allow"
      old_value: [0.0, 0.50]
      new_value: [0.0, 0.50]  # no change
    
    - path: "engineering.thresholds.service_deployment.require_approval"
      old_value: [0.50, 0.75]
      new_value: [0.50, 0.70]  # lowered from 0.75
    
    - path: "engineering.thresholds.service_deployment.require_senior_approval"
      old_value: [0.75, 0.90]
      new_value: [0.70, 0.90]  # lowered from 0.75
```

### Phase 4: Deployment Announcement

Stakeholders are notified of policy changes:

```
Governance Policy Update: v2.8.1

Effective: 2026-06-11 00:00 UTC

Changes:
- Service deployment approval threshold lowered from 0.75 to 0.70
- This means fewer deployments will require senior engineer approval
- Deployments with entropy 0.70-0.75 now require principal engineer approval only

Impact:
- Affected teams: Engineering
- Approval latency for 0.70-0.75 deployments: 8 hours → 2 hours (estimated)

Questions? Contact: governance@org
```

### Phase 5: Monitoring and Adjustment

After implementation, the change is monitored:

- **Daily Metrics:** How many decisions fall in the affected band? What is approval rate?
- **Weekly Review:** Are operational impacts as expected? Any issues?
- **Monthly Assessment:** Is governance still effective? Should thresholds be further adjusted?

If unexpected problems occur, rollback is possible:

```yaml
rollback:
  triggered_by: "person:cfo@org"
  trigger_timestamp: "2026-06-20T10:00:00Z"
  reason: |
    Monitoring shows unexpected increase in approval rejections for entropy
    0.70-0.75 band. Principal engineers report insufficient context to approve
    these decisions. Reverting to require_senior_approval threshold.
  
  rollback_to_version: "2.8.0"
  rollback_timestamp: "2026-06-20T12:00:00Z"
```

## Charter Store Archival and 7-Year Retention

Every version of the Charter Store is archived in tamper-evident storage (S3 Object Lock) with 7-year retention.

**Archive Location:**
```
s3://org-governance-archive/charter-store/
  2026/
    charter-store-2.8.0.json (effective 2026-06-01)
    charter-store-2.8.1.json (effective 2026-06-11)
    charter-store-2.9.0.json (effective 2026-07-01)
  ...
  2033/
    charter-store-11.2.0.json (effective 2033-XX-XX)
```

**S3 Object Lock Configuration:**
- Mode: GOVERNANCE
- Retention: 7 years per regulatory requirement
- Legal Hold: None (use retention period)
- Cannot be deleted or modified during retention period

**Verification:**

Any Charter Store version can be retrieved and verified:

```bash
# Retrieve version that was in force on 2026-05-15
aws s3 cp s3://org-governance-archive/charter-store/2026/charter-store-2.7.0.json .
md5sum charter-store-2.7.0.json  # Verify integrity
# Can now audit: what policies governed this decision on 2026-05-15?
```

## Summary

The Charter Store is the machine-readable governance baseline. It is versioned, auditable, and governed through a structured change process. Versions are retained for 7 years. Every decision can be audited against the Charter Store version that was in force when the decision was made.

This ensures that governance policies are stable, intentional changes are visible, and organizations cannot quietly drift governance through incremental policy erosion.
