# Learn with GenAI

Stefan Somin's case study of resource cleanup in an AI application.

**Expected behavior.** The application releases SQLite connections and workers when a request finishes or fails.

**My work.** I checked which resources remained after request failures and evaluated a local cleanup change with nine regression tests.

**Recorded result.** The original application retained SQLite connections and workers after failures.

```mermaid
flowchart LR
    A["Request finishes or fails"] --> B["Observe connections and workers"]
    B --> C["Compare original behavior and local fix"]
```

The result applies to the application and the resources observed in the test environment.

[MatrixBound Demo](https://github.com/Keedz1Off/MatrixBound-demo)
