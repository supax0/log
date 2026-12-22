<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# log

**Structured logs, tracing and metrics**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

The three signals a running service gives its operators, in one package: what happened (logs), where the time went (traces), and how much of everything there is (metrics).

## Features

- Log levels from trace to error, filtered cheaply
- Key-value fields, written as text or as JSON lines
- Child loggers that carry shared fields
- Spans, and the W3C `traceparent` header for tracing across services
- Counters, gauges and histograms in the text format that metrics collectors read

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add log
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `log.logger` | `سجلات.مسجل` | Loggers: level, destination and time |
| `log.structured` | `سجلات.منظم` | Fields and line formats |
| `log.trace` | `سجلات.تتبع` | Spans and trace context |
| `log.metrics` | `سجلات.مقاييس` | The metrics registry |
| `log.export` | `سجلات.تصدير` | Writing traces and metrics out |

## Notes

- Logs go to standard error unless another destination is chosen.
- Traces and metrics are produced as text; sending them to a collector is left to the program.

## Dependencies

Installed automatically: [datetime](https://github.com/supax0/datetime), [json](https://github.com/supax0/json)

## License

[MIT](../../LICENSE)
