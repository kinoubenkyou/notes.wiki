Cache-aside strategy:

```mermaid
sequenceDiagram
    participant C as cache
    participant A as application
    participant D as database
    A->>C: read
    activate C
    C-->>A: cache miss
    deactivate C
    A->>D: read
    activate D
    D-->>A: data
    deactivate D
    A->>C: write
```

Read-through strategy:

```mermaid
sequenceDiagram
    participant A as application
    participant C as cache
    participant D as database
    A->>C: read
    activate C
    C->>D: read
    activate D
    D-->>C: data
    deactivate D
    C-->>A: data
    deactivate C
```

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
