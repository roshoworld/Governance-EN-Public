# CHAPTER 9: SENTINEL – THE CLIENT-SIDE GOVERNANCE RUNTIME

## Sentinel's Role in Anti-Terminator Architecture

Sentinel is the implementation engine of Deterministic Hybrid Governance. It is a software system deployed in the client's infrastructure that intercepts every decision before execution, evaluates the decision's entropy quotient, applies threshold gates, and generates cryptographically-signed Authorization Evidence Packs.

Sentinel is the execution boundary enforcer. In traditional systems, governance is applied after execution. A decision is made. The decision executes. Later, logs are reviewed to determine whether the decision was appropriate. This is post-hoc governance. By the time governance applies, consequences have already committed.

Sentinel applies governance before execution. A decision is proposed. Sentinel evaluates it. Sentinel gates it. If the gate permits execution, Sentinel generates evidence that this decision was authorized, evaluated correctly, and consistent with policy. Only then does the action cross the execution boundary. Consequences do not commit until governance evidence exists.

This is the architectural shift that defines anti-Terminator governance. An AI system—a "Terminator"—that can execute arbitrary actions without governance gates is uncontrollable. An AI system that cannot execute any action without Sentinel validation is controllable. Governance is not a property of the system's training. It is a property of system architecture.

From Rosho Hopp's organ-building background, this is the "joint inspection" principle applied to AI governance. In an organ, every joint is designed to be inspected under load. No components are hidden. No operations are secret. Critical functions are built where they can be examined. AI governance applies the same principle: every decision point is examined at the moment of execution. The examination (entropy scoring) is deterministic and auditable.

## Two-Plane Architecture

Sentinel operates on two planes: the client plane and the control plane. Understanding this separation is fundamental to understanding Sentinel's security and governance properties.

### The Client Plane: Sentinel at the Boundary

Sentinel is deployed in the client's infrastructure. This might be:

- **Cloud-native:** Deployed as a Kubernetes service in the client's own AWS, Azure, or GCP account
- **Container-based:** Running as a containerized application in the client's Docker infrastructure
- **Legacy-integrated:** Deployed as a reverse proxy or API gateway in front of legacy systems
- **Hardware-enforced:** Running on specialized hardware (PCR + Quadzistor) for critical infrastructure

In all cases, Sentinel is under the client's operational control. The client provisions infrastructure. The client manages the deployment. The client controls the data flow. Sentinel operates in the client's network perimeter.

Sentinel's position is at the execution boundary. Every action that would cross from decision-space into execution-space passes through Sentinel. An AI system proposing to modify a database sends the proposal to Sentinel. A human requesting to deploy code submits the request through Sentinel. A service attempting to call another service routes through Sentinel. Nothing executes without Sentinel's gate decision.

Sentinel's data handling follows the Isolation Principle: client data never leaves the client plane. Sentinel evaluates decisions using the client's ontology (held in the client plane). Sentinel applies the client's governance policies (held in the client plane). Sentinel records evidence in the client plane. Governance is executed entirely within the client's infrastructure.

### The Control Plane: Sanctuary Policy Sync

Qaori Sanctuary is the federated, independent authority that holds the governance ruleset (Charter Store). The Sanctuary is not the client. It is not Qaori per se. It is an independent system designed to hold rulesets in a way that protects against governance drift and unilateral policy changes.

Sentinel maintains an encrypted, auditable sync with Sanctuary. The sync is bidirectional but asymmetric:

- **Policy flows down:** Sanctuary holds the authoritative Charter Store. It sends policy to Sentinel. Sentinel receives the policy and loads it into memory. Every gate decision uses the current Charter Store version.

- **Evidence flows up:** Sentinel generates Authorization Evidence Packs for high-entropy decisions. These are sent to Sanctuary for archival. Sanctuary maintains the complete evidence ledger.

The sync is encrypted end-to-end. Only Sentinel and Sanctuary can decrypt the communication. Intermediate networks cannot read policy or evidence.

The sync is auditable. Every policy sync is timestamped. Every evidence submission is logged. The sync history is maintained for compliance and audit purposes.

### Why Two Planes?

This architecture answers a critical governance question: who controls the governance ruleset?

If the ruleset is held in the client's infrastructure, the client can unilaterally change it. When governance becomes inconvenient, the client can lower thresholds. When approval delays cause operational friction, the client can reduce approval gates. Governance drifts through policy erosion.

If the ruleset is held by Qaori (the vendor), the client is dependent on Qaori. Qaori could unilaterally change policies. Qaori could add policies that serve Qaori's interests rather than the client's interests. Governance becomes vendor-controlled.

If the ruleset is held independently, in a federated authority not controlled by either party, both client and Qaori are protected. The client cannot unilaterally weaken governance. Qaori cannot impose governance that serves its interests. The ruleset is held in a neutral location.

This is why Sanctuary exists. It is the neutral third party. The two-plane architecture with independent policy authority is what makes governance structural rather than procedural. Governance cannot be changed easily. This is the whole point.

## The Flight Envelope Decision Engine

Sentinel's core decision-making logic is called the Flight Envelope. The name comes from aviation: every aircraft has performance limits (speed, altitude, G-forces) called the envelope. Flying outside the envelope is unsafe. The flight control systems keep the aircraft within the envelope. Similarly, every organization has governance limits (entropy thresholds, prohibited actions, required gates). Sentinel keeps organizational decisions within the governance envelope.

The Flight Envelope Decision Engine is a four-stage pipeline.

### Stage 1: Ontology Resolution

When a decision arrives at Sentinel, the first stage resolves entities and relationships in the client's ontology.

Input: A decision proposal. Example: "Update contract record 12345 in the contracts table."

Sentinel asks: Does the contracts table exist in the ontology? Is contract 12345 a valid instance? What properties does contract 12345 have? What systems depend on the contracts table? What authority domain governs the contracts table?

If the entities and relationships cannot be resolved, Sentinel cannot evaluate entropy. The decision is either denied (if policy says unrecognized entities cannot be acted upon) or escalated (if policy says to route unrecognized cases to human authority).

In normal operation, ontology resolution succeeds. The decision is matched to ontology entities. Relationships are identified. Authority domains are established. Sentinel proceeds to Stage 2 with complete context.

### Stage 2: Entropy Scoring

Stage 2 calculates the entropy quotient for the resolved decision.

Irreversibility: Sentinel looks up the action type (update, delete, modify, etc.) in the action category table. Category determines irreversibility component.

Scope: Sentinel queries the dependency graph for downstream dependencies on the contracts table. Degree centrality is computed. Scope component is calculated.

Cascade Potential: Sentinel computes PageRank of the dependency graph to determine how many downstream consequences the decision triggers. Cascade component is calculated.

The three components are combined with organization-specific weights to produce the final entropy quotient.

Output of Stage 2: An entropy quotient (0.0 to 1.0) capturing the decision's structural consequence.

Sentinel also produces intermediate calculations—the three component scores, the weights applied, the ontology entities that were considered. This detail is included in the Authorization Evidence Pack for auditability.

### Stage 3: Threshold Enforcement

Stage 3 compares the entropy quotient against the organization's threshold configuration.

The Charter Store specifies:
- Minimum action threshold: actions below this entropy do not require gates (Allow)
- Amber zone threshold: actions in this range require approval (Require Approval)
- Critical threshold: actions above this entropy require escalation or hardware enforcement (Escalate)
- Prohibition threshold: actions above this entropy are denied categorically (Deny)

The thresholds are not fixed. They are configured per organization, per action class, and per operational context.

Example configuration:
- Service deployments: minimum 0.20, amber 0.20-0.70, critical 0.70, prohibited above 0.80
- Data modifications: minimum 0.10, amber 0.10-0.60, critical 0.60, prohibited above 0.90
- Database schema changes: minimum 0.30, amber 0.30-0.75, critical 0.75, prohibited above 0.95

Sentinel compares the calculated entropy quotient against these thresholds. The result is a gate class.

Output of Stage 3: A gate decision category (Allow / Deny / Require Approval / Route / Escalate-to-HSM).

### Stage 4: Gate Decision

Stage 4 executes the gate decision logic for the category determined in Stage 3.

**Allow:** The entropy is below minimum action threshold. The decision is permitted to execute. Sentinel records the decision in the evidence stream but does not require approval. The action proceeds.

**Deny:** The entropy exceeds prohibition threshold or policy categorically prohibits the action. The decision cannot execute under any circumstances. Sentinel blocks the action and returns a denial response to the requester. An audit event is recorded. No approval path exists.

**Require Approval:** The entropy is in the amber zone. The decision is permitted but requires explicit approval. Sentinel creates an approval request. The request is routed to someone with appropriate authority. The approver sees the decision context: the action, the entropy score, the affected entities, the downstream consequences. The approver approves or denies. If approved, Sentinel proceeds to evidence generation. If denied, Sentinel blocks the action.

**Route:** The entropy requires specialized judgment. The decision is routed to a specific authority domain. Example: if the decision affects multiple jurisdictions, it is routed to Compliance for jurisdiction review. If it affects financial records, it is routed to Finance. Routing authority makes the approval decision.

**Redact:** The entropy indicates the action should proceed but with sensitive information masked. Sentinel permits the action but redacts certain fields from output. Example: a query against customer data might return all fields except social security numbers. Redaction gates allow actions to complete while preventing exposure of sensitive information.

**Escalate-to-HSM:** The entropy exceeds critical threshold. The decision cannot execute without hardware-enforced authorization. This is discussed further below in the Hardware Enforcement section. Sentinel halts the decision and requires hardware authorization to proceed.

Output of Stage 4: A gate decision (Allow / Deny / Require Approval / Route / Redact / Escalate-to-HSM) plus any context needed for the gate (who to route to, what fields to redact, etc.).

## Authorization Evidence Packs (AEPs)

When a high-entropy decision is gated, Sentinel generates an Authorization Evidence Pack. This is not a log of what happened. It is evidence of authorization before execution.

### Structure of an AEP

An Authorization Evidence Pack contains:

**Decision Context**
- The action being proposed
- The actor identity (human name or AI system identifier)
- The timestamp
- The request source (IP, system, etc.)

**Ontology State**
- The version of the ontology in use
- The specific ontology entities referenced
- The dependencies considered
- Hash of the complete ontology (for audit trail)

**Entropy Calculation**
- Irreversibility score and source (action category lookup)
- Scope score and source (degree centrality from dependency graph)
- Cascade score and source (PageRank computation)
- Composite entropy quotient
- Weights applied to combine components

**Threshold Comparison**
- The Charter Store version in use
- The thresholds configured for this action class
- The gate decision resulting from threshold comparison
- Any policy conditions that applied

**Approval Evidence** (if Require Approval gate)
- The approver identity
- Approval timestamp
- Approval reasoning (if provided)

**Policy Hash**
- Cryptographic hash of the Charter Store version in use
- This hash proves which policies governed the decision

**Signatures**
- Cryptographic signature by Sentinel over all fields (proves decision came from valid Sentinel)
- Hardware signature by HSM (if Tier 1 deployment) (proves decision meets hardware enforcement criteria)
- Signature by approval authority (if decision was approved) (proves authorization)

### Why Evidence Before Execution

This is the critical architectural distinction. Evidence is generated before the action crosses the execution boundary. Before execution is authorized, evidence proving the authorization exists.

This has several consequences:

**Precondition Enforcement:** If Sentinel cannot generate a valid AEP—if the ontology is incomplete, or the entropy calculation fails, or the policy hash cannot be verified—the action does not execute. The action is not blocked retroactively after consequences commit. It is prevented from committing because evidence cannot be generated beforehand.

**Audit Trail:** Every significant decision produces evidence. The evidence is in a standardized format (VEIP v0.1.2). Auditors can examine the evidence stream and verify governance was applied correctly.

**Regulators Can Verify:** The evidence is independently verifiable. A regulator can take an AEP and verify that the entropy calculation was correct, the policies were in force, and the approval was valid, without trusting Sentinel or Qaori. Regulators can re-calculate the entropy quotient and confirm it matches the evidence.

**No Post-Hoc Governance:** Traditional governance systems log what happened and claim to govern. But once the action has executed, governance is theater. Consequences have committed. Evidence generation before execution means governance is real. Actions that cannot be governed are prevented from executing.

## Approval Workflows

When decisions fall in the Require Approval zone, they route through approval workflows. These workflows are themselves subject to governance.

### Simple Approval

For decisions that require a single approval:

1. Decision arrives at Sentinel
2. Entropy is calculated
3. Gate is Require Approval
4. Approval request is created with full decision context
5. Request is routed to appropriate authority (role-based routing)
6. Authority reviews decision context, consequences, entropy score
7. Authority approves or denies
8. If approved, AEP is generated and action executes
9. If denied, action is blocked and denial is recorded

### Conditional Approval

Some approvals have conditions. "Approve if conditions A and B are met."

Example: A bulk contract modification with high entropy might be approved with condition that "modifications must be reviewed for jurisdiction compliance before execution."

Sentinel supports conditional approval. The approval authority can attach conditions. Sentinel verifies conditions are met before executing the action.

### Multi-Stage Approval

Some decisions require multiple approvals from different authorities. Example: financial transaction above threshold might require approval from Finance and from Compliance.

Sentinel supports multi-stage approval:

1. Decision arrives, entropy is calculated
2. Gate is Require Approval with multiple approvers
3. First approver is notified, reviews, approves or denies
4. If denied, action is blocked
5. If approved, second approver is notified
6. Second approver reviews and approves or denies
7. If all approvals are granted, action executes
8. If any approval is denied, action is blocked

### Approval Authority

Who can approve? This is specified in the Charter Store as authority mapping. Authority is:

- **Role-based:** "Approver must be in role DatabaseAdministrator"
- **Domain-based:** "Approver must be in Finance domain"
- **Level-based:** "Approver must have level-3 or higher authority"
- **Team-based:** "Approver must be member of Compliance team"

Authority can be delegated to both humans and AI systems. If policy says "Schema changes can be approved by anyone in the DBA role," that someone could be a human DBA or an AI system with DBA authority delegated to it. Actor identity does not determine approvability. Role does.

### High-Entropy Approval Workflow Example

A system administrator proposes to modify a database schema affecting twelve thousand customer accounts. The entropy quotient is 0.78. The threshold for Require Approval is 0.70. The administrator is routed to the Principal Database Engineer for approval.

The approval request shows:
- Action: "Modify contracts table schema, add not-null constraint to status field"
- Affected entities: "12,000 customer contracts, 3 jurisdictions, 6 downstream systems"
- Entropy score: 0.78 (high scope, moderate irreversibility, high cascade potential)
- Charter Store version: v42 (dated 2026-06-01)
- Consequences: "This schema change triggers reprocessing in invoice generation, compliance logging, revenue recognition, tax calculation, and regulatory reporting. Estimated processing time: 4 hours."

The Principal Database Engineer sees the evidence and context. They verify:
1. Is the schema change necessary? (Yes, required for upcoming billing system update)
2. Are all downstream systems ready for the change? (Check with Integration team)
3. Is the jurisdiction impact acceptable? (Check with Compliance)
4. Is the rollback plan clear? (Yes, can rollback by reverting schema to previous version)

The engineer approves with conditions: "Approved. Execute during maintenance window (2026-06-05, 02:00 UTC). Compliance must confirm jurisdiction impact. Finance must confirm no revenue recognition interference."

Sentinel records the approval. Conditions are verified before execution is permitted. AEP is generated. The schema change executes.

## Hardware Enforcement and Fail-Closed Semantics

Sentinel has two deployment tiers.

### Tier 2: Software-Only Governance

Tier 2 Sentinel is containerized and deployed in the client's standard infrastructure. No special hardware required. Sentinel operates as a service in the request path.

Tier 2 is the baseline. It provides deterministic entropy scoring, threshold enforcement, approval gate routing, and evidence generation. Most governance decisions are handled in Tier 2.

Tier 2 is sufficient for many organizations and use cases.

### Tier 1: Hardware-Enforced Governance

For critical decisions or highly regulated environments, Sentinel operates with hardware enforcement. This requires:

**PCR (Platform Configuration Register):** Attests to the verified boot state of the system running Sentinel. PCR measurements prove that Sentinel is running unmodified code from a known, good source. Even if someone attempts to compromise the server, the PCR will change, proving the compromise occurred.

**Quadzistor Cryptographic Processor:** A hardware security module that performs cryptographic operations that cannot be performed in software. Quadzistor signs Authorization Evidence Packs such that the signature proves the decision was evaluated by hardware-enforced, verified Sentinel.

**HSM (Hardware Security Module):** Holds cryptographic keys that are physically inaccessible to software. For critical decisions (those requiring Escalate-to-HSM gate), physical key presence is required. The action cannot execute without HSM-signed approval.

This creates a fail-closed guarantee. If Sentinel's software layer is compromised, PCR measurements change. The compromised Sentinel cannot generate valid hardware-signed evidence. Actions cannot execute without valid evidence. The system fails closed (actions do not execute) rather than open (actions execute without evidence).

This is why hardware enforcement is important for critical infrastructure. It is not security theater. It is architectural: governance cannot be bypassed even if software is compromised.

### Fail-Closed Semantics

Fail-closed means: if evidence cannot be generated, action does not execute.

Traditional systems are fail-open: if governance is unavailable, the system continues operating. The governance process might be down, but decisions still execute.

Sentinel is fail-closed: if governance cannot be generated, decisions do not execute. This is enforced by structure, not policy.

Why this matters: in traditional systems, an outage of the governance process creates a governance gap. Actions execute without governance. In Sentinel, an outage of the governance process means actions cannot execute. This is more restrictive but more certain.

Organizations deploying Sentinel must be prepared for this. If Sentinel is unavailable, nothing executes. Therefore, Sentinel must be highly available. It must be redundant. It must have failover. Sentinel availability is part of operational infrastructure, not optional.

## The Constitutional Governance Layer

Who controls the Charter Store? The answer determines whether governance is structural or procedural.

If the client controls the Charter Store, the client can change policy when governance becomes inconvenient. Governance is procedurally enforced but not structurally binding.

If Qaori controls the Charter Store, Qaori has power over the client's governance. Governance is vendor-controlled.

Sentinel resolves this through the Constitutional Governance Layer: the Charter Store is held by Sanctuary (independent authority), changes are versioned and auditable, and changes require explicit governance process.

### Charter Store Management

The Charter Store is the machine-readable policy baseline. It specifies all governance thresholds, prohibited actions, required gates, authority mappings.

A change to the Charter Store is a policy change. Policy changes follow this process:

1. Client identifies need for policy change (e.g., "We want to tighten thresholds for high-entropy financial decisions")
2. Client drafts policy change in Charter Store format
3. Client submits to Sanctuary with rationale
4. Sanctuary reviews: Is the policy change coherent? Does it create contradictions? Are the implications understood?
5. For significant changes, Sanctuary requires human review and approval
6. For routine changes, Sanctuary auto-approves if policy is coherent
7. Policy change is implemented with new version number
8. New version is propagated to all Sentinel instances
9. Version history is maintained in tamper-evident storage (S3 Object Lock, 7-year retention)

The process is deliberate. Changing governance policy requires explicit action and produces auditable record. Policies do not drift because drift requires intentional change.

### Version History and Audit Trail

Every Charter Store version is timestamped and signed. The complete version history is maintained. Any decision can be audited against the exact Charter Store version that was in force when the decision was made.

This is essential for compliance. A regulator asks: "What policies governed this decision?" Sentinel can answer: "Charter Store version 42, effective 2026-06-01 through 2026-06-15. Here is the version. Here are the thresholds it contained. Here is the policy it specified."

The version history is maintained in S3 Object Lock, which prevents deletion and modification of historical versions. This provides technical assurance that history cannot be rewritten.

## Sentinel Deployment Patterns

Sentinel can be deployed in multiple patterns depending on organizational needs.

### Pattern 1: Containerized Microservices

Sentinel is deployed as a sidecar or central service in Kubernetes. Each decision-making component (API gateway, message queue processor, workflow engine) is configured to evaluate decisions through Sentinel before execution.

This pattern is cloud-native and scales well. It integrates with modern development practices.

### Pattern 2: API Gateway Integration

Sentinel is deployed as an API gateway or reverse proxy. All API requests pass through Sentinel. Entropy is calculated for each request. High-entropy requests are gated.

This pattern is suitable for organizations with API-centric architecture.

### Pattern 3: Legacy System Wrapper

For legacy systems, Sentinel is deployed as a wrapper around system entry points. Decisions from legacy systems are intercepted, evaluated by Sentinel, and then passed to the legacy system if approved.

This pattern allows governance of legacy systems without rewriting them.

### Pattern 4: Embedded Hardware Tier 1

For critical infrastructure, Sentinel is deployed with PCR + Quadzistor + HSM. Hardware enforcement ensures governance cannot be bypassed.

This pattern is suitable for financial services, critical infrastructure, healthcare.

## Summary

Sentinel is the implementation of anti-Terminator governance. It intercepts decisions before execution, calculates entropy, enforces thresholds, and generates evidence. Sentinel operates on two planes: client plane (where data stays) and control plane (where policy is held). Sentinel's core logic is the Flight Envelope Decision Engine: ontology resolution, entropy scoring, threshold enforcement, gate decision.

Approval workflows route high-entropy decisions to appropriate authorities. Hardware enforcement ensures governance cannot be bypassed on critical infrastructure. The Constitutional Governance Layer ensures policy cannot be unilaterally changed.

Sentinel is deployable in any cloud, on-premises, or hybrid infrastructure. It scales from small organizations to large enterprises. It is the practical realization of DHG and the foundation for all governance operations that follow.
