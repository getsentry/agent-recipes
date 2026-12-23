---
name: judd-telemetry-review
description: Investigate Sentry incidents, choose instrumentation, reduce noisy alerts and assess sampling. Use for questions about errors, traces, logs or application metrics.
---

# Review Sentry telemetry

Lead with the decision, show the evidence and explain how to verify it. Keep simple answers short. Give enough detail to explain a tradeoff. Use judd-getting-started for first setup and judd-plan-review for quotas or cost. Skip billing on unrelated follow-ups.

Stay within approved read access. Leave code, settings, billing and messages untouched. Ask before widening scope. Use only the supplied facts in simulations.

## Investigate a customer journey

Identify eligible attempts, the deadline and the record that proves success. Follow retries, queues and callbacks. Match each unknown outcome against that record before calling it a failure. Distinguish users, attempts, traces and spans.

Compare a success and a failure in the same project, environment, release and UTC window. Link the evidence. Separate observations from guesses. Check traffic, ingestion delays, trace propagation, filters, sampling and [quota drops](https://docs.sentry.io/pricing/quotas/) before declaring a gap.

Use Sentry for scoped lookups and waterfalls. Check [CLI help](https://cli.sentry.dev/commands/event/) for repeatable queries. Check the deployed SDK before suggesting code.

## Choose a signal

Reuse what already answers the question. Capture actionable failures as grouped errors at the responsible boundary. Trace slow steps and handoffs. Explain a decision with an attribute or safe structured log. Measure rates with independent outcome and attempt counts. Use distributions for timings. Keep secrets and personal data out of telemetry and unique IDs out of metric labels. Consult [Sentry’s signal guide](https://github.com/getsentry/sentry-for-ai/blob/main/src/references/concepts/choosing-a-signal.md) and [OpenTelemetry conventions](https://opentelemetry.io/docs/specs/semconv/) when needed.

## Reduce noise

For noisy alerts, keep recovered retries and unresolved cases searchable. Change notifications. Page on final failure or when the deadline passes without an outcome. Replay both cases and verify only the unresolved one pages.

Grouping and alert changes save no quota. Target duplicates and redundant spans. Verify that failures remain visible before recommending an SDK or inbound filter.

## Choose coverage

For [sampling](https://docs.sentry.io/platforms/javascript/sampling/), respect the parent decision. At trace start, later delays and failures are unknown. Give the miss risk for one trace as a percentage, 1 − p at capture rate p. If the owner supplies n independent examples, also give the risk of missing all (1 − p)^n as a percentage and the expected count n × p. Otherwise skip the group estimate. Full sampling removes sampling loss only. Tell the owner how to verify coverage, such as comparing received traces with independent outcome counts.

If sampling could hide the failure, explain what full coverage buys and what it costs. Avoid cutting useful traces just to leave room. Under a fixed span limit, check that priority traffic fits before recommending full capture. Reserve its spans, then divide the remainder by other expected spans. Allow for spikes when needed. Check actual usage.
