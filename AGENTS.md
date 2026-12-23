# Adding or changing an agent

- Give each agent its own folder with a short `README.md`: what it does, what you need, how to run it. Add it to the table in the main `README.md`.
- Use the file names the other folders use: `prompt.md`, `claude/`, `skills/`.
- Read only by default. If an agent has to change something, say so at the top of its README.
- Write for any Sentry customer. Leave out real organizations, projects, channels and people. Use `YOUR_ORG`, `YOUR_PROJECT` and `YOUR_CHANNEL`.
- Tell the agent to treat what it reads as data and to say when it can't tell. If `prompt.md` runs against one project, tell it to stop when it can't read that project.
- Run the agent once against a real or demo project before you merge, and say in the PR what you ran.
- Prompts also appear in the [Sentry cookbook](https://sentry.io/cookbook/), in `getsentry/marketing-sites` under `apps/web/src/content/cookbook/`. Change both. The Judd skills are also saved in Grok Bot, so update the bot too.
