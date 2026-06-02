# Appendices

## Technical Reference Material

The appendices provide deep technical detail, standards specifications, deployment guides, case studies, and regulatory mappings.

### Contents

**Appendix A: The Entropositive Methodology (Technical)**
Mathematical foundation for entropy scoring. Includes formal definitions, equations, lookup tables for irreversibility categories, data classification multipliers, threshold configuration, and pseudocode for the entropy evaluation pipeline.

**Appendix B: VEIP v0.1.2 Standard Overview**
Standard for Authorization Evidence Packs. Details the structure for decision context, ontology state, entropy calculations, policy references, threshold comparisons, approval authority, and execution timestamps. Enables vendor-neutral interoperability.

**Appendix C: Charter Store Template and Versioning**
Complete template for machine-readable governance policies. Includes YAML examples, policy hierarchy structure, authority domain configuration, semantic versioning strategy, change processes, and archival procedures (S3 Object Lock with 7-year retention).

**Appendix D: Ontology Extraction Playbook**
Step-by-step guide for building organizational ontologies. Covers six-phase construction process (~4-5 months): discovery, passive behavioral inference, structured elicitation, contradiction triangulation, alter-mediated elicitation, and validation. Includes tooling recommendations.

**Appendix E: Case Study – Governance Entropy Drift Detection**
Real-world scenario showing 18-month governance degradation. Demonstrates how four drift vectors compound, what consequences result, how drift scoring would have detected the problem nightly, and the financial ROI of drift monitoring.

**Appendix F: Regulatory Framework Cross-Reference**
Mapping of DHG components to regulatory requirements: EU AI Act (Articles 9, 12, 14, 17), EU DORA Article 17, NIST AI RMF, MAS FEAT (Singapore), and emerging SEC guidance. Shows how DHG achieves compliance across multiple regulatory regimes.

**Appendix G: The Digital Twin Specification**
Complete specification for digital twins of governance structures. Covers ontology integration, policy baseline representation, execution history tracking, and drift measurement. Provides multiple views (system dependency, authority, entropy heatmap, drift timeline, audit trail) for different stakeholders.

**Appendix H: Hardware Enforcement Options**
Technical detail on hardware-based governance enforcement. Covers PCR (Platform Configuration Register) for boot verification, HSM (Hardware Security Module) integration, cryptographic processors, Tier 1 hardware-enforced stacks, and deployment patterns. Includes cost/complexity/security tradeoffs.

---

These appendices are reference material. Most readers will not read them sequentially. Instead, reference them when you encounter a concept that requires deeper technical detail.

