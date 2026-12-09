# Agents

Agent skills, written once and used from any MCP client on that client's own model and login:
Claude Code with the Claude subscription, Codex with the ChatGPT login, or any other client. No
API keys, no background services.

```
agents/
  README.md                 this file
  haskell-coder/SKILL.md    production Haskell: modules, GHC errors, tests, cabal and Nix
  dotfiles-expert/SKILL.md  maintains this repository: Nix, nix-darwin, Homebrew, updates
  rust-coder/SKILL.md      Rust, Cargo, ownership, async, features and tests
  nix-developer/SKILL.md   Nix flakes, derivations, modules and development shells
  codex-global.md         global Codex entry point to the Obsidian workflow
```

A skill is a folder with a `SKILL.md`: frontmatter with a `name` and a `description` (which
also says when to use it), then the instructions. This is the open Agent Skills format.

## How it works

[Skillz](https://pypi.org/project/skillz/) is a small MCP server that reads this folder and serves
each skill as a tool. When a client calls the tool, it receives the skill's instructions and
carries out the task itself, with its own model, tools and sandbox.

```
Claude Code / Codex / any MCP client ──MCP (stdio)──> skillz ──reads──> ~/code/dotfiles/agents/*/SKILL.md
          └── does the work with its own model
```

The client starts Skillz on demand through `uvx` (`uv` comes from `modules/home.nix`), so there is
nothing to install and nothing left running.

## Setup

Skillz exposes the skills through MCP. The shared Obsidian workflow also supports reading a
selected `SKILL.md` directly when the MCP tool is unavailable. Use one loading method per skill
per task. Do not also link the skills into client skill folders (`~/.claude/skills`,
`~/.codex/skills`), which would create duplicate discovery paths.

Once per machine and per client. Every skill in this folder comes with the one registration; a
skill added later needs no new setup, only a client restart.

### Claude Code

1. Register the server for your user, so it is available in every project:

   ```sh
   claude mcp add --scope user skills -- uvx skillz@latest ~/code/dotfiles/agents
   ```

2. Restart Claude Code.
3. Check it: `claude mcp list` should show `skills` as connected, and `/mcp` inside a session
   lists its tools: one per skill, plus `fetch_resource` for files a skill ships with.

To remove it: `claude mcp remove skills -s user`.

### Codex

1. Register the server:

   ```sh
   codex mcp add skills -- uvx skillz@latest ~/code/dotfiles/agents
   ```

   This writes the entry to `~/.codex/config.toml`. Written by hand, it is:

   ```toml
   [mcp_servers.skills]
   command = "uvx"
   args = ["skillz@latest", "/Users/v0d1ch/code/dotfiles/agents"]
   ```

   Use the full path there; the config file does not expand `~`.

2. Restart Codex.
3. Check it: `codex mcp list` should show `skills`, and `/mcp` inside a session lists the same tools.

To remove it: `codex mcp remove skills`.

### Any other MCP client

Add a stdio server named `skills` with the command `uvx` and the arguments
`skillz@latest /Users/v0d1ch/code/dotfiles/agents`.

## Using a skill

The shared workflow at `~/Sync/obsidian/agent-workflow.md` selects skills from the task and the
repository's actual files. It reads only the selected skill bodies. Examples:

| Task | Skill |
| --- | --- |
| Rust source, Cargo, or compiler errors | `rust-coder` |
| Haskell source, Cabal, or GHC errors | `haskell-coder` |
| Flakes, derivations, modules, or dev-shell failures | `nix-developer` |
| Machine or application configuration in dotfiles | `dotfiles-expert` |

Use multiple skills when the task crosses those boundaries. A working `nix develop` command
alone does not make a Rust code change a Nix task. Reading notes or editing ordinary prose
does not require a language skill just because of the repository's name.

For Codex, `~/.codex/AGENTS.md` points to this repository's `agents/codex-global.md`, which
loads the shared workflow. Codex discovers global guidance before repository instructions;
`~/code/AGENTS.md` alone is above individual Git roots and is not sufficient for Codex.
See the [Codex instruction discovery documentation](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
The global entry point is a local symlink; it does not require a system rebuild. Keep the
target path valid if this repository moves. Other Codex profiles need the entry point in
their own `CODEX_HOME`. Restart an already running Codex session to load changed startup rules.

You can still explicitly request a skill:

```
use dotfiles-expert to install Raycast
use haskell-coder to fix the GHC errors in ~/code/hydra
use rust-coder to fix the Cargo tests in ~/code/semantic-diff
use nix-developer to debug this flake's development shell
```

## Adding a skill

Create `agents/<name>/SKILL.md`. Skillz picks it up the next time a client starts it, so restart
the client. Check that it parses with:

```sh
uvx skillz@latest ~/code/dotfiles/agents --list-skills
```

Skillz reads the frontmatter as strict YAML and silently skips a skill it cannot parse. A
`description` containing `: ` (a colon and a space) breaks it, so write the description as a
folded block:

```yaml
description: >-
  What the skill does and when to use it, over as many indented lines as needed.
``` Write the `description` so it says what the skill does and when to use it: that is
what the client reads when deciding to call it.
