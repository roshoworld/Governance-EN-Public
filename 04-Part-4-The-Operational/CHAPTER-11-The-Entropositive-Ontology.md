# CHAPTER 11: THE ENTROPOSITIVE ONTOLOGY

## The Ontology as Governance Foundation

The Entropositive Ontology is the complete, formal specification of an organization's governance structure. It differs from generic organizational ontologies in that it is specifically designed for entropy-based governance. Every element in the Entropositive Ontology is present because entropy scoring requires it.

The ontology answers six core questions that governance must be able to answer for every potential decision:

1. **What entity is being acted upon?** The ontology must identify what exists in the organization's technical landscape. Customers, accounts, contracts, services, databases, configurations.

2. **What depends on this entity?** The ontology must represent the dependency graph so that scope and cascade potential can be calculated.

3. **Who has authority over this domain?** The ontology must map authority so that approval gates can route decisions to appropriate approvers.

4. **What is the irreversibility of this action type?** The ontology includes the action classification system that maps action types to irreversibility scores.

5. **What policies apply to this action?** The ontology includes the Charter Store (the policy baseline) that specifies what is prohibited, required, and gated.

6. **What has changed?** The ontology tracks version history so that any decision can be audited against the policies that were in force.

Without complete answers to all six questions, entropy scoring cannot be executed correctly. The ontology must be complete enough to answer all six questions for all consequential actions.

## Entity Types and Entity Classification

The Entropositive Ontology specifies entity types as formal categories.

**Core Entity Types:**

- **Data Entities:** Customer, Account, Contract, Transaction, Agreement, Order, Invoice
- **System Entities:** Service, Database, Queue, Cache, Load Balancer, API Gateway
- **Configuration Entities:** Setting, Policy, Rule, Threshold, Certificate
- **Organization Entities:** Team, Role, Person, Department, Authority Domain
- **Action Entities:** Decision, Approval, Change, Deployment, Migration

Each entity type has defined properties:

A Customer entity might have properties: ID, Name, JurisdictionOfRecord, RegulatoryClassification, DataClassification.

A Service entity might have properties: Name, Owner, Language, Repository, DeploymentTarget, Criticality.

A Role entity might have properties: Name, AuthorityLevel, Domain, Delegator, ValidFrom, ValidTo.

**Entity Classification:**

Entities are further classified by sensitivity and importance:

- **Data Classification:** Public, Internal, Confidential, Restricted, PII, Financial, HealthCare, LegalPrivilege
- **Criticality Classification:** NonCritical, Important, Critical, Catastrophic
- **Regulatory Classification:** Unregulated, Regulated, HighRisk, Restricted

These classifications feed into governance gates. A data classification of PII automatically triggers higher irreversibility scores and stricter approval gates. A service classification of Catastrophic automatically increases cascade potential weighting.

**Entity Instances:**

The ontology maintains both type definitions and instance catalogs. For every entity type that matters, the ontology maintains a current list of instances.

Examples:
- Service instances: payment-processor, notification-service, ledger-aggregator (and 147 others in the organization)
- Database instances: customer-master, contracts-db, ledger-primary (and 23 others)
- Role instances: DBA-level-3, ComplianceOfficer, EngineeringLead (and hundreds of others)

Instances are the ground truth. Entropy scoring operates on instances, not abstractions. A decision cannot be evaluated as "modifying a database." It must be evaluated as "modifying customer-master database" where customer-master is a specific instance with specific properties and a specific location in the dependency graph.

The ontology maintains temporal validity for instances. A service might be marked as "deprecated as of 2026-06-01, will be decommissioned 2026-12-31." During the deprecation window, actions on the service are permitted but generate warnings. After decommissioning, actions are denied categorically.

## Relationships and Dependency Graphs

The Entropositive Ontology represents relationships as formally typed connections between entities.

**Core Relationship Types:**

- **Ownership:** Service X is-owned-by Team Y
- **Dependency:** Service A depends-on Database B
- **Authority:** Role Z has-authority-over Domain D
- **Feeds Into:** Service A feeds-into Service B (data flow)
- **Configured By:** Service A is-configured-by ConfigurationFile C
- **Protects:** SystemControl X protects-access-to Data Entity Y

Each relationship type is formally defined with:
- Source entity type
- Target entity type
- Cardinality (one-to-one, one-to-many, many-to-many)
- Temporal properties (effective from/to dates)
- Confidence score (how confident is the ontology that this relationship is accurate)

**The Dependency Graph:**

The dependency graph is the aggregation of all "depends-on" and "feeds-into" relationships. It represents the flow of consequences through the organization's systems.

A simple dependency graph might look like:

```
Customer Account
    |
    v
Customer Data Service
    |
    v
Ledger Database
    |
    v----> Invoice Generator Service
    |
    v----> Compliance Logger
    |
    v----> Revenue Recognizer Service
```

When a decision is proposed that affects the Customer Data Service, Sentinel traces the dependency graph:
- Directly depends: Ledger Database (1 dependency)
- Indirectly depends: Invoice Generator, Compliance Logger, Revenue Recognizer (3 transitive dependencies)
- Total downstream impact: 4 services

Scope is calculated from this graph. Cascade potential is calculated by applying PageRank to identify how central the Customer Data Service is to the organization's overall system graph.

**Discovering and Maintaining Dependencies:**

Dependencies are discovered through multiple methods:

1. **Network analysis:** Monitor actual data flows and integration calls. See what service calls what.
2. **Configuration analysis:** Parse configuration files and service manifests. See what integrations are declared.
3. **Static code analysis:** Analyze source code. See what services the code imports or calls.
4. **Behavioral inference:** Look at actual runtime behavior. See what services call what.

Dependencies are maintained through:
- Automated discovery tools that run nightly and detect new dependencies
- Service deployment hooks that register new dependencies when services are deployed
- Deprecation processes that remove dependencies when services are decommissioned

The goal is to keep the dependency graph 95%+ complete at all times. Some dependencies may be missed, but the vast majority are captured.

## Authority Domains and Delegation

The Entropositive Ontology represents authority as formally structured domains and delegations.

**Authority Domains:**

An authority domain is a set of decisions that a particular role has authority to make. Examples:

- **Engineering Domain:** Engineer-L3 role has authority to approve service deployments, server configurations, and low-entropy database changes
- **Finance Domain:** FinanceDirector role has authority to approve transactions above $1M, large contract modifications, and revenue recognition changes
- **Compliance Domain:** ComplianceOfficer role has authority to approve cross-jurisdiction actions, policy changes, and audit-related decisions

Authority domains are formally defined with:
- Domain name and description
- Authority level (what level of decisions can this domain authorize)
- Scope (what entity types does this domain govern)
- Delegator (who in the organization can delegate this authority)
- Conditions (time windows, incident response overrides, etc.)

**Authority Delegation:**

Authority is delegated from higher authorities to lower authorities. A Chief Compliance Officer has authority over compliance decisions. This authority is delegated to regional compliance officers. That authority is delegated to individual compliance specialists.

The delegation chain is explicit in the ontology:
- Chief Compliance Officer (ultimate authority)
  - Regional Compliance Officer - North America
    - Compliance Specialist - USA Financial Services
    - Compliance Specialist - USA Healthcare
  - Regional Compliance Officer - Europe
    - Compliance Specialist - GDPR/EU AI Act
    - Compliance Specialist - Financial Services

When an approval gate needs to route a decision to Compliance, the ontology provides the routing: Is it a jurisdiction-specific decision? Route to the appropriate regional officer. Is it an urgent decision during incident response? Route to the Chief Compliance Officer.

**Authority and Time Windows:**

Authority can be constrained by time windows. A person might have authority to approve deployments during business hours (09:00-17:00 weekdays), but not outside those hours. During incident response, authority might expand. During change blackout windows (e.g., December 23-January 2), authority might be restricted.

The ontology captures these constraints:
```
EngineringLead-ServiceDeploy:
  normal_hours: 09:00-17:00, weekdays
  expanded_hours: 00:00-23:59, during incident_response
  blackout: none
  
ChiefComplianceOfficer-HighRiskDecisions:
  normal_hours: 09:00-17:00, weekdays only
  expanded_hours: 08:00-20:00, all days (when incident active)
  blackout: none
```

Sentinel evaluates time constraints when routing approval requests. If a high-risk decision arrives outside normal hours, Sentinel routes to the expanded authority (if active) or denies the decision (if time constraints prevent it).

## The Charter Store (Policy Baseline)

The Charter Store is the machine-readable policy baseline embedded in the Entropositive Ontology. It specifies the organization's governance policies in a format that Sentinel can execute.

The Charter Store includes:

**Prohibited Actions:**
```
prohibit:
  - action: delete_customer_records
    scope: all
    
  - action: export_PII
    scope: not encrypted
    
  - action: modify_financial_ledger
    scope: without_pre_backup
```

These are absolute prohibitions. No gate decision can permit these actions.

**Required Approvals:**
```
require_approval:
  - action: service_deployment
    if_entropy_gt: 0.70
    approve_by: EngineeringLead
    
  - action: data_modification
    if_entropy_gt: 0.60
    approve_by: DataSteward
    
  - action: cross_jurisdiction
    if_affects: PII
    approve_by: ComplianceOfficer
```

These specify when approval gates are triggered and who is authorized to approve.

**Thresholds:**
```
thresholds:
  service_deployment:
    allow: 0.0 - 0.50
    amber: 0.50 - 0.75
    critical: 0.75 - 0.95
    denied: > 0.95
    
  data_modification:
    allow: 0.0 - 0.40
    amber: 0.40 - 0.70
    critical: 0.70 - 0.90
    denied: > 0.90
```

Thresholds vary by action type and are calibrated to the organization's risk tolerance.

**Obligations:**
```
obligations:
  - all_high_entropy_decisions: require_pre_decision_evidence
  
  - database_migrations: require_pre_migration_backup
  
  - service_deployments: require_rollback_plan
```

Obligations specify what conditions must be met before decisions can execute.

The Charter Store is versioned. Every change to policies creates a new version. Version history is maintained in tamper-evident storage. This allows any decision to be audited against the exact Charter Store version that was in force when the decision was made.

## Ontology Versioning and Governance

The Entropositive Ontology is versioned using semantic versioning: Major.Minor.Patch

**Major versions** represent structural changes: new entity types, new relationship types, new authority domains. Major version changes are rare and require explicit approval.

**Minor versions** represent content changes that do not alter structure: adding new entity instances, changing thresholds, updating Charter Store policies. Minor version changes are common and happen regularly.

**Patch versions** represent corrections: fixing errors in the ontology discovered during operation, clarifying definitions, updating evidence of deprecated entities.

**Versioning History:**

The ontology maintains complete version history. For any point in time, the exact ontology content is available. This enables audit: "What was the ontology version on 2026-05-15 when this decision was made? What entities existed? What policies were in force?"

The version history is immutable. Once a version is published, it cannot be modified. This prevents retroactive rewriting of governance history.

**Governance of Ontology Changes:**

Ontology changes are themselves subject to governance. A change to the Charter Store (the policy baseline) is a decision. That decision may require approval.

Example: An organization wants to raise the entropy threshold for service deployments from 0.70 to 0.65 (making governance stricter). This Charter Store change goes through:

1. Draft change proposal
2. Evaluate entropy quotient of the change itself (Does stricter governance change the organization's risk posture? Does it require investigation?)
3. Route to appropriate authority (typically Chief Governance Officer or Chief Risk Officer)
4. Authority approves or denies
5. If approved, new version of ontology is created (e.g., v2.15.0)
6. New version is deployed to all Sentinel instances
7. All future decisions use the new thresholds

The governance of governance ensures policy changes are intentional and auditable.

## Ontology as Living Artifact

The Entropositive Ontology is a living artifact, continuously updated as the organization evolves.

**Daily Updates:**

Automated processes run nightly to:
- Discover new services deployed in the past 24 hours
- Identify services that have been decommissioned
- Detect changes in dependencies
- Update authority based on organizational changes (people hired, fired, roles changed)
- Recalculate degree centrality and PageRank for all entities

**Discovery and Addition:**

When new entities are discovered (through governance blind spot incidents), they are added to the ontology:

1. New entity is discovered (e.g., "There is a service we did not know about")
2. Entity is analyzed and added to ontology
3. Dependencies are discovered and mapped
4. Authority is assigned
5. Policies are determined
6. New ontology version is created
7. All future decisions incorporate the new entity

**Deprecation and Removal:**

When entities are no longer needed:

1. Deprecation is announced (service owner says "We are retiring this service on 2026-12-31")
2. Entity is marked as deprecated in ontology (ValidTo: 2026-12-31)
3. Governance gates are configured to warn on actions against deprecated entities
4. After ValidTo, actions against the entity are denied
5. After 90 days of deprecation, entity is removed from active reasoning
6. Entity remains in version history for audit purposes

The ontology reflects the organization's actual state, not its aspirational state. If a service is in production, it is in the ontology. If it has been decommissioned, it is marked as deprecated. The ontology tells the truth about what exists.

## Technical Implementation

For architects implementing Entropositive governance systems, ontology implementation typically uses:

**Graph Database Backend:**
- Neo4j, AWS Neptune, or equivalent
- Nodes represent entity instances
- Edges represent relationships
- Properties represent entity and relationship attributes
- Graph queries provide dependency analysis, authority routing, scope calculation

**Version Control:**
- Ontology changes are committed to version control (Git)
- Every version is tagged (v1.0.0, v1.1.0, etc.)
- Change history is auditable
- Rollback to previous versions is possible

**API Interface:**
- Ontology is queried through REST API
- Sentinel calls ontology API to resolve entities, calculate degree centrality, route approval
- External systems can query ontology to understand governance structure

**Integration Points:**
- Service deployment systems register new services with ontology
- Identity management systems update authority mappings
- Change management systems update status of entities being modified
- Monitoring systems detect dependencies and update dependency graph

**Temporal Queries:**
- Ontology supports time-travel queries: "What was the ontology state on 2026-05-15?"
- This enables audit of decisions against the ontology that was in force at the moment of decision
- Temporal queries use archived versions from version control

## Summary

The Entropositive Ontology is the formal specification of an organization's governance landscape. It includes entity types and instances, relationships and dependency graphs, authority domains and delegations, and the policy baseline (Charter Store).

The ontology is the foundation of entropy-based governance. Entropy scoring requires accurate ontology. Approval routing requires accurate authority mappings. Evidence generation requires accurate policy baseline.

The ontology is a living artifact, continuously updated as the organization evolves. It is versioned and auditable. Every decision can be audited against the exact ontology that was in force when the decision was made.

For organizations deploying governance, building and maintaining the Entropositive Ontology is not a setup cost. It is an ongoing operational obligation. The investment in ontology accuracy directly pays off as governance accuracy.
