# GitHub Artifact Outline — Microsoft Fabric Medallion Architecture

> PRIVATE OUTLINE — DO NOT PUBLISH

## Proposed repository name

`fabric-medallion-architecture`

## Audience

- Data and analytics leaders
- Microsoft Fabric engineers
- Power BI architects
- Technical product and engineering leaders

## Core thesis

A Bronze–Silver–Gold label does not guarantee an efficient data platform. Layer responsibilities, incremental behavior, orchestration, data contracts, and operational evidence determine whether the architecture is reliable.

## Proposed repository structure

```text
fabric-medallion-architecture/
├── README.md
├── docs/
│   ├── anti-patterns.md
│   ├── target-architecture.md
│   ├── incremental-silver.md
│   ├── gold-modeling.md
│   ├── orchestration.md
│   └── observability.md
├── examples/
│   ├── incremental-merge-pseudocode.py
│   ├── data-quality-contract.yml
│   └── pipeline-manifest.yml
└── diagrams/
    └── before-after.md
```

## Artifact sections

1. Detect redundant Bronze copies
2. Assign clear responsibilities to each medallion layer
3. Replace full overwrites with incremental processing where valid
4. Preserve source keys, update timestamps, and processing metadata
5. Move report calculations into governed Gold models
6. Replace overlapping schedules with dependency-aware orchestration
7. Add data-quality gates and run-level observability
8. Define rollback, replay, and late-arriving-data behavior
9. Measure capacity, duration, freshness, and failure recovery

## Proposed before/after narrative

### Before

```text
Mirrored source → Duplicate Bronze copy → JDBC notebook reads →
Frequent full Silver overwrite → Report calculations spread across notebooks →
Overlapping schedules
```

### Target

```text
Governed mirrored Bronze → Incremental conformed Silver →
Report-focused Gold → Power BI
                ↑
       One orchestrated pipeline
```

## Public-safe rules

- Generalize all source system and workspace names.
- Do not publish customer table names.
- Do not state capacity savings until measured and approved.
- Treat code as illustrative reference patterns.
- Explain when full refresh is still appropriate.

## Review questions

- Should the artifact include runnable PySpark examples?
- Should it focus on architecture before implementation?
- Which observability metrics are most useful to demonstrate?
- Can a synthetic dataset illustrate create/update detection safely?
