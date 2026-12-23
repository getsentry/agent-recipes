# Agent recipes

Agents that use [Sentry](https://sentry.io) to help you look after your app. Copy one, connect your Sentry account and change it to suit you. The [Sentry cookbook](https://sentry.io/cookbook/) walks through the setup.

| Agent | What it does | Runs on |
|---|---|---|
| [Agent observer](agent-observer/) | Reviews your other AI agents: did people get what they asked for, where did runs get stuck and what did they cost? | Claude, Codex, Antigravity, Grok Build |
| [Telemetry gardener](telemetry-gardener/) | Reviews the data your app sends to Sentry: what could you stop sending, and what's missing? | Claude, Codex, Antigravity, Grok Build |
| [Judd the Bug](judd-the-bug/) | Answers your questions about your app and your Sentry setup in a chat | Grok Bot |

## Keep access read-only

These agents are told to read and report, and to leave your code and settings alone. Back that up when you sign in. Sentry's sign-in page can start with every permission ticked, so keep only **Inspect Issues & Events**.

## What's in a folder

- `prompt.md` is the whole job in one prompt, for any tool that can connect to the [Sentry MCP server](https://mcp.sentry.dev/).
- `claude/` sets up the same job as a Claude Managed Agent that posts to Slack on a schedule.
- `skills/` holds the instructions for a chat bot, one skill per topic.

To add an agent, see [AGENTS.md](AGENTS.md).

## License

[MIT](LICENSE)
