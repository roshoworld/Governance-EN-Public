# CHAPTER 8: KNOWLEDGE MAPS AND THE ORGANIZATIONAL ONTOLOGY

## Why Ontology Is Foundational

An organizational ontology is the semantic map of the organization. It is the representation of:

- What entities exist and what they mean (customers, accounts, contracts, services, databases)
- How entities relate to each other (account belongs-to customer, transaction belongs-to account)
- How systems depend on each other and what data flows between them
- Where authority is delegated and who has permission over what domains

Without an accurate ontology, governance has no foundation. Entropy scoring depends on ontology accuracy. If a service is not in the ontology, entropy scoring cannot detect the consequences of changes to that service. If a dependency relationship is missing, entropy scoring underestimates cascade potential. If authority domains are not mapped, approval gates cannot route to appropriate authorities.

This is not a theoretical limitation. It is a direct consequence of how entropy-based governance works. Entropy = structure + context. The structure is the action being evaluated. The context is the organizational ontology. If the ontology is incomplete, entropy calculations are incomplete. If the ontology is inaccurate, entropy calculations are inaccurate.

Therefore, ontology accuracy is not optional. It is a prerequisite for governance to function correctly. An organization with 70% ontology coverage has governance that can detect consequences on only 70% of consequential actions. The remaining 30% operate in governance blind spots.

This creates an unavoidable requirement: organizations deploying entropy-based governance must invest in ontology construction and maintenance. The investment is not a setup cost. It is an ongoing operational obligation.

## What an Organizational Ontology Contains

A complete organizational ontology has five major components.

### Entity Types and Instances

Entity types are the conceptual categories that structure the organization. Entity instances are the specific occurrences.

Entity types include: customers, accounts, contracts, transactions, services, databases, configurations, users, roles, teams.

Entity instances include: Customer ID 12345, Account AWS-Production, Database primary-ledger, Service payment-processor, Configuration log-level.

The ontology captures both the conceptual hierarchy (what categories exist) and the actual instances (what specific entities exist). This is essential because entropy scoring operates on instances, not abstractions. "A contract modification" is not specific enough. "Modification to contract ID 789 in the contracts table" is specific enough for entropy scoring.

Ontology system must answer: what entity types exist? For each entity type, what instances currently exist? What properties does each instance have? What is the unique identifier? What classification does the entity have (e.g., is this customer PII, is this contract legally binding)?

### Relationship Types and Instances

Relationships describe how entities connect. Relationship types are the conceptual connection patterns. Relationship instances are the specific connections.

Relationship types include: belongs-to, depends-on, feeds-into, owns, governs.

Relationship instances include: "Account 456 belongs-to Customer 789," "Service A depends-on Database X," "Team Finance governs Ledger operations."

The ontology captures both types and instances. This is essential because dependency analysis for scope and cascade potential scoring requires knowing exactly what depends on what. Saying "services depend on databases" is abstract. Listing "Service-1 depends-on Database-X, Service-2 depends-on Database-X, Service-3 depends-on Database-Y" provides the concrete information needed for graph analysis.

Ontology system must answer: what relationship types exist? For each relationship type, what instances are currently in force? When does a relationship start? When does it end (relationships can be temporal—"until 2026-06-30")?

### Dependency Graph

The dependency graph is the complete map of how systems feed each other and propagate changes. The graph encodes:

- Direct dependencies (Service A directly calls Service B)
- Transitive dependencies (Service A calls Service B which calls Service C, so A indirectly depends on C)
- Data flow dependencies (Database X feeds Report Generator which feeds Executive Dashboard, so X indirectly feeds the Dashboard)

The dependency graph is what enables scope calculation (how many downstream entities are affected) and cascade potential calculation (PageRank of the graph).

A dependency graph for a real organization is large and complex. A typical enterprise has hundreds of services, thousands of data tables, tens of thousands of direct dependencies, and hundreds of thousands of transitive dependencies. Representing this graph accurately is non-trivial.

The ontology system must answer: given a target entity, what are its direct downstream dependencies? What are its transitive downstream dependencies (how many entities depend on this one, directly or indirectly)? How is this dependency graph evolving (what new dependencies are added, what old dependencies are removed)?

### Authority Domains and Delegation

Authority domains map the organization's permission structure. They answer: who has permission to do what?

Authority domains include:

- **Functional domains:** Engineering owns Services and Deployments. Finance owns Ledgers and Billing. Compliance owns Policy and Audit.

- **Role-based authority:** Database Administrators have authority over database schema changes. Engineering leads have authority over service deployments. Finance directors have authority over financial transactions above thresholds.

- **Data sensitivity domains:** PII access is restricted to specific roles. Financial data access is restricted by role and department. Compliance data access is audit-logged.

- **Decision authority:** Who can approve high-entropy decisions? This varies by decision type and entropy level. An engineering lead might approve service deployments but not financial transactions. A compliance officer might approve policy changes but not technical architecture decisions.

The ontology system must capture the authority structure explicitly. This is essential for approval gate routing. When a high-entropy decision requires approval, governance must know which authority can approve it. The approval gate routes the decision to appropriate authority. If authority domains are not mapped, approval routing fails.

Authority delegation is also temporal. A person's authority might be in force only during certain hours, or only until a certain date, or only in specific contexts (e.g., authority to approve deployments is delegated only during regular work hours, not during incident response).

Ontology system must answer: given a decision type, who has authority to approve it? Is that authority currently in force? What conditions apply to the authority (time windows, context constraints)?

### Governance Policy Baseline (Charter Store)

The ontology includes the organization's governance policies. These are the rules that define acceptable behavior.

Policies include:

- **Action prohibitions:** "No direct production database access from development environments." "No PII export without encryption." "No schema modifications during business hours."

- **Required approval gates:** "Service deployments affecting more than 5 downstream services require approval from Engineering Lead." "Data deletions require approval from Data Steward." "Contract modifications affecting more than 1,000 entities require approval from Legal."

- **Obligation requirements:** "All schema modifications must include pre-migration backup." "All service deployments must include rollback plan." "All high-entropy decisions must generate Authorization Evidence Pack before execution."

- **Threshold calibrations:** "Service deployments with entropy above 0.80 require senior engineer approval." "Data operations with entropy above 0.70 require Data Steward approval." "Financial transactions above $1M require Director approval."

These policies are not separate from the ontology. They are part of it. They define constraints on actions against the entities in the ontology. The policies, combined with the ontology's representation of current state, determine what governance gates apply to any given decision.

Ontology system must answer: what policies are currently in force? What conditions do policies specify? For a given action, what policies apply? What gates do those policies imply?

## How Organizational Ontologies Change Through System Evolution

Organizational ontologies are not static. They change as the organization evolves. New services are deployed. Systems retire. Integrations change. Authority structures are reorganized. Dependencies shift.

Changes to the ontology fall into several categories.

### Structural Changes

New services are deployed. The ontology adds new entity instances. New dependencies are created as the service integrates with existing systems. The ontology updates relationship instances.

Example: An organization deploys a new machine learning system for fraud detection. The ontology adds:
- Entity instances: ML-Fraud-Detector service, ML-Fraud-Detector database, ML-Fraud-Detector API
- Relationship instances: ML-Fraud-Detector depends-on Customer-Ledger, ML-Fraud-Detector feeds-into Transaction-Authorization service
- Authority domain update: Data Science team has authority over ML model updates

These structural changes must be reflected in the ontology. If they are not, entropy scoring for actions involving the new service will be inaccurate.

### Dependency Evolution

Systems retire. Their dependencies disappear from the graph. New integrations emerge. New dependencies are added. Dependency paths change.

Example: An organization migrates from a legacy email system to a cloud-based system. The ontology updates:
- Legacy service entity is marked as deprecated and removed from active reasoning
- New service entity is added
- All downstream systems that depended on legacy service now depend on new service
- The dependency graph is recomputed with new paths

This is not optional. If the old dependency remains in the ontology after the system retires, entropy scoring for actions on the old system will give false signals (detecting consequences that do not actually occur). If the new dependency is not added, entropy scoring for actions on the new system will miss real consequences.

### Authority Changes

People leave. New people are hired. Roles change. Delegation changes. Authority domains shift.

Example: An engineering lead who had authority to approve high-entropy service deployments leaves the organization. The ontology updates:
- Authority instance is removed for that individual
- New authority instance is created for their replacement
- Interim authority assignments are made if a gap exists
- Approval routing rules are updated

If authority changes are not reflected in the ontology, approval gates will route decisions to authorities who no longer have the delegation, or will fail to route to authorities who do have it.

### Policy Updates

Organizations update their governance policies regularly. What was once prohibited becomes allowed. What was once allowed becomes prohibited. Thresholds change. New obligations are added.

Example: An organization decides to tighten governance for high-entropy decisions. It updates:
- Threshold for "Require Approval" gate from 0.70 to 0.65 (stricter)
- Added new obligation: "High-entropy decisions must be reviewed by Compliance"
- Updated approval authority: decisions above 0.80 now require director-level approval instead of manager-level approval

These policy changes are documented in the Charter Store (the governance policy baseline within the ontology). All future entropy evaluations against decisions use the updated thresholds and obligations.

### Blind Spot Discovery

As the organization operates, governance sometimes detects actions that the ontology had not represented. This is a blind spot being discovered.

Example: A developer discovers that a utility script, run nightly for six years, directly modifies the contracts database. This script was never registered in the ontology. No one knew it existed. When it is discovered, the ontology is updated:
- New entity instance: legacy-utility-script
- New relationship instance: legacy-utility-script depends-on contracts-database and feeds-into invoice-generation-system
- Authority domain is updated: someone must take ownership of this script and decide whether it continues, is replaced, or is deleted

Blind spot discovery is not a failure of governance. It is exactly what governance is designed to accomplish: making visible what was previously invisible. However, each blind spot that is discovered represents a period during which governance was operating with incomplete ontology. This is why ongoing ontology refinement is not optional.

## Ontology Accuracy vs. Governance Blind Spots

Governance blind spots are directly proportional to ontology gaps. This relationship is nearly deterministic.

If the ontology is missing 30% of services that exist in the organization, then entropy scoring cannot evaluate actions on 30% of services. Governance is blind to those 30%. If one of those unrepresented services is critical infrastructure, and an action against it cascades across the entire organization, entropy scoring will not detect the cascade. Governance will fail on that decision.

If the ontology is missing dependency relationships—if it knows services exist but does not know they depend on each other—then scope and cascade calculations are inaccurate. A change that affects ten downstream systems might be scored as affecting only two systems (the ones the ontology knows about). Governance gates will be too permissive.

If the ontology is missing authority mappings—if it does not know that certain individuals have the authority to approve certain decisions—then approval gates cannot route decisions correctly. Decisions might be routed to people who do not have authority to decide them. Authority might remain with people who are no longer in those roles.

The relationship between ontology completeness and governance accuracy is direct and measurable. If the ontology is 90% complete, governance accuracy approaches 90%. If the ontology is 70% complete, governance accuracy drops to 70%. There is no way to compensate for ontology incompleteness with better gate logic or better policy. The governance cannot work better than the ontology supports.

Therefore, organizations deploying governance must invest proportionally in ontology accuracy. The payoff for ontology investment is direct: better ontology equals better governance.

This investment is not a setup cost because ontologies are not static. It is an ongoing operational cost. As organizations evolve, ontologies must evolve with them. Organizations that commit to governance commit to maintaining accurate, current ontologies.

## Practical Ontology Construction Approach

Organizations deploying governance face a practical question: how do you build an accurate ontology? This is addressed in detail in Appendix D, but the overview is important here.

Ontologies are constructed through a combination of four methods.

### Method 1: Passive Behavioral Inference

Document access patterns. Log what systems access what data. Log what approval workflows route to what authorities. Infer structure from revealed behavior.

This method is passive: it does not require anyone to disclose anything. Systems simply record what happens. Analysis of those records reveals the actual dependency graph, the actual authority structure, the actual constraints.

Advantage: no self-disclosure required. Advantage: captures what actually happens, including undocumented practices and workarounds.

Limitation: only captures behavior that has occurred. If a system has never been accessed in the observation window, behavioral inference cannot see it. If a dependency path is rarely taken, it might not appear in analysis.

### Method 2: Guided Structured Elicitation

Ask people narrow, answerable questions. "When the payment processor fails, who gets called?" "Which other systems depend on this configuration being correct?" "What happens downstream if you delete this contract?"

This method is guided: it channels discussion toward specific, operational topics. It is structured: each person answers the same questions. It is elicitation: information is drawn out, not imposed.

Advantage: discovers dependencies and relationships by asking the people who actually work with systems. Advantage: captures knowledge that may not be visible in behavior patterns.

Limitation: requires people to know and accurately describe their own domain. Limitation: may miss relationships outside the person's awareness.

### Method 3: Contradiction Triangulation

Build from multiple independent sources: IT asset management systems, network topology, org charts, audit logs, process documentation. Find contradictions. Investigate.

Example: The org chart says Service A is owned by Team 1. But audit logs show Service A is accessed by Team 2 and modified by Team 3. The network topology shows Service A in Team 2's VPC. These contradictions indicate that the org chart is outdated or incomplete. Investigation reveals the true ownership.

Advantage: provides checks and balances. Advantage: multiple sources reduce chances of systematic error.

Limitation: requires access to multiple systems. Limitation: contradictions are time-consuming to resolve.

### Method 4: Alter-Mediated Elicitation

Use an AI agent (Qaori Alter) to conduct semi-structured conversations with team members about their domains. The agent asks clarifying questions, probes for edge cases, and builds models of dependencies and authority. The agent synthesizes across the organization without individuals seeing aggregate picture.

Advantage: scales to large organizations. Advantage: reduces coordination burden (people talk to agent, not to each other). Advantage: agent can probe deeper, follow threads, verify consistency.

Limitation: requires agent skill to conduct useful conversations. Limitation: still relies on human knowledge.

In practice, organizations typically use a combination of all four methods. Passive behavioral inference provides a baseline. Guided elicitation fills gaps. Contradiction triangulation verifies consistency. Alter-mediated elicitation scales the process.

The result is an ontology that is as accurate and complete as the organization's investment permits. Organizations that invest heavily in ontology construction get more accurate ontologies and better governance. Organizations that invest lightly get less accurate ontologies and governance that has more blind spots.

## Ontology as Living Artifact, Not Static Documentation

This is the critical distinction for governance success.

Traditional documentation treats ontologies as static. An org chart is drawn. It is published. It is reviewed annually. In the intervening time, people are hired and fired, departments are reorganized, reporting lines change. The org chart is now out of date. The review cycle is annual. The inaccuracy persists for months.

Governance-supporting ontologies must be living artifacts. They are like code, not like documentation.

In code development, changes are made continuously. Code is version-controlled. Changes are tested. Deployments happen. The current version of code is always in production.

In governance ontologies, changes should be made continuously. Entities are added and retired. Relationships are created and removed. Authority is delegated and revoked. Changes are tracked and versioned. The current version of the ontology is always in use.

This requires infrastructure. The ontology cannot be a spreadsheet that is updated manually and sent to stakeholders. That approach guarantees drift. Instead, the ontology should be a system that is:

- **Continuously updated:** New systems are added as they deploy. Systems are removed when they retire. The ontology is always current.

- **Versioned:** Every change to the ontology creates a new version. Version history is maintained. Any decision can be audited against the ontology version that was in force at the moment of decision.

- **Audited:** Changes to the ontology are logged. Who made the change? When? What was the rationale? This audit trail is important for governance and compliance.

- **Federated:** Parts of the ontology are owned by different people or teams. Engineering owns the services and their dependencies. Finance owns the financial entities and authorities. Compliance owns the policy baseline. Ownership is explicit. Each owner is responsible for keeping their portion accurate.

- **Queryable:** The ontology can be queried to answer: "What depends on Service X? Who has authority over it? What policies apply?" The query interface is how governance actually uses the ontology.

When ontologies are treated as living artifacts, governance becomes progressively more accurate. The organization starts with an incomplete ontology (70% coverage) and blind spots are gradually discovered and added. Each discovery improves coverage. Each improvement improves governance accuracy. Over time, ontology completeness approaches the ceiling of organizational knowledge.

This is the way to build sustainable governance: start with best-effort ontology, deploy governance, watch for blind spots, add discovered entities and relationships to the ontology, iterate.

## Ontology Structure: Technical Details

For architects implementing governance systems, ontology structure matters.

A complete ontology includes:

**Entity Catalog:** Every entity type and every entity instance, with properties, classifications, and status (active, deprecated, planned).

**Relationship Catalog:** Every relationship type and every relationship instance, with effective dates, termination dates, and confidence scores (how confident is the system that this relationship is accurate).

**Dependency Graph:** Directed acyclic graph representing which entities depend on which other entities. Includes edge weights for dependency strength (critical dependency vs. optional dependency).

**Authority Graph:** Representation of who has authority over what. Includes role, organization scope, time windows, and conditions.

**Policy Store (Charter Store):** Machine-readable policies defining what is prohibited, what is required, and what thresholds apply.

**Audit Log:** Record of all changes to the ontology, with timestamps and reasons.

This is a substantial amount of structure. In practice, organizations deploy ontology systems that are backed by graph databases (Neo4j, Neptune, etc.) capable of efficiently storing and querying these relationships.

Ontology systems also need integration points: how new entities are added (through service deployment automation, through manual registration), how dependencies are discovered (through network analysis, through system integration testing), how authority is imported (from identity management systems, from organizational directories).

## Summary

Organizational ontologies are the foundation of entropy-based governance. Without accurate ontologies, governance is blind. With accurate ontologies, governance becomes structural and deterministic.

Ontology construction and maintenance is an ongoing operational obligation, not a setup cost. Organizations deploying governance must be prepared to invest continuously in ontology accuracy. The investment pays off directly: better ontology equals better governance.

The remaining chapters detail how ontologies are used in actual governance runtime systems (Sentinel), how they are constructed at scale (Siegfried), and how they enable production governance deployment.
