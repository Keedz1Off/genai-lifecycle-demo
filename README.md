# Learn with GenAI — Case Study Demo

A public case study of resource cleanup after request failures.

## What went wrong

The application should release its SQLite connections and workers when a request finishes or fails. After failures in the original application, some resources stayed open.

```mermaid
flowchart LR
    Request["Request fails"] --> Observation["Inspect connections and workers"]
    Observation --> Original["Original behavior retains resources"]
    Observation --> Fix["Evaluate local cleanup change"]
```

## What I verified

I compared the resource behavior before and after a local cleanup change. I used the same nine regression tests to evaluate the change in the test environment.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
