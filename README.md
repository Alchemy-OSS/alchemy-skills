# Alchemy Agent Skills

Skills that teach an AI agent (Claude Code, Codex, Cursor and others) how to
work with Alchemy game server hosting. Each folder in `skills/` is one skill in
the open [Agent Skills format](https://agentskills.io/specification): a
`SKILL.md` with YAML front matter (`name`, `description`) and the
instructions, plus optional `references/`.

| Skill | What it teaches the agent |
| --- | --- |
| [alchemy-setup](skills/alchemy-setup/SKILL.md) | Get an API key, connect the MCP server or the SDK, check it with a read-only call. |
| [alchemy-deploy-server](skills/alchemy-deploy-server/SKILL.md) | Choose game, plan and region, create the server, wait until it is ready, hand back the address. |
| [alchemy-manage-server](skills/alchemy-manage-server/SKILL.md) | Start, stop, sleep, wake, console commands, backups, schedules, files and mods. |
| [alchemy-troubleshoot](skills/alchemy-troubleshoot/SKILL.md) | Crashes, logs, players who cannot join, error codes. |
| [alchemy-self-host](skills/alchemy-self-host/SKILL.md) | Run Alchemy yourself, locally or on Hetzner. |

## Install

With the [skills](https://github.com/vercel-labs/skills) installer, from your
project folder:

```bash
npx skills add Alchemy-OSS/alchemy-skills
```

One skill only:

```bash
npx skills add Alchemy-OSS/alchemy-skills --skill alchemy-setup
```

Add `-g` to install for every project. By hand, copy a skill folder from
`skills/` into your agent's skills folder, for Claude Code
`~/.claude/skills/<skill-name>/` (every project) or
`.claude/skills/<skill-name>/` (one project).

## Rules every skill follows

- The API key comes from the agent's settings or the environment
  (`ALCHEMY_API_KEY`). A skill never asks for it in the chat.
- Read-only first. Changes only when the user asks for them.
- Nothing is bought without showing the quote and getting the user's yes.
  Prices come from Alchemy, never from a skill.

## Development

The skills are developed in the
[main Alchemy repository](https://github.com/Alchemy-OSS/alchemy) under
`skills/`; this repository is a copy of that folder.

## License

AGPL-3.0, the license of the main Alchemy repository. See [LICENSE](LICENSE).
