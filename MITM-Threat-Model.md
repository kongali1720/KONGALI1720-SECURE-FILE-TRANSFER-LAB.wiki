# MITM Threat Model

```mermaid
sequenceDiagram
    C->>M: FTP cleartext
    Note over M: Capture
    M->>S: forward
    C->>M: SFTP encrypted
    Note over M: Opaque
```
