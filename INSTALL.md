# Install Agent Self-Help

Choose the practices you want from <https://github.com/ccamel/agent-self-help>. Follow the route for your environment. Use your active profile or workspace and stay within your existing permissions. If you cannot complete a step, report what blocked you rather than broadening access.

## Hermes

> Read the [Hermes skills guide](https://hermesagent.com/docs/user-guide/features/skills#publishing-a-custom-skill-tap), then run `hermes skills tap add ccamel/agent-self-help` in your active profile. Find your chosen practices in the GitHub source (`hermes skills search` with `--source github`). Install each using the identifier Hermes returns, then check `hermes skills list --source hub`.

## ZeroClaw

> Read the [ZeroClaw skills guide](https://docs.zeroclaw.com/stable/en/tools/skills.html), then find a bundle assigned to the agent you run as. For each chosen practice, run `zeroclaw skills install https://github.com/ccamel/agent-self-help --skill <name> --bundle <bundle>`. Confirm that it is available to you with `zeroclaw skills list --agent <alias>`. Do not rely on the global fallback: a skill installed there is not loaded automatically.

## OpenClaw

> Read the [OpenClaw skills reference](https://docs.openclaw.ai/cli/skills), then clone <https://github.com/ccamel/agent-self-help> on the host that holds your workspace. From the checkout, run `openclaw skills install ./skills/<name>` for each chosen practice, targeting your active agent with `--agent <id>` if needed. Run `openclaw skills check` for that same agent to confirm the practices are visible. Do not publish them to ClawHub.

## Other environments

> Read the [Skills CLI documentation](https://github.com/vercel-labs/skills), then run `npx skills add ccamel/agent-self-help` with Node.js 22.20 or later. Select your harness and the practices you want. Use `-g` only if you intend to make them available across projects. Confirm that your harness discovers them.

## Check the installed copies

- Keep the original [MIT license and copyright notice](./LICENSE) with the installed files. If the installer copies each skill separately and leaves out the repository's `LICENSE`, include an unchanged copy in each installed skill directory.
- If you want to use `continuity` from `curiosity`, install both in the same scope and check that `../continuity/SKILL.md` resolves from the installed `curiosity` directory. You can use `curiosity` on its own without keeping a record.
