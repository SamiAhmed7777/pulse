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

The original source has 3 executable VM tests; this draft adds 4 authored integration tests, not run in the authoring workspace.

## Scope and next steps

The caller supplies probe results. Versioned monitor snapshots retain streaks, counters, status and last monotonic observation; validated reopening preserves active incidents and prevents duplicate incident opens due solely to restoration. Heritage provides immutable backup versions and stale-write rejection. This does not authenticate a host or verify probe observations. Actual disk/process restart and sustained durable service acceptance are pending; no network probe runner, scheduler, notifications or metrics endpoint yet. Upstream metrics/otel should be used for telemetry, rather than reimplementing counters and exporters.

This is a pre-alpha application core, not a production service. The Blood compiler and dependencies are themselves pre-alpha. The project does not duplicate existing generic upstream packages.

See the [ecosystem roadmap](https://github.com/SamiAhmed7777/bloodline/blob/main/ECOSYSTEM.md).

MIT license.
