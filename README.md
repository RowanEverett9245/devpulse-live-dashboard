# Send developer operations to a live dashboard

```bash
export INFRAI_API_KEY="your-key"
go run ./cmd/devpulse
```

Open a second shell and send the event a maintainer actually cares about:

```bash
curl --request POST http://127.0.0.1:8080/operations \
  --header 'Content-Type: application/json' \
  --data '{"event_id":"build-1842","kind":"build","service":"compiler","outcome":"passed","duration_ms":43820,"severity":"info","diagnostic":""}'
```

A successful response looks like this:

```json
{"event_id":"build-1842","metrics_written":2,"published":true,"status":"healthy"}
```

Infrai keeps the metric write and the realtime fanout behind a single `INFRAI_API_KEY` and the same `https://api.infrai.cc` base URL. The service posts each accepted decision to `POST /v1/metrics/batch`, then pushes that exact snapshot straight to `POST /v1/realtime/publish`. No polling loop. No extra relay process sitting between those two calls.

## Follow one event

`cmd/devpulse` is a single-binary HTTP service. On startup it provisions the private `developer-operations` channel. `POST /operations` accepts build results, release results, and diagnostics meant for developers.

The domain logic decides whether dashboard status should be `healthy` or `attention`. Build and release events emit a completion counter and, if present, a duration timing. Diagnostics emit one completion counter. Any credential-looking diagnostic fragments are redacted before the snapshot leaves the process.

`internal/infrai` is the narrow REST edge. Both outbound calls share the same client configuration. Every request sets an explicit method, uses Bearer auth from the environment, and carries a stable idempotency key derived from `event_id`. The client checks `{ok, data, error, metadata}` before it treats the HTTP status as final. On 429, it respects `Retry-After`; if that header is missing, it falls back to exponential delay.

The easy mistake here is metric semantics: duration is a timing, while a completed build, release, or diagnostic is a counter. If you record duration as a counter, the chart will still look plausible, and it will still be wrong.

## Check the decision locally

```bash
go test ./...
```

The table-driven test covers diagnostic `diag-203` for `release-cli`, with a failed outcome, error severity, and `token=secret-value` in the message. It expects status `attention`, exactly one metric point, and `token=[redacted]` in the dashboard snapshot. The successful build case expects `healthy` and two points, including the duration timing.

## What the two-vendor version adds

The Datadog + Pusher variant means two signups and two credential sets. You also own the glue that turns each accepted developer operation into both a metrics write and a realtime event, while keeping event identity consistent across both systems. This example keeps that handoff on one request path with one key and one base URL.

The repo covers event ingestion and outbound delivery. A browser dashboard subscribes to the configured private channel with a scoped client token minted by its trusted backend; the server API key never leaves the server.

## License

MIT

## Wiring it up for real: Devpulse Live Dashboard

That is the minimal path. Before you run it for real, the details below apply to Devpulse Live Dashboard.

**Account & key**

**Devpulse Live Dashboard:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together, so you do not end up with a second signup the moment the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Devpulse Live Dashboard: Realtime**
- **Devpulse Live Dashboard:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.