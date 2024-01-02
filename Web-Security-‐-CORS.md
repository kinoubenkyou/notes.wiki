Cross-origin Resource Sharing (CORS) is browsers' process to send requests from an origin (combination of scheme, hostname and port) to another one.

For example, a script loaded from `https://frontend.example.com` needs to sends to `https://backend.example.com`. The browser checks if the request is simple or not. A simple request:

- is `GET`, `HEAD` or `POST` method
- has `Content-Type` header with `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain` header 