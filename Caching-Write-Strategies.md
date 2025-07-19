Write-through strategy:

```mermaid
sequenceDiagram
    participant A as application
    participant C as cache
    participant D as database
    A->>C: write
    activate C
    C->>D: write
    deactivate C
    A->>C: write
    activate C
    C->>D: write
    deactivate C
```

Write-behind strategy:

```mermaid
sequenceDiagram
    participant A as application
    participant C as cache
    participant D as database
    A->>C: write
    A->>C: write
    A->>C: write
    C->>D: write
```