# CHAPTER 10: SIEGFRIED – LEGACY TRANSFORMATION AT SCALE

## The Legacy Problem Is Strategic, Not Technical

Most enterprise organizations operate with legacy systems. Not as artifacts to be tolerated, but as critical infrastructure. A financial services organization has COBOL systems processing billions in transactions daily. A government agency has systems written in RPG running mainframes. A telecommunications company has legacy billing systems in Delphi that have become unmaintainable but are irreplaceable.

These systems are strategic. They contain irreplaceable business logic. They process mission-critical operations. They cannot simply be shut down or replaced. Yet they are increasingly problematic:

**Maintenance Cost:** Legacy systems require constant care. The engineers who understand them are retiring. Knowledge is leaving with them. The cost to maintain known functionality increases every year.

**Operational Velocity:** Modern applications ship updates in days. Legacy systems require months to implement changes. The velocity gap widens every year.

**Governance Opacity:** Legacy systems encode business logic entirely in code. Documentation was written decades ago, if at all. The actual behavior of the system is understood only by people who remember why the code was written that way. When those people leave, the actual behavior is unknown.

**Regulatory Risk:** Legacy systems are often ungovernable from a regulatory perspective. No one can explain the system's behavior to regulators. The audit trail is incomplete. The system lacks the governance instrumentation that regulators now expect.

These are not technical problems that better engineering can solve. These are structural problems inherent to legacy systems. The system existed before governance was thought about. Adding governance after the fact is difficult. Retrofitting governance infrastructure requires understanding the system first, and understanding legacy systems is exactly what is hard.

The economic pressure is substantial. European organizations spend €55 billion annually maintaining systems over ten years old. That is maintenance cost, not capability enhancement. The money goes to keeping the lights on, not to progress. Meanwhile, competitors with modern stacks can ship new features faster. The velocity gap translates directly to competitive disadvantage.

## Why Agency-Led Rebuilds Fail

The traditional response to legacy system problems is to rebuild. An organization contracts with a systems integrator (a "digital transformation agency"). The agency leads a rebuild project:

1. **Discovery phase (3-6 months):** The agency learns what the system does. Staff interviews, code reading, documentation review. The agency produces a specification.

2. **Design phase (2-3 months):** The agency designs a modern replacement system. Architecture is selected. Technology stack is chosen.

3. **Build phase (6-12 months):** The agency builds the new system to specification.

4. **Migration phase (2-4 months):** The agency migrates data and workflows from legacy to new system.

5. **Cutover (1 month):** The organization switches from legacy to new system.

Total project time: 12 to 24 months. Total cost: 5 to 20 million euros or more.

Failure rates are well-documented and sobering. Studies from the Standish Group and others show rebuild projects exceed budget, exceed timeline, and deliver reduced functionality. The primary failure reasons are remarkably consistent:

**Specification-Reality Gap:** The discovery phase uncovers what the legacy system was documented to do. But legacy systems often do things that were never documented. A billing system might handle twenty documented customer types and fifteen undocumented types (created through custom modifications over decades). The specification describes the documented behavior. The new system handles the documented types correctly and the undocumented types incorrectly. When cutover happens, the undocumented cases fail.

**Knowledge Loss:** The people who understand why the legacy system does what it does are not available for the entire project. They have other jobs. They are not incentivized to spend six months in discovery. The agency extracts what knowledge they can, but misses context and edge cases.

**Scope Explosion:** During build phase, issues are discovered. The specification was incomplete. The agency proposes scope changes. Scope creep ensues. Timeline slips. Budget overruns.

**Integration Failure:** The legacy system is not isolated. It integrates with many other systems. The specification describes the main integration points. But unexpected dependencies are discovered during testing. Migration cannot proceed until those dependencies are understood and handled. Testing reveals surprises.

The fundamental problem is that rebuilds depend on specifying the legacy system correctly before building the replacement. But specifying a legacy system is hard. The system has decades of changes, patches, undocumented features, and workarounds. A human specification process cannot capture all of this.

Result: rebuilt systems handle the documented behavior correctly and the undocumented behavior incorrectly. The undocumented behavior, paradoxically, is often the most important to preserve. It is the customizations that make the system valuable to the organization. It is the edge cases that customers depend on. When the rebuilt system fails on undocumented behavior, rollback happens and the project becomes a multi-million-euro loss.

## Autonomous Analysis Changes the Economics

Siegfried is an autonomous code analysis system that reads legacy code directly and extracts a complete behavioral specification without relying on human recollection.

Instead of asking people what the system does, Siegfried reads the code and determines what it does. This has profound advantages.

**Completeness:** Siegfried analyzes the entire codebase. Every function, every decision point, every integration is examined. The analysis is complete. Unlike human specification, nothing is missed because someone did not remember it.

**Accuracy:** Siegfried's analysis reflects what the code actually does, including all the patches, workarounds, and undocumented customizations. There is no gap between documented behavior and actual behavior. The specification describes what actually happens.

**Edge Case Capture:** Human analysis misses edge cases. The specification says "customers" and thinks of the main use cases. Siegfried's analysis finds every code path. It finds the special cases, the error handling, the undocumented features. All of it is captured.

**Speed:** Human specification takes months. Siegfried's analysis takes days or weeks, depending on system size.

Siegfried supports legacy languages: COBOL, RPG, Delphi, VB6, legacy Java, mainframe assembler, and more. The analysis engine is language-agnostic. It extracts abstract syntax trees from any language and derives specification from the abstract structure.

The output of Siegfried analysis is a complete specification that reflects what the system actually does.

## The Isolation Principle Applied to Legacy Analysis

Siegfried follows the Isolation Principle: source code never leaves the client's infrastructure.

When an organization engages Siegfried, the process is:

1. Client provisions a fresh cloud account (in client's preferred cloud provider)
2. Client grants Qaori deployment access to that account only
3. Siegfried is deployed in the fresh account
4. Client uploads legacy source code to the account
5. Siegfried analyzes code entirely within the client's account
6. Specification is generated in the client's account
7. Specification is downloaded to client's infrastructure
8. When engagement ends, Siegfried is uninstalled
9. The account can be deleted or retained by client

The source code is never copied to Qaori systems. The analysis happens in infrastructure controlled by the client. When the engagement ends, the client owns the specification and the rebuilt system. Qaori's role is complete.

This matters for organizations with IP concerns. Legacy systems are often proprietary. Rebuilds involve understanding core business logic. Organizations want assurance that their most sensitive technical assets are not being analyzed on vendor infrastructure.

The Isolation Principle provides that assurance. Client infrastructure is the only place where client source code resides.

## Autonomous Transformation Pipeline

Once Siegfried has analyzed the legacy system and produced a specification, the specification feeds into the autonomous transformation pipeline.

The pipeline uses QAPAF v2 (Qaori Autonomous Programmatic Analysis Framework), which is Qaori's autonomous code generation system. QAPAF v2 is a system that takes specifications and generates production-quality code.

The transformation pipeline works as follows:

**Input:** Complete specification of legacy system behavior (from Siegfried analysis)

**Architecture Selection:** QAPAF v2 determines the optimal target architecture. For a COBOL billing system, this might be microservices on Kubernetes with PostgreSQL. For an RPG inventory system, this might be a monolithic service with Redis caching. The architecture is selected automatically based on the specification characteristics.

**Code Generation:** QAPAF v2 generates code implementing the specification. The code is generated according to NemoClaw policy enforcement standards. Every generated service includes governance instrumentation. Every API includes entropy-scored decision points.

**Dependency Integration:** QAPAF v2 integrates the generated system with the specification's identified dependencies. API contracts are generated. Integration tests are created.

**Governed Factory Quality:** The generated code is subject to Qaori's governed factory quality process. This means:
- Code is statically analyzed for correctness
- Security standards are enforced
- Performance tests are run
- Compliance checks are performed
- Output is deterministic and reproducible

The result is production-ready code that is completely specified, fully integrated, and governance-instrumented from the start.

## The Ontology Mapping Problem

A critical challenge in legacy transformation is ontology mapping: the legacy system's entities and relationships must be mapped to the modern system's entities and relationships.

Example: A legacy billing system has a table called "ACCT" that contains customer accounts. A modern system would have an entity called "Account" (or "Customer Account" or "BillingAccount" depending on naming conventions). The mapping is: legacy ACCT → modern Account.

But legacy systems often use cryptic naming. A table might be called "T2374." The entity it represents might not be obvious. Was it created for a specific customer? For a specific feature that has since been renamed or retired? The mapping requires understanding the legacy system's original design intent, not just the current tables.

Siegfried's analysis includes entity classification. The analysis determines what real-world entity each table represents: Customer, Account, Transaction, Agreement, etc. This classification feeds into the ontology mapping.

The mapped ontology becomes the ontology for the modern system. Entities are named clearly. Relationships are explicit. Governance is built on a clean ontology from day one.

## Practical Timeline

Traditional rebuild: 12 to 24 months.

Siegfried + QAPAF v2: weeks to a few months depending on system size.

How is this possible?

The traditional rebuild timeline includes discovery (learning what the system does). Siegfried eliminates this bottleneck through autonomous analysis.

The traditional rebuild timeline includes design (deciding how to build the replacement). QAPAF v2 automates this through architecture selection.

The traditional rebuild timeline includes manual code generation. QAPAF v2 automates this.

What remains is integration testing and validation, which cannot be fully automated. But even this is faster because the system is built to specification from the start. There are fewer surprises.

Example: A financial services organization has a COBOL system processing customer accounts. System size: 500,000 lines of code. Complexity: moderate to high (40+ integrations, 20+ custom data types).

Traditional rebuild: 18 months estimated, 24 months typical.

Siegfried + QAPAF v2: 8 weeks estimated. Week 1: Siegfried analysis. Week 2-3: Specification review and entity mapping. Week 4-6: QAPAF code generation and integration testing. Week 7-8: Validation and deployment preparation.

The timeline is radically shorter because bottlenecks are automated.

## When and How to Use Siegfried

Siegfried is appropriate for organizations that have:

**Legacy Systems That Are Business-Critical:** The system is central to operations. Downtime is expensive. Performance matters.

**Legacy Systems That Are Ungoverned:** The system cannot be described to regulators. Governance instrumentation is absent. Rebuild would include governance from the start.

**Legacy Systems With Knowledge Risk:** The engineers who understand the system are retiring or have left. Knowledge is at risk of loss. Rebuild captures knowledge in code.

**Legacy Systems With Velocity Constraints:** The organization needs to move faster. Modern stacks deliver features faster. The legacy system is a bottleneck.

Siegfried is less appropriate for:

**Legacy Systems With Unique Integration Patterns:** If the legacy system has integration patterns that are highly custom or undocumented, mapping to a modern architecture may require significant custom work.

**Legacy Systems With Performance Characteristics That Cannot Be Replicated:** If the legacy system is optimized in ways that are difficult to replicate (e.g., highly tuned mainframe performance), the modern replacement might not meet performance requirements without significant rearchitecture.

**Organizations Without Governance Readiness:** If the organization is not prepared to operate the rebuilt system under governance (they lack the ontology, they have not thought about threshold calibration, they lack approval workflows), then a build that includes governance instrumentation may not be usable.

## The Rebuild and Governance Unification

This is the critical insight about Siegfried: it does not just rebuild legacy systems. It rebuilds them as governable systems.

The rebuilt system:
- Has clean, explicit ontology from the start
- Integrates governance instrumentation at every decision point
- Produces Authorization Evidence Packs for high-entropy decisions
- Is compatible with Sentinel and DHG from day one
- Arrives at production with complete specification

This means legacy transformation becomes governance infrastructure deployment. The rebuilt system is immediately deployable under Sentinel and DHG governance.

The organization does not rebuild a legacy system and then retrofit governance. The organization rebuilds a legacy system with governance baked in. When the rebuilt system goes to production, it is already governed.

This is transformative for enterprise adoption. Organizations often say: "We cannot deploy governance infrastructure to our legacy systems. They are too complex. Retrofitting governance would require rewriting everything." Siegfried answers: "You can rebuild with governance. The rebuild is faster and cheaper than retrofit. When you are done rebuilding, you have a governable system."

## Siegfried Deployment Phases

A typical Siegfried engagement has clear phases.

### Phase 1: Scoping and Analysis Planning (Week 1)

Organization and Qaori agree on scope: which legacy system? What is the analysis target? What integrations matter?

### Phase 2: Autonomous Code Analysis (Weeks 2-4, depending on system size)

Siegfried analyzes the legacy codebase. Output: complete specification.

### Phase 3: Specification Review and Validation (Weeks 5-6)

The organization reviews the specification. Does it accurately represent the legacy system? Domain experts verify high-risk areas. Integration points are validated.

### Phase 4: Architecture and Ontology Mapping (Week 7)

QAPAF v2 selects the target architecture. Entities are mapped from legacy to modern ontology. Relationships are clarified. Authority domains are defined.

### Phase 5: Autonomous Code Generation (Weeks 8-10)

QAPAF v2 generates the replacement system according to architecture and specification.

### Phase 6: Integration Testing (Weeks 11-13)

The generated system is tested against the legacy system. Behavior is compared. Edge cases are verified.

### Phase 7: Governance Configuration (Weeks 14-15)

Thresholds are calibrated. Approval workflows are configured. Policies are set. Charter Store is initialized.

### Phase 8: Deployment and Cutover (Weeks 16-17)

The rebuilt system is deployed to production. Legacy system is decommissioned.

### Phase 9: Operational Handoff (Week 18)

Organization takes ownership of the rebuilt system.

Total: approximately 4-5 months for a mid-size legacy system.

## Why This Matters for Enterprise Governance Adoption

For enterprise organizations, Siegfried solves the legacy problem that has prevented governance adoption.

The objection has been: "We have governance requirements, but 60% of our critical systems are legacy. We cannot put governance on those systems without completely rebuilding them. Rebuilds take years and cost millions. We cannot afford that."

Siegfried changes the equation: "Rebuilds using Siegfried take months and cost less than traditional rebuilds. The rebuilt system comes with governance infrastructure included. Legacy transformation becomes governance deployment."

This is why Siegfried is essential to DHG enterprise adoption. Without a path to govern legacy systems, only greenfield systems are governable. With Siegfried, entire organizations become governable, legacy and modern together.

The window for legacy transformation is now. By August 2026, when EU AI Act enforcement takes effect, organizations will need to demonstrate governance over their AI and AI-adjacent decisions. Organizations that have rebuilt their legacy systems using Siegfried will have governance evidence. Organizations that have not will be attempting emergency retrofits.

Early-mover advantage accrues to organizations that commit to legacy transformation now.

## Summary

Siegfried is the autonomous code analysis system that makes legacy system transformation economically viable. It eliminates the discovery bottleneck that makes traditional rebuilds expensive and slow. It captures complete behavioral specification by analyzing code, not by interviewing people.

The rebuilt system arrives with governance instrumentation included. Legacy systems are transformed into modern, governable systems. This enables enterprises with extensive legacy infrastructure to adopt governance comprehensively.

Siegfried deployment is part of the overall governance deployment strategy. Organizations do not deploy Sentinel and then wonder how to govern their legacy systems. They deploy Siegfried to rebuild legacy systems with governance included, then deploy Sentinel across the entire organization—rebuilt systems and greenfield systems together.
