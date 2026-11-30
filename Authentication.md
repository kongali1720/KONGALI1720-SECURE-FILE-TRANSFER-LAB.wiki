# Authentication

```mermaid
flowchart LR
    F1[USER] --> F2[PASS]
    F2 --> F3{Valid}
    F3 -->|Yes| F4[OK]
    F3 -->|No| F5[Fail]
```
