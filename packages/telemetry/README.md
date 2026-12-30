# telemetry

Telemetry span and metric effects with in-memory layers.

## Spans

- `TelemetrySpan { trace_id, span_id, parent_span_id, name, start_ms, end_ms, status, attributes }`
- `TelemetrySpan.new(...)`, `TelemetrySpan.child(...)`, `TelemetrySpan.finish(...)`, `TelemetrySpan.duration_ms()`
- `Telemetry` service: `record_span`, `spans`, `span(id)`, `len`, `clear`
- `Telemetry.Memory` layer

## Metrics

- `MetricKind { Counter, Gauge, Histogram }`
- `MetricPoint { name, kind, value, attributes, timestamp_ms }`
- `Metrics` service: `record`, `points`, `count`, `sum`, `latest`, `clear`
- `Metrics.Memory` layer

```blood
provide { Telemetry.Memory, Metrics.Memory } {
    let span = TelemetrySpan.new("trace-1", "span-1", "agent.run", 100)
    TelemetrySpan.finish(mut span, 150, "ok")
    Telemetry.record_span(span)
    Metrics.record(MetricPoint.new("requests", .Counter, 1.0, 150))
}
```

## Verify

```sh
blood check
blood test
blood lint
```

## License and attribution

Part of `agent-toolkit`, licensed under the [MIT License](../../LICENSE). This
package is an independent Blood implementation inspired by
[pi](https://github.com/earendil-works/pi); see
[THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md) for attribution and
third-party licenses.
