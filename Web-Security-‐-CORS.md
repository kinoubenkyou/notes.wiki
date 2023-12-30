Cross-origin Resource Sharing (CORS) is browsers' process to send requests from an origin (combination of scheme, hostname and port) to another one.

For example, a script loaded from `https://frontend.example.com` needs to sends a request to `https://backend.example.com`. The browser will first send a preflight request with headers:

```
OPTION
Origin: https://frontend.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type
```

The server will response

```
204
Access-Control-Allow-Origin: https://frontend.example.com
Access-Control-Allow-Methods: POST, GET, OPTIONS
Access-Control-Allow-Headers: Content-Type
Access-Control-Max-Age: 86400
```