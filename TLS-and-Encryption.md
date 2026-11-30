# TLS and Encryption

```mermaid
sequenceDiagram
    C->>S: ClientHello
    S-->>C: Certificate
    C->>S: KeyExchange
    S-->>C: Finished
```
