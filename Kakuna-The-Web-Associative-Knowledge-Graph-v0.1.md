# Kakuna — The Web: Associative Knowledge Graph and Rampancy Prevention

**Status:** Proposed architecture  
**Version:** 0.1  
**Project:** Kakuna  
**Related components:** The Fool, five specialist models, ONI, DEEPDREEM, Toy Box, WEEdle

## 1. Objective

The Web is Kakuna's persistent, machine-readable network of observations, questions, hypotheses, calculations, conclusions, and the relationships between them.

It is inspired by interconnected-note systems such as Obsidian's graph view, but it is more than a visualization. It is an underlying knowledge structure that The Fool and specialist models can query, extend, challenge, and investigate.

The Web should allow connections between any two items, including connections that initially appear unlikely, unrelated, or nonsensical.

**Exploration must remain open. Acceptance must remain disciplined.**

## 2. Core concepts

### 2.1 Nodes

A node is an individually identifiable record. Possible node types include:

- Observation
- Evidence
- Question
- Hypothesis
- Inference
- Prediction
- Reconstruction
- Calculation
- Conclusion
- Assumption
- Experiment
- Source
- Investigation
- DEEPDREEM review
- Correction

Each node receives a permanent unique identifier. Its identity must not depend on its current wording, interpretation, or status. Revisions must preserve the original content and history.

### 2.2 Edges

An edge is a separately identifiable relationship between nodes.

Possible relationship types include:

- Supports
- Contradicts
- Derived from
- Similar to
- Associated with
- Precedes
- Follows
- Causes
- May cause
- Depends on
- Assumes
- Questions
- Explains
- Reopens
- Refines
- Supersedes
- Correlates with

Relationship types must not imply more certainty than the evidence warrants. For example, `correlates_with` must not be treated as `causes`.

Every edge has its own provenance, status, timestamp, and revision history.

### 2.3 Graph views

The visual graph is a view of the underlying records, not the authoritative data store. It may display local connections, whole-project connections, relationships grouped by topic or time, conflicts, unresolved questions, disconnected nodes, and provenance paths.

A visual line between two nodes must never conceal the type or epistemic status of the relationship.

## 3. Unrestricted exploration and Transpolation

The Fool may propose a connection between any two nodes. A connection does not need to be likely, conventional, or immediately useful to be recorded as a hypothesis.

This enables **Transpolation**, the combined exploration of three directions:

- **Retrospection:** Explore backward through origins, earlier observations, prior interpretations, and historical context.
- **Interpolation:** Explore relationships and possible missing links between known information.
- **Extrapolation:** Explore implications and possibilities beyond currently available information.

These are complementary exploration directions, not mandatory stages or proof procedures.

A proposed connection must be clearly marked as proposed. Creating a connection does not establish that the relationship is real.

The system should preserve unusual connections for later examination without promoting them to established knowledge.

## 4. Epistemic status

Nodes and edges should carry explicit status information.

| Status | Meaning |
|---|---|
| Proposed | Generated or suggested; not yet adequately investigated. |
| Supported | Evidence currently favours the claim or relationship. |
| Challenged | Relevant counterevidence, contradiction, or concern has been raised. |
| Verified | Passed a defined verification procedure within a stated scope. |
| Rejected | Investigated and found unsupported, contradicted, or invalid under stated assumptions. |
| Unresolved | Available information does not settle the matter. |
| Quarantined | Integrity, provenance, or dependency concerns prevent normal use. |
| Superseded | A newer record replaces it for current use, while the old record remains preserved. |

Status is not a universal truth value. Verification must identify what was tested, by which procedure, and within what scope.

A rejected item remains part of the historical record. It must not be treated as currently supported merely because it remains stored.

## 5. Provenance requirements

Every node and edge must preserve enough information to identify its origin and history.

Suggested common fields:

- Unique identifier.
- Record type.
- Creation and last-updated timestamps.
- Creator or proposing component.
- Source record identifiers.
- Source time ranges, where applicable.
- Method or process used to generate the record.
- Model and version, where applicable.
- Epistemic status.
- Assumptions and dependencies.
- Revision history.
- Verification history.

For observations, preserve the original source reference wherever possible. A transcription, feature extraction, summary, or model interpretation must link back to the source recording or observation from which it was derived.

For edges, additionally preserve:

- Source node identifier.
- Target node identifier.
- Relationship type.
- Who or what proposed the relationship.
- Why it was proposed.
- Evidence offered for and against it.
- Whether it was proposed independently or after exposure to another model's conclusion.

Missing provenance must be represented as missing. The system must not invent an origin to fill a gap.

## 6. Dependency and evidence inheritance

Derived claims must retain links to the records on which they depend. If a hypothesis depends on a proposed connection, that dependency must remain visible.

When an underlying node or edge is challenged, rejected, or quarantined:

1. Identify all dependent records.
2. Mark affected conclusions for review.
3. Preserve their existing status history.
4. Do not automatically declare every dependent claim false.
5. Reassess each dependent claim against its remaining independent evidence.

A conclusion may survive the rejection of one dependency if other evidence supports it. Record that reassessment.

**A connection cannot become evidence for its own existence merely because other connections depend on it.**

Repeated use of a claim does not create independent evidence. Multiple derived records that trace back to one source must not be counted as multiple independent confirmations.

## 7. Ghost files and rampancy prevention

### 7.1 Working definition

A **ghost file** is a node, edge, or derived claim whose origin, source, or dependency chain is missing, broken, or falsely represented.

Examples include:

- A claim with no traceable source.
- A connection whose proposing event has been lost.
- A derived conclusion whose dependencies cannot be retrieved.
- A model-generated statement reintroduced as an observation.
- A repeated hypothesis that appears independently supported but traces to one unsupported origin.
- A record whose provenance points to a nonexistent or altered source.

A missing source does not automatically prove that the content is false. It means the system cannot currently establish its provenance.

### 7.2 Rampancy risk

A possible rampancy pathway occurs when unsupported information becomes self-reinforcing:

1. A model proposes an unsupported connection.
2. Another model uses it as an assumption.
3. A later process treats the resulting conclusion as supporting evidence.
4. Repeated references create the appearance of independent confirmation.
5. The original unsupported connection becomes embedded in further reasoning.

This is a risk to investigate and prevent, not a claim that every unsupported connection causes rampancy.

### 7.3 Prevention rules

1. Every node must have an origin record or an explicit `origin_unknown` state.
2. Every edge must have a proposer and a creation event.
3. Derived claims must preserve their dependencies.
4. Repetition must not increase evidential strength.
5. Model-generated hypotheses must never silently become observations.
6. Missing or broken provenance must trigger an integrity warning.
7. Quarantined records must remain inspectable and recoverable.
8. A quarantined record must not silently participate as established evidence.
9. Reassessment must be possible if provenance is later recovered.
10. No historical record may be silently rewritten or deleted to resolve an integrity problem.

### 7.4 Quarantine behavior

When a provenance or integrity failure is detected:

- Preserve the affected record and its history.
- Mark it `quarantined`.
- Record the reason, detection time, and detecting process.
- Identify downstream dependencies.
- Prevent it from being treated as verified evidence.
- Allow controlled investigation and restoration.
- Preserve the result of every restoration or rejection decision.

Quarantine is a handling state, not a declaration that the underlying idea is false.

## 8. The Fool's graph responsibilities

The Fool may:

- Search for nodes related by content, time, source, or structure.
- Propose new edges between any nodes.
- Generate questions from unexpected associations.
- Identify contradictions and shared assumptions.
- Trace conclusions back to their origins.
- Identify circular reasoning and dependency loops.
- Detect apparent independent confirmations that share one source.
- Ask specialists to investigate proposed connections.
- Prioritize unexplored or high-value relationships.
- Preserve unusual, unresolved, and rejected connections.

The Fool must distinguish what was directly observed, inferred, reconstructed, predicted, hypothesized, and what remains unknown.

The Fool is not the final judge of truth. Its own proposed nodes and edges are subject to the same provenance, challenge, and correction requirements as those created by specialists.

## 9. DEEPDREEM graph review

DEEPDREEM should examine the graph across sessions, not only the newest records.

Its responsibilities include:

- Revisit unresolved and quarantined relationships.
- Search for connections across previously separate subjects.
- Re-examine rejected explanations when new evidence appears.
- Identify circular dependencies and unsupported evidence chains.
- Find claims whose apparent support comes from one repeated source.
- Recheck important calculations and their inputs.
- Examine whether a change in one node affects dependent conclusions.
- Record new associations as proposed until investigated.
- Preserve the exact graph state and records examined during each review.

Every DEEPDREEM session must create an immutable review record. A later session may challenge an earlier review.

DEEPDREEM must not rewrite the graph's history to make a new interpretation appear inevitable.

## 10. Interaction with ONI and the Toy Box

ONI challenges certainty claims. The Web supplies the provenance and dependency paths needed to investigate them.

When ONI is triggered:

- Preserve the challenged belief.
- Trace its supporting and opposing evidence.
- Identify shared source material and assumptions.
- Examine whether specialists' agreement is genuinely independent.
- Record each specialist's challenge response.
- Link the challenge record to all relevant nodes and edges.

The Toy Box may contain challenged beliefs and persistent anomalies. It should link to relevant graph records rather than copy them into an isolated store.

A Toy Box entry remains historically available even if later supported, rejected, or resolved.

## 11. Suggested development sequence

### Phase 1 — Graph records

- Define node and edge schemas.
- Assign permanent identifiers.
- Store timestamps and provenance.
- Preserve immutable revision events.
- Support retrieval by identifier.

**Success criterion:** Nodes and edges can be saved and reconstructed with their histories intact.

### Phase 2 — Typed relationships

- Implement relationship types.
- Implement epistemic statuses.
- Link derived records to their dependencies.
- Support multiple competing relationships.

**Success criterion:** Two nodes can have several separately recorded relationships without conflating their meanings or statuses.

### Phase 3 — Provenance and integrity checks

- Detect missing origins.
- Detect broken source references.
- Trace dependency chains.
- Identify circular support and repeated-source confirmation.
- Implement quarantine and restoration records.

**Success criterion:** A deliberately introduced ghost file is detected, quarantined, and prevented from silently functioning as established evidence.

### Phase 4 — Transpolation

- Implement retrospective graph traversal.
- Implement interpolation and association searches.
- Implement exploratory extrapolation.
- Allow The Fool to propose unusual connections.
- Preserve all proposed connections as hypotheses until investigated.

**Success criterion:** The Fool can propose an unexpected connection while preserving its speculative status and source trail.

### Phase 5 — DEEPDREEM integration

- Review the graph across sessions.
- Revisit unresolved and quarantined records.
- Identify dependency changes.
- Preserve immutable review records.
- Allow later reviews to challenge earlier reviews.

**Success criterion:** New evidence can change a relationship's current status without destroying its earlier history.

## 12. Illustrative data records

These examples are conceptual, not final schemas. Identifiers and timestamps must be generated by the implementation.

### Example node

```json
{
  "node_id": "OBS-00001",
  "type": "observation",
  "content": "Measured pitch increased during this recording segment.",
  "source_ids": ["WEEdle-SESSION-001"],
  "created_at": "2026-12-12T20:00:00Z",
  "created_by": "WEEdle-ANALYSIS-001",
  "epistemic_status": "observed",
  "origin_unknown": false
}
```

### Example proposed edge

```json
{
  "edge_id": "EDGE-00001",
  "from_node": "OBS-00001",
  "to_node": "HYP-00001",
  "relationship": "supports",
  "created_by": "THE-FOOL",
  "created_at": "2026-12-12T20:05:00Z",
  "reason": "The observation may be consistent with the hypothesis.",
  "epistemic_status": "proposed",
  "evidence_ids": ["OBS-00001"],
  "assumption_ids": [],
  "revision_history": []
}
```

## 13. Guiding principles

1. Explore any connection; do not automatically believe it.
2. Every node needs an origin or an explicit unknown-origin state.
3. Every edge needs its own provenance.
4. Preserve the difference between observations and interpretations.
5. Preserve dependencies between derived claims.
6. Repetition is not independent confirmation.
7. Missing provenance is an integrity problem, not proof of falsity.
8. Quarantine without erasing.
9. Preserve rejected and superseded relationships for historical review.
10. Let new evidence reopen old possibilities.
11. The Fool's own conclusions are challengeable.
12. The visual graph must never replace the underlying evidence record.

## 14. Long-term objective

The Web should give Kakuna an associative memory that can explore connections across time, subject, modality, and specialist domain.

It should support curiosity without allowing speculation to disguise itself as knowledge.

**The Web should be free to connect everything, but every connection must remember where it came from.**

**A system that forgets the origins of its own thoughts risks mistaking its echoes for evidence.**
