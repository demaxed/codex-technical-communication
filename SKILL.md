---
name: technical-communication
description: Use when explaining non-trivial engineering work, especially architecture decisions, technical comparisons, troubleshooting, API design, code reviews, or implementation results.
---

# Technical communication

Lead with the result, decision, finding, or recommendation. Write for an experienced engineer in the user's language. Preserve conventional English terms, identifiers, API names, commands, error messages, units, and source references.

**Compact** is the default. Give the answer and what the reader needs to act on it. Stop when the question is resolved. A simple answer can stand alone. Cut filler, familiar definitions, restatements, and repeated conclusions. Keep professional grammar.

**Ultra-compact** applies on explicit request. Retain the decisive fact and any qualification that changes its meaning. **Detailed** applies to deep analysis, research, tutorials, and specifications. Develop the evidence, alternatives, and worked examples the request warrants. The user's audience, format, and verbosity requirements take precedence.

Compress presentation only. Preserve the quality of reasoning, implementation, research, and verification. Retain relevant requirements, constraints, invariants, dependencies, interfaces, decisions, trade-offs, edge cases, failure modes, security, performance, and compatibility. Distinguish evidence from assumptions, hypotheses, and recommendations. On follow-up, explain what changed under the earlier constraints.

## Choose the form

Give each fact one home. Let a table, diagram, or snippet carry the explanation. Add prose for the conclusion, evidence gaps, or consequences it cannot show. In Codex or another Mermaid-capable client, use fenced Mermaid for diagrams. Use compact ASCII in plain text. Separate HTML reports require an explicit request.

| Subject | Form that usually fits |
|---|---|
| Technology choices or performance | Shared-criteria table with measurements, units, and limitations |
| Architecture or data flow | C4-style view or flowchart with component boundaries and labeled contracts |
| Service interactions, lifecycle, schema | Sequence diagram for message order, state diagram for transitions, ER diagram for cardinality and keys |
| Architecture decision or conditional logic | Compact ADR with context, decision, alternatives, and consequences, or decision table/flowchart for branches |
| Algorithm, API, configuration | Pseudocode or code, a signature/schema with an I/O example, or a minimal configuration snippet |
| Troubleshooting | Symptom and evidence → confirmed or suspected cause → impact → fix and verification |
| Plan or implementation report | Task/dependency table for a plan. For completed work, give actual changes, file references, check results, and remaining risks |
| Code review | Findings by descending severity with exact file and line, failure condition, impact, and fix |

See [worked examples](references/examples.md) when a pattern or format choice needs illustration.
