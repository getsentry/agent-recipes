# Agent observer

An agent that reviews your other AI agents. It reads their traces in Sentry and reports whether people got help, where runs got stuck, what they cost and what to fix first.

It only reads from Sentry. You need a Sentry project with [Agent Tracing](https://docs.sentry.io/product/agents/getting-started/) set up and some recent runs.

## Use the prompt with Codex, Grok Build or Antigravity

1. Connect the [Sentry MCP server](https://mcp.sentry.dev/) to your tool. To limit it to one project, use `https://mcp.sentry.dev/mcp/YOUR_ORG/YOUR_PROJECT`. When you sign in, keep only **Inspect Issues & Events** ticked.
2. Give your tool a first line that names the project, then the text of [`prompt.md`](prompt.md). For example, with Codex:

   ```sh
   codex exec --skip-git-repo-check --sandbox read-only "Sentry project: YOUR_ORG/YOUR_PROJECT. $(cat prompt.md)"
   ```

The prompt looks back over 7 days. Change the number of days in the file if you run it more or less often. Use 14 days at most, because Sentry can search the last 30 days of conversations and the report compares two periods.

## Run it as a Claude Managed Agent

This version covers a whole Sentry organization and posts to Slack. You need [ant CLI](https://platform.claude.com/docs/en/managed-agents/scheduled-deployments) 2.21.0 or later. The files are in [`claude/`](claude/).

| File | What it sets up |
|---|---|
| `agent.md` | The agent: its instructions and the Sentry tools it can use |
| `environment.yaml` | Where it runs |
| `vault.yaml` | The place that holds your Sentry and Slack sign-ins |
| `deployment.yaml` | The schedule, the spending limit and the message that starts each run |

1. Create the agent, environment and vault:

   ```sh
   cd claude
   ant auth login
   ant apply --dry-run -v agent.md environment.yaml vault.yaml
   ant apply agent.md environment.yaml vault.yaml
   ```

2. In the Claude Console, open **Agents → Credential vaults → agent-observer**. Connect Sentry (`https://mcp.sentry.dev/mcp`) and Slack (`https://mcp.slack.com/mcp`). Reports post as the Slack account you connect.
3. In `deployment.yaml`, fill in your organization, your channel and the vault ID (`vlt_...`) from `claude-lock.json`. Choose a schedule. If you change it, change the number of days in the message too, up to 14.
4. Create the schedule, then press **Run now** in the Console to check the first report:

   ```sh
   ant apply --dry-run -v deployment.yaml
   ant apply deployment.yaml
   ```
