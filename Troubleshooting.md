# Troubleshooting

```mermaid
flowchart TD
    A[Issue] --> B{Connection}
    B -->|Yes| C[Check sshd]
    B -->|No| D[Check perms]
```
