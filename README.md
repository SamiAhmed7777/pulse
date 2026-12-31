# Pulse

Service monitoring and incident state in native Blood, part of Sami Ahmed's independent Blood application ecosystem.

## Implemented

Thresholds for consecutive unhealthy and healthy observations; recovery event; monotonic observations; duplicate-alert suppression.

## Verify

Blood 0.0.27 (b574eb11) is the development toolchain.

```sh
blood check
blood lint
blood test --engine vm
```

The source includes 3 executable VM tests demonstrating the public API, including failure cases.

## Scope and next steps

The caller supplies probe results. There is no network probe runner, scheduler, notifications, durable history or metrics endpoint yet. Upstream metrics/otel should be used for telemetry, rather than reimplementing counters and exporters.

This is a pre-alpha application core, not a production service. The Blood compiler and dependencies are themselves pre-alpha. The project does not duplicate existing generic upstream packages.

See the [ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md).

MIT license.
