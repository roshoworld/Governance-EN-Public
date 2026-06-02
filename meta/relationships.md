# Enterprise Governance in Times of AI — Chapter Relationship Map

> For Qaori Alter and GraphRAG use. Not published in GitBook.

## Narrative Flow (reading order dependencies)

```
00-Front-Matter (README)
    ↓
ch01 → ch02 → ch03 → ch04             (Part I: The Problem)
    ↓
ch05 → ch06 → ch07 → ch08             (Part II: The Framework)     ← core theory
    ↓
ch09 → ch10                           (Part III: The Implementation) ← technical
    ↓
ch11 → ch12 → ch13                    (Part IV: The Operational)
    ↓
ch14 → ch15                           (Part V: The Strategic)
    ↓
Appendices A-H                         (Reference & Technical Specs)
```

## Key Concept Dependencies

- ch06 (Entropositive Principle) requires ch05 (Entropy as Unit of Governance)
- ch07 (DHG) requires ch06 (Entropositive Principle)
- ch09 (Sentinel) is the technical implementation of ch07 (DHG)
- ch11 (Entropositive Ontology) is the data model underlying ch09 (Sentinel)
- Appendix A (Technical Methodology) expands ch05+ch06 for technical readers
- Appendix G (Digital Twin) expands ch11 for implementation teams

## Entry Points by Reader Profile

| Reader type | Recommended entry | Then |
|------------|-------------------|------|
| Executive / policy maker | ch01 → ch04 → ch15 | skim ch05-06 for theory |
| Enterprise architect | ch05 → ch06 → ch07 → ch09 | Appendix A, G |
| CISO / compliance officer | ch01 → ch06 → ch14 | Appendix B, F |
| Implementation team | ch09 → ch10 → ch11 → ch12 | Appendices C, D |
| AI governance researcher | ch05 → ch06 → ch07 → Appendix A | ch14 for regulatory |
