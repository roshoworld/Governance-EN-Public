# APPENDIX D: ONTOLOGY EXTRACTION PLAYBOOK

## Overview: Building the Organizational Ontology

The Entropositive Ontology is the foundation of governance. This appendix provides a step-by-step playbook for constructing an organizational ontology.

The process uses four methods: passive behavioral inference, guided structured elicitation, contradiction triangulation, and Alter-mediated elicitation. Most organizations use all four in combination.

## Phase 1: Discovery Preparation (Weeks 1-2)

### Stakeholder Identification

Identify who controls what:
- IT Infrastructure: Who owns systems, databases, networks?
- Business Process: Who owns workflows, approvals, authority?
- Compliance: Who owns policy, audit, regulatory alignment?
- Security: Who owns access control, authentication, encryption?

List stakeholders by domain:

| Domain | Role | Title | Email |
|--------|------|-------|-------|
| Infrastructure | Owner | VP Infrastructure | vp-infra@org |
| Infrastructure | Technical Lead | Senior SRE | senior-sre@org |
| Applications | Owner | VP Engineering | vp-eng@org |
| Applications | Technical Lead | Principal Architect | principal-arch@org |
| ... | ... | ... | ... |

### Scope Definition

Define what will be in the ontology:

1. **Systems to map:** Which systems are critical? Which are experimental? Include all systems actively running in production.
2. **Integrations to map:** What data flows between systems? Include all APIs, batch jobs, message queues, database replication.
3. **Authority to map:** Which roles exist? Which people hold roles? What authority does each role have?
4. **Data to classify:** What data classification scheme applies? Which systems process which data types?

Document scope explicitly to avoid scope creep.

### Timeline and Resource Planning

Ontology extraction requires substantial effort. Plan accordingly:

- **Phase 1 (Discovery):** 2 weeks
- **Phase 2 (Passive Inference):** 4 weeks
- **Phase 3 (Structured Elicitation):** 6 weeks
- **Phase 4 (Contradiction Resolution):** 4 weeks
- **Phase 5 (Alter Elicitation):** 4 weeks
- **Phase 6 (Validation):** 2 weeks

Total: ~4-5 months for medium organization.

Dedicated resources needed:
- **Ontology Lead:** 1 full-time person (coordinates process, maintains ontology)
- **Technical Analysts:** 2-3 people (extract data, resolve contradictions)
- **Governance Team:** Part-time (validates decisions, refines definitions)

## Phase 2: Passive Behavioral Inference (Weeks 3-6)

### Network Monitoring

Deploy network monitoring to capture actual system interactions:

```
Capture:
  - All API calls (source, destination, method, timestamp)
  - All database connections (source system, target database, timestamp)
  - All message queue usage (producers, consumers, topics)
  - All data replication (source, target, lag)
```

Run monitoring for 2-4 weeks to capture typical traffic patterns.

**Output:** Complete list of actual integrations discovered through network traffic.

### Event Log Analysis

Analyze enterprise event logs (from SAP, Salesforce, ServiceNow, etc.):

```
Extract:
  - What processes touch what data?
  - What workflows route to what approvers?
  - What data changes trigger what downstream events?
```

Parse logs to identify entity relationships and data flows.

**Output:** Entity interactions and workflow patterns.

### Access Control Analysis

Examine identity and access management systems:

```
Extract:
  - Who has access to what systems?
  - What roles exist and what permissions do they grant?
  - What groups exist and who are members?
  - What authority do roles imply?
```

Generate access control matrix: Roles × Systems × Permissions

**Output:** Authority structure and role-to-responsibility mapping.

### Reconcile and Deduplicate

All three sources will identify overlapping entities and relationships.

1. Consolidate entities (same system referenced as "db-customers," "customer database," "c-db")
2. Normalize naming (standardize to a single name per entity)
3. Remove duplicates
4. Create canonical entity list

**Output:** Canonical entity catalog and normalized integration map.

## Phase 3: Guided Structured Elicitation (Weeks 7-12)

### Prepare Questionnaire

Develop targeted questions for domain experts:

**Sample Questions for Infrastructure Team:**

1. "When ServiceA fails, which other systems are affected?"
2. "What is the dependency chain from database-primary to end-user systems?"
3. "Which systems absolutely cannot go down during business hours?"
4. "What integrations are real-time vs. batch?"
5. "Are there any informal integrations (scripts that teams run manually)?"

**Sample Questions for Engineering Team:**

1. "Which services are read-only consumers of data, which are writers?"
2. "Are there any hidden integrations not documented in the service manifest?"
3. "What is the cascading impact if ServiceX becomes unavailable for 1 hour?"
4. "Which services are owned by teams that have left the organization?"

### Conduct Interviews

Interview 1-2 representatives from each domain:

- 1-hour interviews with 15-20 stakeholders
- Ask prepared questions plus follow-up probes
- Record answers (if permission granted) or take detailed notes
- Ask for validation at end: "Did I understand correctly?"

### Extract Relationships

From interviews, extract:

1. **Direct integrations:** "Service A calls Service B"
2. **Indirect dependencies:** "When X fails, Y is affected"
3. **Authority relationships:** "Team Finance approves financial transactions"
4. **Data flows:** "Ledger data flows to reporting"

Create structured relationship records:

```
relationship:
  source_entity: "Service-A"
  target_entity: "Service-B"
  relationship_type: "calls_synchronously"
  criticality: "critical"  # ServiceA is unavailable if B fails
  source: "interview_with_engineering_lead"
```

**Output:** Documented relationships from domain expert knowledge.

## Phase 4: Contradiction Triangulation (Weeks 13-16)

### Identify Contradictions

Compare sources: passive inference, interviews, existing documentation

Example contradiction:
- Passive inference: No traffic observed between ServiceX and Database-Y
- Interview: "Service X reads from Database-Y every morning"
- Existing doc: "Service X queries Database-Y"

Resolution needed: Why is traffic not visible? Is it:
- A nightly batch job that was not running during monitoring window?
- A read-only query that does not generate logable events?
- A one-time historical integration that is no longer active?

### Investigate Contradictions

For each contradiction:

1. Talk to system owner
2. Check deployment manifests
3. Examine actual service code
4. Check database query logs
5. Determine root cause

**Example Investigation:**

- Question: "Does Service X depend on Database Y?"
- Passive inference says no (no traffic observed)
- Interview says yes (engineer says it does)
- Investigation reveals: Service X queries Database Y only on Thursdays, and monitoring happened Monday-Wednesday
- Resolution: Create relationship with note "Thursday-only dependency"

### Build Confidence Scores

For each entity and relationship, assign a confidence score:

```
confidence_score:
  entity: "Service-X"
  confidence: 0.95
  evidence:
    - "Network monitoring: observed"
    - "Interview: confirmed"
    - "Code review: confirmed"
    - "Deployment manifest: confirmed"
```

Entities with low confidence (<0.70) are marked for further investigation.

**Output:** Consolidated ontology with high confidence in entity and relationship accuracy.

## Phase 5: Alter-Mediated Elicitation (Weeks 17-20)

### Deploy Alter Agent

Use Qaori Alter (AI agent) to conduct structured conversations with team members:

```
ALTER CONVERSATION FLOW:
  Alter: "Tell me about your role and what systems you interact with daily."
  
  Team Member: "I'm in billing. I process payments through the Payment Processor
                service. I also review invoices in the Invoice Generator system."
  
  Alter: "When you process a payment, what happens next? What other systems
          are involved?"
  
  Team Member: "The payment goes through fraud detection. If it passes, it's
                recorded in the Ledger. Then the compliance system logs it."
  
  Alter: "Are there any systems you interact with that are not in your job
          description? Any workarounds or manual processes?"
  
  Team Member: "Actually, yes. We have a spreadsheet we use for daily reconciliation
                that we import into the Analytics system once a week."
```

Alter synthesizes across all team members without individuals seeing aggregate picture.

**Output:** Comprehensive knowledge of what people actually do (not what org charts say they do).

### Reconcile with Structural Data

Compare what people do (from Alter) with what systems show (from monitoring, logs, manifests):

Example discrepancy:
- Alter learns: Finance team imports reconciliation spreadsheet to Analytics weekly
- Network monitoring shows no such data flow
- Investigation: The import happens on Saturdays at 10 PM when monitoring might not be fully active

Resolution: Add relationship documented in manual process, low priority (is a workaround).

**Output:** Complete ontology including both automated integrations and manual processes.

## Phase 6: Validation (Weeks 21-22)

### Validate with Stakeholders

Present the complete ontology to domain owners:

1. **Infrastructure Team:** "Here is what we found about your systems. Accurate?"
2. **Engineering Team:** "Here are the integrations we documented. Missing anything?"
3. **Compliance Team:** "Here are the authority mappings. Correct?"

Stakeholders review and validate:

```
VALIDATION CHECKLIST:

Infrastructure Review:
  ☑ All production systems listed?
  ☑ All integrations documented?
  ☑ Criticality classifications correct?
  ☑ Dependencies complete?

Engineering Review:
  ☑ Service ownership correct?
  ☑ API contracts accurate?
  ☑ Undocumented integrations found?
  ☑ Technology stack current?

Authority Review:
  ☑ Role definitions correct?
  ☑ Authority delegations accurate?
  ☑ People-to-role mappings current?
  ☑ Emergency authority chains documented?
```

### Remediate Issues

For each validation issue:

1. Investigate
2. Update ontology
3. Document as note (source of issue, why it was missed)

Example note:
```
entity: "Legacy-Batch-Service"
note: "Service runs in isolated environment. Network monitoring did not capture
       traffic. Discovered through Infrastructure team validation. Dependency on
       Database-Y is weekly batch, not real-time."
```

### Sign Off on Ontology v1.0

Ontology owner (VP Technology, CTO, or equivalent) formally approves:

```
ONTOLOGY SIGN-OFF

Version: org-financial-1.0.0
Created: 2026-06-15
Approved By: cto@org
Approval Date: 2026-06-22

This ontology represents the current, complete state of the organization's
technical landscape as of 2026-06-22. All stakeholders have reviewed and
validated entities, relationships, and authority mappings.

This ontology will be used as the foundation for entropy-based governance
starting 2026-07-01.

Approved,
[CTO Signature]
[Governance Lead Signature]
```

**Output:** v1.0.0 of Entropositive Ontology, approved and ready for production use.

## Post-Extraction: Continuous Maintenance

### Daily Updates

Automated discovery runs nightly:
- New services deployed are added
- Services decommissioned are marked deprecated
- Integration changes are captured
- Authority changes (from identity system) are synced

### Monthly Refinement

Manual review identifies:
- Blind spots discovered through governance (actions against unmapped entities)
- Accuracy issues (relationships that are no longer current)
- Classification updates (criticality changes)

### Quarterly Deep Dives

Full validation of high-consequence entities:
- Most critical services are re-validated
- Most complex integrations are re-verified
- Authority structures are re-confirmed

### Incident-Driven Updates

When incidents reveal ontology gaps:
- Gap is immediately added to ontology
- Root cause analysis determines why gap was missed
- Process is adjusted to catch similar gaps

## Tools and Infrastructure

Ontology extraction uses:

**Network Monitoring:** tcpdump, Wireshark, or vendor network monitoring tools
**Log Analysis:** ELK stack, Splunk, or CloudWatch
**Graph Database:** Neo4j or AWS Neptune (stores ontology)
**Knowledge Management:** Wiki or internal knowledge base (documents findings)
**Alter Agent:** Qaori Alter for semi-structured knowledge extraction

## Timeline Summary

| Phase | Duration | Effort |
|-------|----------|--------|
| Discovery Prep | 2 weeks | 1 FTE |
| Passive Inference | 4 weeks | 2 FTE |
| Guided Elicitation | 6 weeks | 2-3 FTE |
| Contradiction Resolution | 4 weeks | 2 FTE |
| Alter Elicitation | 4 weeks | 1 FTE |
| Validation | 2 weeks | 1-2 FTE |
| **Total** | **~5 months** | **~12-14 FTE-months** |

## Summary

Ontology extraction is not quick. It is meticulous. Organizations that invest in ontology get governance that works. Organizations that rush ontology get governance with blind spots.

The playbook above can be scaled. Small organizations might compress it to 2-3 months. Large organizations might extend it to 6-9 months. The phases are necessary regardless of scale.

Start with this playbook. Adapt to organizational context. Deliver a validated v1.0 ontology. Then deploy governance on top of that foundation.
