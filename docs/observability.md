# Monitoring medAgenda in Langfuse

This guide reproduces the dashboard and the two alerts in the project
interface. Use an instance compatible with the Python SDK v5. No widget
requires prompts, responses, name, CPF, phone number, or clinical
content. medAgenda exports controlled dimensions (`route`, `phase`,
`booking_status`, `technical_success`, `error_category`, `model`,
`prompt_name`, `prompt_version`, `prompt_source`), observation type,
model, and token usage. Each turn produces a `medagenda-chat` trace.

## Setup

1. Set `LANGFUSE_TRACING_ENVIRONMENT=production` on the service before
   starting the SDK. Without this variable, the environment is
   `default`.
2. Open **Dashboards > Widgets > New Widget** in the project. Create the
   widgets in the table below, then **Dashboards > New Dashboard** named
   `medAgenda | operations`. Add all the widgets.
3. In the dashboard selector, choose **Environment = production** and
   **Last 24 hours**. Leave each widget without its own environment
   filter: a widget-level filter would override the dashboard selector.
   For per-model analysis, filter the generation's model field; for
   route, filter `metadata.route` on the root span. Use `scheduling`,
   `information`, or `triage`.

| Widget | Fixed source and filter | Measure and dimension | Chart |
| --- | --- | --- | --- |
| Turns per hour | Observations; `name = medagenda-chat`; `type = span`; root observation | `count` per hour; group by `metadata.route` | Stacked time series |
| Turn latency | Observations; `name = medagenda-chat`; `type = span`; root observation | `p50 latency` and `p95 latency` per hour | Two time series |
| Generations per model | Observations; `type = generation` | `count` per model | Bars |
| Input tokens | Observations; `type = generation` | `sum input tokens` per hour and model | Stacked time series |
| Output tokens | Observations; `type = generation` | `sum output tokens` per hour and model | Stacked time series |
| Model cost | Observations; `type = generation` | `sum total cost` per hour and model | Stacked time series |
| Technical success | Scores (boolean); `name = technical_success` | `avg value` per hour, as a percentage | Time series |
| Failures by category | Observations; `name = medagenda-chat`; `type = span`; `level = ERROR` | `count` per hour and `metadata.error_category` | Stacked time series |
| Booking outcome | Observations; `name = medagenda-chat`; `type = span`; root observation; `metadata.route = scheduling` | `count` per `metadata.booking_status` and hour | Stacked time series |
| Booking integrity | Scores (boolean); `name = booking_integrity` | `avg value` per hour, as a percentage | Time series |

For volume and latency, counting only the root span avoids multiplying a
turn by its internal generations and steps. The per-model filter belongs
to the generation widgets; turn spans carry the requested model in
`metadata.model`. Cost only appears if the model/SDK provides pricing
recognized by Langfuse; tokens remain useful when cost is unavailable.
Booking scores are emitted only on turns with an attempt. `no_attempt`
appears in the outcome widget but stays out of the `booking_integrity`
denominator. In that score, `true` means the attempt outcome and the
final phase agree; `booking_confirmed` separately measures the fraction
of attempts that confirmed.

## Alerts

In **Alerts > New Alert**, create the two items below. Select the
project's existing notification automation; an Admin or Owner configures
the automation under **Automations**. Use **Show severity NO_DATA** for
absence of samples and **Renotify = Off**, so silence is not read as a
zero rate.

| Name | Source and filter | Metric | Condition | Window |
| --- | --- | --- | --- | --- |
| `medAgenda | technical success` | Scores (boolean), `name = technical_success`, `environment = production` | `avg value` | `< 0.99` | 1 hour |
| `medAgenda | booking integrity` | Scores (boolean), `name = booking_integrity`, `environment = production` | `avg value` | `< 1.00` | 1 hour |

The first alert uses all turns. The second uses only turns with a
booking attempt; a single inconsistent outcome breaches the initial
threshold. After two to four weeks of real traffic, review minimum
volume, false positives, window, and thresholds with the operations
team, preserving the history of changes. On installations without
Alerts support, keep the same two widgets and check them manually on a
regular cadence.

## Evals and publishing

`uv run --locked python -m scripts.run_evals` runs the synthetic dataset
against a temporary database on the configured backend. CI runs this
command on PostgreSQL and SQLite and blocks the PR if a deterministic
rule fails. Service cases cover `booked`, `already_booked`,
`unavailable`, and `invalid`; conversation cases check `no_attempt`,
per-turn outcome, and absence of false confirmation. The four prompts
verify the `production` version and the offline local fallback.

`--live-model` and `--publish` are manual commands or belong to a
credentialed schedule; no PR calls the real model API or publishes to
Langfuse. The remote experiment receives only scenario IDs, controlled
outcomes, and scores, with `code_version` (commit SHA),
`prompt_version` (local package version), `prompt_versions` (effective
version of each of the four prompts), `dataset_version` (abbreviated
SHA-256 of the file), and `model` in the metadata. Synthetic messages
and responses stay in the local process. `--judge` applies qualitative
evaluation only to that synthetic data and does not block CI.

## References

- [Custom Dashboards](https://langfuse.com/docs/metrics/features/custom-dashboards)
- [Alerts](https://langfuse.com/docs/observability/features/alerts)
- [Environments](https://langfuse.com/docs/observability/features/environments)
- [Experiments via SDK](https://langfuse.com/docs/evaluation/experiments/experiments-via-sdk)
