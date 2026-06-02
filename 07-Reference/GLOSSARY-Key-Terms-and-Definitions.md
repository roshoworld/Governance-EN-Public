# GLOSSARY: KEY TERMS AND DEFINITIONS

Enterprise Governance in Times of AI

---

## Actor-Agnostic Governance

Governance that applies identical evaluation criteria and gating logic regardless of whether decisions are made by humans, AI systems, or automated processes. A decision with entropy quotient 0.75 requires the same approval regardless of actor identity. This eliminates governance asymmetry where humans and AI are governed through separate tracks with different thresholds.

**First introduced:** Chapter 4 (The Anti-Terminator Architecture Opportunity)
**Detailed in:** Chapter 7 (Deterministic Hybrid Governance)
**See also:** Deterministic Hybrid Governance, Entropy Quotient

---

## Anti-Terminator Architecture

An architectural approach to AI governance that enforces constraints at the execution boundary rather than post-execution. Three layers comprise the system: entropy scoring (every decision evaluated), gating decisions (decisions below threshold execute; amber zone requires approval; critical threshold requires physical key), and evidence generation (cryptographically-signed proof of authorization before execution). Prevents AI systems from making high-entropy decisions without human approval or physical authorization gates.

**First introduced:** Chapter 4
**Implemented by:** Sentinel (Chapter 9), Siegfried (Chapter 10)
**See also:** Sentinel, Execution Boundary, Fail-Closed

---

## Authorization Evidence Pack (AEP)

A cryptographically-signed record generated before action execution that proves governance evaluation occurred. The AEP contains: decision context, ontology state at time of evaluation, entropy calculation results, policy version in force, threshold comparison result, approval authority and decision, and execution authorization timestamp. Serves as regulatory compliance evidence that decisions were governed before execution, not documented after.

**Defined in:** Appendix B (VEIP Standard Overview)
**Used by:** Sentinel (Chapter 9), Chapter 12 (Production Deployment)
**Related to:** VEIP, Evidence at Execution Boundary

---

## Cascade Potential

The degree to which a decision triggers further automated decisions that compound its effect. Measured as PageRank of the target node in the organizational dependency graph. A schema migration triggering redeployment pipelines in six downstream services carries higher cascade potential than a migration affecting an isolated system. In AI systems, cascade potential is particularly acute because model updates can propagate through hundreds of downstream operations within minutes.

**Defined in:** Chapter 5 (Entropy as the Unit of Governance), section "Cascade Potential: The Amplification Axis"
**Mathematical formula:** Appendix A (Entropositive Methodology)
**See also:** Entropy Quotient, Irreversibility, Scope

---

## Charter Store

Machine-readable, versioned baseline of governance policies. Holds the authoritative ruleset that defines thresholds, approval authorities, prohibited actions, and policy hierarchy. Exists in the control plane (Sanctuary) and syncs to client planes (Sentinel instances). Every version is timestamped and auditable. Policy changes are tracked and can be rolled back. The Charter Store feeds entropy scoring and gate decisions.

**Introduced in:** Chapter 7 (DHG), Chapter 9 (Sentinel)
**Detailed in:** Appendix C (Charter Store Template and Versioning)
**See also:** Deterministic Hybrid Governance, Sentinel, Governance of Governance

---

## Constitutional Governance

Governance of the governance system itself. Answers the question: who controls the ruleset? Constitutional governance ensures that policy changes are themselves governed, auditable, and cannot be made unilaterally. Implemented through Charter Store versioning, policy change approval workflows, and independent policy authority (Sanctuary).

**Introduced in:** Chapter 3 (Existing Frameworks Cannot Solve This)
**Detailed in:** Chapter 7 (DHG), Chapter 9 (Sentinel)
**See also:** Charter Store, Sanctuary, Governance of Governance

---

## Deterministic Hybrid Governance (DHG)

An integrated governance framework where humans, AI systems, and hardware-enforced constraints operate under the same entropy-based evaluation criteria. Unifies separate governance tracks into a single system. All actors undergo identical entropy scoring and threshold comparison. Three layers comprise DHG: entropy scoring (deterministic calculation before execution), gating decisions (permit, require approval, or deny), and evidence generation (cryptographically-signed proof).

**Defined in:** Chapter 7
**Implemented by:** Sentinel (Chapter 9), Siegfried (Chapter 10)
**See also:** Actor-Agnostic Governance, Entropy Quotient, Three-Layer Architecture

---

## Digital Twin (of Governance)

A complete representation of an organization's governance structure that includes: the actual ontology (entities, relationships, dependencies), the Charter Store (policy baseline), the execution history (all gate decisions and evidence), and the drift measurements (how far actual behavior has diverged from documented policy). The Digital Twin is maintained continuously and provides real-time insight into governance accuracy.

**Defined in:** Appendix G (The Digital Twin Specification)
**Used in:** Chapter 12 (Production Deployment), Chapter 13 (Practical Pragmatism)
**See also:** Ontology, Governance Entropy Gap, Drift Score

---

## Drift Vectors (Four Types)

Four independent, continuously operating channels through which governance decay enters an organization:

1. **Personnel Changes:** Institutional knowledge walks out with departing employees. Rules remain but the reasoning behind them is lost. Subtle drifts (like algorithm degradation) go undetected because the expert who would have caught the drift is gone.

2. **Volume Compression:** As throughput increases, scrutiny per decision collapses. A governance process that worked at 10 decisions per day becomes theater at 10,000 per day. Sampling replaces comprehensive review.

3. **Tool Updates:** New capabilities are deployed without corresponding governance updates. A system that could not generate images gains that capability, but the governance framework (written before image generation existed) contains no policy governing it.

4. **Workflow Extension:** People extend scope at the boundaries to solve problems. Each extension is locally reasonable. Cumulatively, the actual scope of use diverges far from the documented scope without anyone violating policy.

**Defined in:** Chapter 1 (The Governance Problem Is Not New)
**Detailed with examples in:** Chapter 1 (all four vectors with detailed scenarios)
**See also:** Governance Entropy Gap, Shadow Ledger

---

## Execution Boundary

The moment when a decision transitions from decision-space (proposal/planning) into execution-space (committed consequences). In traditional governance, the boundary is invisible; decisions execute immediately and governance reviews them afterward. In Deterministic Hybrid Governance, Sentinel is positioned at the execution boundary and gates every decision crossing it. No decision executes without governance evaluation and evidence.

**Introduced in:** Chapter 4
**Detailed in:** Chapter 9 (Sentinel)
**See also:** Sentinel, Fail-Closed, Pre-Execution Governance

---

## Fail-Closed

A governance architecture that defaults to denial when a decision's governance status is uncertain. If entropy cannot be calculated (ontology is incomplete), if approval authority cannot be determined, or if policy is ambiguous, the decision is held rather than allowed to proceed. Fail-closed is the opposite of fail-open (default to permission). Required for AI governance.

**Introduced in:** Chapter 4
**Detailed in:** Chapter 7 (DHG gating decisions)
**See also:** Execution Boundary, Anti-Terminator Architecture

---

## Governance Entropy Gap

The distance between what a governance framework describes and how an organization actually operates. Measured nightly as the Drift Score. Opens through the four drift vectors: personnel changes, volume compression, tool updates, and workflow extension. Not evidence of negligence; it is evidence of system change. The gap is inevitable unless energy is continuously invested in governance measurement and correction.

**Introduced in:** Chapter 1
**Formalized in:** Chapter 5 (Entropy as the Unit)
**Measured by:** Drift Score (Chapter 1, detailed in appendices)
**See also:** Entropy, Drift Vectors, Shadow Ledger

---

## Irreversibility

The degree to which an action's consequences can be undone within acceptable recovery time and cost. Measured as a property of action type, not as subjective risk judgment. Reading a customer record carries low irreversibility (0.0). Modifying a record carries medium irreversibility (0.4). Deleting data carries high irreversibility (0.8). Permanent destruction carries extreme irreversibility (1.0).

**Defined in:** Chapter 5 (Entropy as the Unit), section "Irreversibility: The Reversibility Axis"
**Scored in:** Appendix A (Entropositive Methodology)
**See also:** Entropy Quotient, Scope, Cascade Potential

---

## Ontology (Organizational)

A semantic, machine-readable map of an organization's decision landscape and dependency graph. Represents: entities (systems, tables, services, microservices), relationships between entities (dependencies, data flows, authorization delegations), authority domains (who has authority over what), and policies (rules that govern interactions). The ontology is the foundation of entropy scoring; scoring is only as accurate as the ontology is complete.

**Introduced in:** Chapter 5 (briefly as part of entropy calculation)
**Detailed in:** Chapter 8 (Knowledge Maps and Organizational Ontology)
**Technical treatment:** Chapter 11 (The Entropositive Ontology)
**Constructed via:** Appendix D (Ontology Extraction Playbook)
**See also:** Entropy Scoring, Digital Twin

---

## PageRank

A graph algorithm that measures the relative importance of a node in a directed graph based on how many other important nodes point to it. Used in Entropositive methodology to calculate cascade potential: nodes upstream of many other nodes carry higher PageRank and therefore higher cascade potential.

**Introduced in:** Chapter 5 (Cascade Potential section)
**Applied in:** Appendix A (Entropositive Methodology)
**See also:** Cascade Potential, Degree Centrality, Scope

---

## Rule Irrelevance

The failure mode where governance fails not because a rule is broken, but because the rule set no longer describes the system it governs. A decision can comply with every documented rule and still move the system toward a high-entropy state the rules were never written to detect. More dangerous than rule violation because it produces no visible signal; the governance layer reports green while the gap widens.

**Introduced in:** Chapter 6 (The Entropositive Principle)
**Central to:** Chapter 3 (Why Existing Frameworks Cannot Solve This)
**See also:** Governance Entropy Gap, Entropositive Principle

---

## Sanctuary

An independent, federated authority that holds the authoritative Charter Store and maintains the evidence ledger for all Authorization Evidence Packs across deployed Sentinel instances. Sanctuary is not controlled by any single client. It is designed to protect governance ruleset against drift and unilateral changes. Sentinel maintains encrypted, auditable sync with Sanctuary.

**Introduced in:** Chapter 9 (Sentinel)
**Role in:** Constitutional Governance (Chapter 7), Sentinel Architecture (Chapter 9)
**See also:** Sentinel, Charter Store, Control Plane

---

## Scope

The number and importance of downstream entities affected by an action. Measured as degree centrality in the organization's dependency graph. A query against a single customer carries low scope. A schema migration affecting all contracts and all downstream systems carries high scope. Computed automatically from the organizational ontology; not a subjective risk assessment.

**Defined in:** Chapter 5 (Entropy as the Unit), section "Scope: The Breadth Axis"
**Scored in:** Appendix A (Entropositive Methodology)
**Formula:** S_score = min(1.0, (degree_centrality / max_degree_centrality) × importance_weight)
**See also:** Entropy Quotient, Irreversibility, Cascade Potential

---

## Sentinel

A software system deployed in the client's infrastructure at the execution boundary that intercepts every decision before execution and applies entropy-based governance gates. Evaluates each decision's entropy quotient against the organization's Charter Store. Generates cryptographically-signed Authorization Evidence Packs for decisions above threshold. Implements the client-side plane of the two-plane architecture.

**Introduced in:** Chapter 4 (Anti-Terminator Architecture)
**Detailed in:** Chapter 9 (Sentinel: The Client-Side Governance Runtime)
**Deployment patterns:** Chapter 12 (From Framework to Production Deployment)
**See also:** Deterministic Hybrid Governance, Anti-Terminator Architecture, Two-Plane Architecture

---

## Shadow AI

Autonomous decisions made by AI systems without governance observation or control. Occurs when an organization believes it has deployed AI systems in a controlled, governed way, but additional instances exist that operate outside the governance framework. Example: an organization documents 1,000 AI deployments but actually has 5,000 instances running because teams deployed undocumented copies.

**Introduced in:** Chapter 2 (AI Accelerates the Entropy Cascade)
**Related to:** Shadow Ledger, Governance Entropy Gap
**See also:** Workflow Extension (Vector Four)

---

## Shadow Ledger

The accumulated state of unmanaged governance gaps. Not a catastrophic failure, but accumulated quietly beneath organizational operations. Comprises: decisions made without proper authorization, scope extensions not reflected in documentation, policy changes not tracked in the Charter Store, and ontology gaps where deployed systems are not represented in the governance map.

**Introduced in:** Chapter 1 (The Governance Problem Is Not New)
**Concept throughout:** Chapters 2-4 (The Problem section)
**Measured by:** Drift Score
**See also:** Governance Entropy Gap, Drift Vectors

---

## Siegfried

An autonomous legacy system transformation engine that discovers decision points in legacy systems, extracts them, transforms them into Sentinel-compatible governance interfaces, and enables legacy systems to participate in Deterministic Hybrid Governance. Solves the legacy system problem: systems built before governance frameworks exist are unmaintainable without major rebuilds.

**Introduced in:** Chapter 4 (Anti-Terminator Architecture Opportunity)
**Detailed in:** Chapter 10 (Siegfried: Legacy Transformation at Scale)
**Process:** Appendix D (relates to ontology extraction)
**See also:** Deterministic Hybrid Governance, Ontology Extraction

---

## Thermodynamic Direction (Entropositive)

A governance posture that is actively, architecturally committed to moving systems toward lower, more recoverable states rather than being entropy-neutral or entropy-tolerant. The Entropositive principle is not merely tolerant of entropy; it is directionally committed against it. Implemented through pre-execution gates, evidence generation, and constitutional governance.

**Introduced in:** Chapter 6 (The Entropositive Principle)
**Named by:** Robert Hopp (research beginning 2016)
**See also:** Entropositive Principle, Entropy, Anti-Terminator Architecture

---

## Three-Layer Architecture (of DHG)

The three integrated layers that implement Deterministic Hybrid Governance:

1. **Entropy Scoring Layer:** Calculates entropy quotient for every decision using the organizational ontology. Deterministic, cryptographically verifiable, hardware-agnostic.

2. **Gating Layer:** Compares entropy quotient against thresholds (Allow, Deny, Require Approval, Escalate, Hardware Enforcement, Override Blocked). Gate decision depends on entropy score and policy thresholds.

3. **Evidence Generation Layer:** Generates cryptographically-signed Authorization Evidence Packs before execution that prove governance evaluation occurred, which policy version was in force, and who authorized the decision.

**Detailed in:** Chapter 7 (Deterministic Hybrid Governance)
**Implemented by:** Sentinel (Chapter 9)
**See also:** Deterministic Hybrid Governance, Entropy Scoring

---

## Two-Plane Architecture

The separation of governance infrastructure into two operational planes:

**Client Plane:** Sentinel deployed in client's infrastructure, under client's operational control. Performs entropy scoring and gating using client's ontology and policies. Client data never leaves client plane.

**Control Plane:** Sanctuary (independent authority) holds authoritative Charter Store and maintains evidence ledger. Encrypted, auditable sync with client planes ensures policy consistency without client loss of operational control.

**Design principle:** Client plane handles execution-boundary governance. Control plane handles policy authority. Neither plane controls the other.

**Detailed in:** Chapter 9 (Sentinel)
**See also:** Sentinel, Sanctuary, Constitutional Governance

---

## VEIP (Veraxis Execution Integrity Protocol)

Standard protocol and format for Authorization Evidence Packs. Version v0.1.2 defines structure for decision context, ontology state, entropy calculations, policy references, threshold comparisons, approval authority, and execution timestamps. Vendor-neutral, enabling interoperability across governance implementations.

**Defined in:** Appendix B (VEIP v0.1.2 Standard Overview)
**Used by:** Sentinel (Chapter 9), all compliance reporting (Chapter 12)
**See also:** Authorization Evidence Pack, Regulatory Evidence

---

## Verb: To Govern (as Action)

In this book, "to govern" means to evaluate a decision's consequences before execution and gate decisions that exceed acceptable entropy thresholds. Not merely to monitor, audit, document, or enforce rules after the fact. Active governance prevents high-entropy decisions from executing without approval.

**Example usage:** "Sentinel governs every decision crossing the execution boundary."

**Contrast:** Post-hoc governance (logging, auditing) vs. pre-execution governance (this book's model)

**See also:** Execution Boundary, Fail-Closed, Pre-Execution Governance

---

## Verb: To Govern (the Ruleset)

Constitutional governance: to govern the governance system itself. Specifically, to ensure that policy changes to the Charter Store are themselves auditable, approval-gated, and cannot be made unilaterally.

**Example usage:** "The organization governs its Charter Store through Sanctuary policy changes and evidence archival."

**See also:** Constitutional Governance, Charter Store, Governance of Governance

---

## End of Glossary

**Total Terms:** 42 key terms and concepts

**Cross-Reference Usage:** Each term includes first introduction chapter, detailed treatment chapters, and related terms. Enables readers to follow concept threads through the narrative.

