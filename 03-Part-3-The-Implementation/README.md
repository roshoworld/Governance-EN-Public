# Part 3: The Implementation

## Building Anti-Terminator Governance in Production

This section details the software and systems that implement Deterministic Hybrid Governance: Sentinel for modern systems and Siegfried for legacy transformation.

### What You'll Learn

**Chapter 9** details Sentinel, the implementation engine of anti-Terminator governance. Sentinel is deployed in the client's infrastructure at the execution boundary. Every decision crossing from decision-space into execution-space passes through Sentinel. Sentinel evaluates entropy, applies thresholds, generates evidence, and gates high-entropy decisions. This is pre-execution governance: no decision commits consequences without governance evaluation and cryptographic proof.

**Chapter 10** addresses Siegfried, the legacy system problem. Organizations with 40+ years of legacy infrastructure cannot simply rebuild from scratch. Siegfried autonomously analyzes legacy systems, extracts decision points, transforms them into governance-compatible interfaces, and enables legacy systems to participate in DHG. This is critical for enterprise adoption.

### Key Concepts Introduced

- **Sentinel:** Client-side governance runtime that intercepts decisions at execution boundary
- **Execution Boundary:** The moment when a decision transitions from proposal into committed consequences
- **Two-Plane Architecture:** Client plane (Sentinel in client infrastructure) + Control plane (Sanctuary, independent policy authority)
- **Authorization Evidence Pack (AEP):** Cryptographically-signed proof of governance evaluation before execution
- **Sanctuary:** Independent authority holding Charter Store (authoritative ruleset) and evidence ledger
- **Charter Store:** Machine-readable, versioned baseline of governance policies
- **Siegfried:** Autonomous legacy system transformation engine
- **Isolation Principle:** Client data never leaves client plane; governance executes in client infrastructure

### How This Implements the Framework

Parts 1-2 described the problem and the theoretical framework. Part 3 shows how the framework becomes operational software. Sentinel makes entropy scoring operational in real systems. Siegfried solves the legacy problem that makes DHG practically adoptable.

---

**Next:** [Chapter 9: Sentinel – The Client-Side Governance Runtime](CHAPTER-09-Sentinel-Client-Side-Governance-Runtime.md)

