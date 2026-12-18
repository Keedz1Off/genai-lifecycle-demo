# Learn with GenAI — Case Study Demo

A public case study of resource cleanup after request failures.

## What went wrong

The application should release its SQLite connections and workers when a request finishes or fails. After failures in the original application, some resources stayed open.

```mermaid
flowchart LR
    Rule(["Request cleanup"]) --- Normal["Request succeeds"]
    Rule --- Failure["Request fails"]
    Normal --> Expected["Expected · release connections and workers"]
    Failure --> Observed["Original app · some resources stayed open"]
    class Rule boundary
    class Normal normal
    class Failure denied
    classDef boundary fill:#e0e7ff,stroke:#4f46e5,color:#111827,stroke-width:2px
    classDef normal fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:2px
    classDef denied fill:#fce7f3,stroke:#be185d,color:#831843,stroke-width:2px
```

## What I verified

I compared the resource behavior before and after a local cleanup change. I used the same nine regression tests to evaluate the change in the test environment.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
