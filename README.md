# Microsoft Fabric Medallion Architecture

> Private working draft

A reference design for simplifying a Microsoft Fabric platform by removing redundant processing, clarifying medallion-layer responsibilities, introducing appropriate incremental behavior, and governing orchestration.

## Core thesis

Bronze, Silver, and Gold are responsibilities—not folder names. A platform can use medallion terminology and still duplicate data, perform unnecessary full overwrites, scatter reporting logic, and run overlapping notebooks.

## Audience

- Data and analytics leaders
- Microsoft Fabric engineers
- Power BI architects
- Technical product and engineering leaders

## Common anti-pattern

```text
Mirrored source
    ↓
Second equivalent Bronze copy
    ↓
Repeated JDBC reads
    ↓
Frequent full Silver overwrite
    ↓
Report calculations spread across notebooks
    ↓
Overlapping schedules
```

## Target model

```mermaid
flowchart LR
    A[Governed mirrored Bronze] --> B[Incremental conformed Silver]
    B --> C[Report-focused Gold]
    C --> D[Power BI and analytics]
    E[Orchestrated pipeline] --> A
    E --> B
    E --> C
```

## Layer responsibilities

### Bronze

- Preserve source-aligned records and lineage.
- Avoid creating a second equivalent raw copy without a justified requirement.
- Capture ingestion or mirroring metadata.

### Silver

- Apply cleansing, normalization, and conformance.
- Detect created and updated records incrementally where valid.
- Preserve source keys and processing metadata.
- Enforce data-quality contracts.

### Gold

- Model stable business concepts for reporting.
- Centralize approved calculations.
- Optimize structures for Power BI and analytical use.
- Version important business definitions.

### Orchestration

- Control dependencies and execution order.
- Record run-level outcomes.
- Classify retries and failures.
- Support replay and reconciliation.
- Avoid overlapping schedules with unclear ownership.

## What to measure

- Capacity consumption
- Pipeline duration
- Data freshness
- Rows inserted, updated, rejected, and unchanged
- Duplicate processing avoided
- Failure and retry counts
- Time to recover from a failed run
- Power BI refresh duration

## Repository roadmap

- [ ] Add synthetic create/update dataset
- [ ] Add incremental merge pseudocode
- [ ] Add data-quality contract
- [ ] Add pipeline manifest example
- [ ] Add before/after architecture diagram
- [ ] Document late-arriving data and replay behavior

## Confidentiality

This repository must not include customer workspace names, table names, source-system identifiers, production notebooks, credentials, or unapproved performance metrics.

## Status

Private working draft. Not approved for public release.
