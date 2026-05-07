# Artifact Status Map

## Purpose

This graph separates published repo status from planned Hugging Face artifact status.

## Mermaid Diagram

```mermaid
flowchart LR
    repo["GitHub index repo<br/>published / scaffolded"]:::public
    planned["HF artifact names<br/>planned"]:::workflow
    releaseReview["Release review"]:::workflow
    released["HF artifacts<br/>released"]:::release
    privateSource["Private development / corpora / evals<br/>private/not-public"]:::private

    repo --> planned
    planned --> releaseReview --> released
    privateSource -. cannot be published directly .-> released

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- A public index is not a release.
- Release requires evidence and review.

## Boundary Notes

- Private development material cannot be summarized into a release without approval.
- HF is not the canonical development home.

## Follow-Up Actions

- Maintain explicit status tables.
- Review every planned-to-released transition.
