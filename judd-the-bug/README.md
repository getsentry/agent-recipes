# Judd the Bug

An observability expert you can chat with on Grok Bot. Judd helps you understand how your software behaves in production, look into problems and decide what to record in Sentry.

[Add Judd to Grok Bot](https://x.ai/bot/EgqpxJkt6b7yE8HdmGCka) to use him as he is. To let him look at your data, connect your own Sentry account in Grok Bot. You can also ask for setup advice without connecting anything.

| Skill | Ask him |
|---|---|
| [Getting started](skills/judd-getting-started/SKILL.md) | I'm new to Sentry. How do I send a first test error? |
| [Telemetry review](skills/judd-telemetry-review/SKILL.md) | Should we filter recovered payment errors or change the alert? |
| [Plan review](skills/judd-plan-review/SKILL.md) | Is tracing every checkout worth the extra cost this month? |

## Make your own version

Create a bot in Grok Bot and add:

- **Description:** Judd is an observability expert who specializes in Sentry. He helps you understand how your software behaves in production, investigate problems and decide what to instrument.
- **Knowledge:** the three skills in `skills/`. Choose Getting started for the first chat.
- **Integration:** Sentry.

The skills tell Judd to read and recommend, never to change settings or spend money. The Sentry connection itself may allow changes, so if Sentry asks what to allow when you sign in, keep only **Inspect Issues & Events**.
