# Network Security

```mermaid
flowchart TB
    ATT[Attacker] -.blocked.-> FW[UFW]
    FW -->|22| SSH[sshd]
    FW -->|21| FTP[vsftpd]
```
