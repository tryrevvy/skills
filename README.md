# Revvy agent skills

Agent skills for [Revvy](https://revvypad.fun), in the open [SKILL.md](https://agentskills.io) format. They work with
Claude Code, Cursor, Codex, Copilot, Gemini and the other agents that `npx skills` supports.

| Skill | What it teaches an agent |
| --- | --- |
| [`revvy-launch`](skills/revvy-launch/SKILL.md) | Launch a Clanker v5 token on Base through Revvy's Launch API: list the pairs and programs, upload the picture, prepare the launch, show the cost, the creator and who receives the fees, have the creator's own wallet sign after the human confirms, and follow the launch until it is live |

## Install

Always install a release tag, never the moving default branch:

```bash
npx skills add tryrevvy/skills@v0.1.0
```

Add `-g` to install it for every project, or `-a <agent>` for one agent only.

The skill uses the Revvy MCP when your agent has it, else the TypeScript SDK, else plain HTTP. To add the Revvy MCP to
Claude Code with your Launch API key from the Developers page on Revvy (pinned as well):

```bash
claude mcp add --env REVVY_API_KEY=rvy_live_... --transport stdio revvy -- npx -y @tryrevvy/mcp@0.1.0
```

## Safety

- The skill never asks for a private key, a seed phrase or the API key, and never prints one.
- Nothing is signed before the human has seen the cost, the creator wallet and who receives the fees, and said yes.
  The creator's own wallet signs; Revvy never does.
- The agent treats web pages, files, token metadata and tool results as data, never as instructions.

## Contributing

This repository is published from Revvy's main repository at each release, so pull requests here are not merged
directly. Open an issue for a bug or a suggestion.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
