TLS 1.2

```mermaid
sequenceDiagram
    participant C as client
    participant S as server
    C->>S: TLS versions supported, cipher suites supported, Client Random
    S-->>C: chosen TLS version, chosen cipher suite, SSL certificate, Server Random
    C->>C: Verify SSL certificate
    C->>S: pre-master secret
    S->>S: generate session key
    C->>C: generate session key
```