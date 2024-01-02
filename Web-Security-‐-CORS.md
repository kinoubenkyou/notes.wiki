Cross-origin Resource Sharing (CORS) is browsers' process to send requests from an origin (combination of scheme, hostname and port) to another one.

For example, a script loaded from `https://frontend.example.com` needs to sends to `https://backend.example.com`.

In each process, the browser checks if the request is simple or not. A simple request is similar to requests started by HTML `<a>` or `<form>`:

- `GET` or `POST` method
- `Content-Type` header with `application/x-www-form-urlencoded`, `multipart/form-data` or `text/plain` as value

If the request is simple, the browser proceeds to send the request. If it isn't, the browser sends a preflight OPTION request to the server with headers:

- `Origin` same as the original request's `Origin`
- `Access-Control-Request-Method` with the original request's method as value
- optional `Access-Control-Request-Headers` with the original request's headers as values

If the server allows the original request, it sends back to the client a preflight 2xx response with headers:

- `Access-Control-Allow-Origin` same as the preflight request's `Origin`
- `Access-Control-Allow-Methods` with valid methods for the server's CORS configuration as value
- `Access-Control-Allow-Headers`, if `Access-Control-Request-Headers` was sent, with valid headers for the server's CORS configuration as value