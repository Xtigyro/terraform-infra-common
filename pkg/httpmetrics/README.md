# HTTP metrics and serving revisions

This package provides HTTP metrics, tracing, and optional serving-revision
metadata for Cloud Run services.

## GitHub Enterprise API metrics

Public GitHub metrics are enabled by default. Opt in to Enterprise API metrics
and access logs using the client's API base URL:

```go
option, err := httpmetrics.WithGitHubEnterpriseAPI("https://github.example.com/api/v3/")
if err != nil {
    return err
}
transport := httpmetrics.WrapTransport(http.DefaultTransport, option)
```

Matching includes scheme, host, port and API path prefix; `/api/v3` also enables
the corresponding `/api/graphql` endpoint. Prefixes are removed from metric
paths and organization labels, not requests or raw access-log paths. Public
GitHub, unconfigured hosts and existing metric names/labels remain unchanged.

`github_rate_limit_errors_total` counts recognized primary/secondary throttles,
not ordinary permission 403s. Unrecognized errors remain in
`http_client_request_count`, so a zero precise counter is not proof of no
throttling. `github_retry_after_seconds` records recognized retry delays.

Wrap beneath the caller's retry layer to count attempts followed by success.
Requests, credentials and retry policy are unchanged. Consumers such as OctoSTS
must wire this option explicitly. Configure `SetBuckets` separately if generic
HTTP metrics need a dedicated host label instead of `other`.

## Serving-revision metadata

The revision helpers attach `x-chainguard-revision` to HTTP response headers or
gRPC response metadata. Pass the process's `K_REVISION` value when constructing
the handler or server. When the value is empty, no revision metadata is added;
local development does not report a fabricated `unknown` revision.

HTTP services can compose the helper with their existing instrumentation:

```go
handler := httpmetrics.Handler("api",
    httpmetrics.ServerRevisionHandler(os.Getenv("K_REVISION"), apiHandler))
```

For native gRPC servers, register the unary and streaming interceptors:

```go
revision := os.Getenv("K_REVISION")
server := grpc.NewServer(
    grpc.ChainUnaryInterceptor(
        authenticateUnary,
        httpmetrics.ServerRevisionUnaryInterceptor(revision),
    ),
    grpc.ChainStreamInterceptor(
        authenticateStream,
        httpmetrics.ServerRevisionStreamInterceptor(revision),
    ),
)
```

Authentication should run first if only authenticated responses should expose
the revision. For HTTP, place authentication middleware outside
`ServerRevisionHandler`. Install each helper once and reserve
`ServerRevisionHeader` for it. The helpers are opt-in: existing metrics handlers,
services, and clients retain their current behavior until explicitly wired up.

The header accompanies application errors as well as successful responses. A
request rejected before reaching the helper, such as by Cloud Run IAM or an
earlier authentication interceptor, may have no revision. If an earlier gRPC
interceptor has already sent headers, the revision cannot be added; the
application still runs and keeps its normal result. Revision metadata is best
effort and never changes a gRPC application's result. Streaming gRPC queues the
metadata for the normal header send, usually the first response or final status;
it does not send an early response just to expose the revision. HTTP retains the
original response writer and its streaming and hijacking capabilities.

HTTP clients read `response.Header.Values(httpmetrics.ServerRevisionHeader)`.
Unary gRPC clients pass `grpc.Header(&headers)` and read
`headers.Get(httpmetrics.ServerRevisionHeader)`; streaming clients use
`stream.Header()`. A probe attributing a response to a revision should require
exactly one non-empty value. Missing or multiple values are inconclusive. Treat
the value as diagnostic data from the responding service, not as proof of
identity or a credential.
