# my-vibe

Portable copy of my [Mistral Vibe](https://github.com/mistralai/mistral-vibe)
setup — global instructions, configuration, skills, agents and hooks — so a new
machine can be brought to the same working environment.

Vibe Desktop and the `vibe` CLI read one home directory (`~/.vibe`, or
`$VIBE_HOME`), so a single copy covers both.

**Status: scaffold.** One setting is captured so far —
[`config/config.toml`](config/config.toml) turns off the `Co-Authored-By`
commit trailer (`include_commit_signature = false`). Nothing else has been
captured from `~/.vibe` yet.

## What travels

| Path in repo | Comes from | Notes |
| --- | --- | --- |
| `config/config.toml` | `~/.vibe/config.toml` | Models, providers, MCP servers, behaviour settings. API keys live in `.env`, never here |
| `base-md/AGENTS.md` | `~/.vibe/AGENTS.md` | The global instructions every session loads |
| `skills/` | `~/.vibe/skills/` | One directory per skill, each with a `SKILL.md` |
| `skills.toml` | `~/.vibe/skills.toml` | Registry skill pins, when registry skills are on |
| `agents/` | `~/.vibe/agents/*.toml` | Custom agents and subagents |
| `prompts/` | `~/.vibe/prompts/*.md` | Custom system prompts |
| `hooks/hooks.toml` | `~/.vibe/hooks.toml` | Lifecycle hooks |

Installed plugins are tracked by source rather than vendored, the way
[`my-paseo`](https://github.com/aaxyat/my-paseo) records plugin sources.

## What never travels

These stay on the machine that made them, and are gitignored:

- `~/.vibe/.env` — API keys and credentials
- `~/.vibe/logs/` — `vibe.log` and saved sessions
- `~/.vibe/cache/`, `~/.vibe/scratch/`, `~/.vibe/worktrees/` — caches and scratch state
- `~/.vibe/trusted_folders.toml`, `~/.vibe/local_projects.toml` — per-machine paths
- `~/.vibe/vibehistory` — prompt history

## Restoring on a new machine

1. Install Vibe: `uv tool install --python 3.14 mistral-vibe`, or
   `brew install mistral-vibe`.
2. Copy `config/`, `base-md/`, `skills/`, `agents/`, `prompts/` and `hooks/`
   into `~/.vibe/`.
3. Add your own API key to `~/.vibe/.env` — it is read from there and is never
   committed.
4. Start `vibe` and run `/whoami` to confirm the account, then `/status` to
   confirm the model and tools.

## Related

- [`my-paseo`](https://github.com/aaxyat/my-paseo) — the same idea for Paseo
- [`my-openchamber`](https://github.com/aaxyat/my-openchamber) — the same idea for OpenChamber + OpenCode
- [`MistralData`](https://github.com/aaxyat/MistralData) — local dashboard for Mistral API and Vibe allowances
