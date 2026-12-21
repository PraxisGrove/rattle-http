# rattle-http

Sans-I/O **HTTP/1.1** (RFC 9112), **`Transfer-Encoding: chunked`**, and **Server-Sent Events (`text/event-stream`)** protocol library for the [Rattle](https://github.com/anthropics/rattle) programming language (`x86_64-linux`).

## Features

- **`rattle_http::message`** — Bounded HTTP/1.1 request/response header parser and encoder with RFC 9112 Section 6.3 request-smuggling protection (rejecting simultaneous `Transfer-Encoding` and `Content-Length` headers) and WebSocket upgrade detection.
- **`rattle_http::chunked`** — Incremental `ChunkedDecoder` and encoder handling arbitrary non-blocking TCP/TLS read boundaries with checked chunk-size overflow protection.
- **`rattle_http::sse`** — Incremental W3C `SseParser` (`event:`, `data:`, `id:`, heartbeat comments) and event stream serializer.

## Bazel Usage

```python
bazel_dep(name = "rattle_http", version = "0.1.0")
git_override(
    module_name = "rattle_http",
    remote = "https://github.com/PraxisGrove/rattle-http.git",
    commit = "<COMMIT_SHA>",
)
```

## License

Apache-2.0
