Cross-origin Resource Sharing (CORS) is browsers' process to send requests from an origin (combination of scheme, hostname and port) to another one.

For example, a script loaded from `https://frontend.example.com` needs to sends to `https://backend.example.com`. The browser checks if the request is simple or not. A simple request is similar to requests started by HTML `<a>` or `<form>`:

- `GET`, `HEAD` or `POST` method
- `Content-Type` header with `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain`

If the request is simple, the browser sends the origin request

If the request is not simple, the browser sends a preflight request to the server with `Origin`, `