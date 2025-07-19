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
    A->>C: read (cache miss)
    activate C
    C->>D: read
    activate D
    D-->>C: data
    deactivate D
    C-->>A: data
    deactivate C
    A->>C: read (cache hit)
    activate C
    C-->>A: data
    deactivate C
```
