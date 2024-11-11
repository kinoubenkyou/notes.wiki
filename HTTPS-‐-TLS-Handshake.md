The process to generate a symmetric session key for later communication

1. Client sends a client hello message: TLS versions supported, cipher suites supported and a client random
2. Server sends a server hello message: chosen TLS version, chosen cipher suite, a server random and a TLS certificate
3. Client verifies the TLS certificate with Certificate Authorities.
4. Client sends a premaster secret encrypted with the public key from the TLS Certificate
5. Server decrypts the premaster secret with its private key
6. Both sides generate the same session key from the client random, the server random and the premaster secret
7. Client sends a finish message encrypted by the session key
8. Server sends a finish message encrypted by the session key