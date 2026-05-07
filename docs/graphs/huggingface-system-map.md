# Hugging Face System Map

## Purpose

This graph shows the release-only relationship between GitHub companions and future Hugging Face artifacts.

## Mermaid Diagram

```mermaid
flowchart LR
    index["foundation-huggingface-index<br/>published / scaffolded"]:::public
    modelCards["foundation-model-cards"]:::public
    datasetCards["foundation-dataset-cards"]:::public
    spacesDocs["foundation-spaces"]:::public
    safety["civic-ai-safety-notes"]:::public
    models["Planned models"]:::release
    datasets["Planned datasets"]:::release
    spaces["Planned Spaces"]:::release
    review["Release review"]:::workflow

    index --> models
    index --> datasets
    index --> spaces
    modelCards --> review
    datasetCards --> review
    spacesDocs --> review
    safety --> review
    review -. required before release .-> models
    review -. required before release .-> datasets
    review -. required before release .-> spaces

    classDef foundation fill:#e8f5ee,stroke:#2b6b4d,color:#123526
    classDef public fill:#fff7df,stroke:#9a6a12,color:#332100
    classDef private fill:#f4e9ff,stroke:#70479c,color:#2f1749
    classDef sealed fill:#ffe8e8,stroke:#a33a3a,color:#4a1111
    classDef release fill:#e8f7ff,stroke:#277491,color:#12323e
    classDef workflow fill:#eef0f3,stroke:#58606b,color:#20242a
```

## Interpretation Notes

- The index records planned artifact names and review requirements.
- Companion repos supply templates but do not release artifacts.

## Boundary Notes

- Weights, data files, Space code, private corpora, and private telemetry are excluded.
- Planned entries remain planned until public release evidence exists.

## Follow-Up Actions

- Keep planned entries synchronized with roadmap.
- Add release evidence before any status change.
