# Release Readiness Flow

## Purpose

This graph defines the minimum release path.

## Mermaid Diagram

```mermaid
flowchart LR
    planned["planned"]:::workflow
    scaffolded["scaffolded companion docs"]:::public
    review["data / safety / governance review"]:::workflow
    publicArtifact["public HF artifact"]:::release
    released["released"]:::release

    planned --> scaffolded --> review --> publicArtifact --> released

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- Companion docs precede release.
- Release needs public artifact evidence.

## Boundary Notes

- No artifact jumps from private source to released status.
- Public demos need safety and secrets review.

## Follow-Up Actions

- Store review records before release.
- Update GitHub and HF links together.
