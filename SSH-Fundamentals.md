# SSH Fundamentals

```mermaid
flowchart TD
    A[TCP 22] --> B[Version]
    B --> C[KEXINIT]
    C --> D[KeyExchange]
    D --> E[HostKeyVerify]
    E --> F[Encrypted]
    F --> G[UserAuth]
```
