# Security Hardening

```mermaid
flowchart TD
    A[Transfer] --> B{Encrypt}
    B -->|Yes| C[SFTP]
    B -->|No| D[FTPS]
    C --> E[Disable FTP]
    E --> F[Key-only]
    F --> G[AllowUsers]
    G --> H[UFW]
```
