# AI Coding Assistants

There are two complementary ways to give an AI coding assistant accurate, up-to-date knowledge of `Thinktecture.Runtime.Extensions`:

- **[Agent skill](#agent-skill)** -- curated guidance maintained in the repository [PawelGerr/agent-skills](https://github.com/PawelGerr/agent-skills) and installed with the `skills` CLI or as a Claude Code plugin.
- **[Context7 (MCP)](#context7-mcp)** -- this library's documentation indexed for on-demand retrieval by any agent with the Context7 MCP server configured.

They work well together: the skill ships a concise, opinionated decision guide and worked examples; Context7 provides the full documentation on demand.

## Agent skill

An **AI agent skill** is a self-contained package of project knowledge that AI coding agents (Claude Code, Cursor, and others) load on demand. It teaches the agent how to use the library correctly so it picks the right building block and generates idiomatic, working code instead of guessing.

The skill lives under [`skills/thinktecture-runtime-extensions`](https://github.com/PawelGerr/agent-skills/tree/main/skills/thinktecture-runtime-extensions) in the repository [PawelGerr/agent-skills](https://github.com/PawelGerr/agent-skills). That repository holds the skills of Thinktecture.Runtime.Extensions and Thinktecture.EntityFrameworkCore.

### What it covers

The skill helps an agent both **choose** the right type and **implement** it:

- **Smart Enums** (`[SmartEnum<TKey>]` / `[SmartEnum]`) -- type-safe enumerations with data and behavior
- **Value Objects** (`[ValueObject<TKey>]` / `[ComplexValueObject]`) -- immutable domain primitives with validation
- **Discriminated Unions** (`[AdHocUnion<T1, T2, ...>]` / `[AdHocUnion(...)]` / `[RegularUnion]`) -- type-safe "one of" types
- **Object Factories** (`[ObjectFactory<T>]`) -- custom conversion to/from an arbitrary `T`

It also carries cross-cutting guidance for `Switch`/`Map` pattern matching, equality and comparers, generic types (`TypeParamRef1`–`TypeParamRef5`), framework integration (System.Text.Json, MessagePack, EF Core, ASP.NET Core, Swashbuckle), setting cascades, and `TTRESG` diagnostics. Type-specific detail is loaded on demand from the skill's `references/` folder.

### Installing the skill with the `skills` CLI

Install the skill into your project with the `skills` CLI (no global install of the CLI required -- `npx` runs it on demand). The repository ships several skills, so select this one with `--skill`:

```bash
npx skills@latest add PawelGerr/agent-skills --skill thinktecture-runtime-extensions
```

The CLI clones the repository, discovers the skill via its `SKILL.md`, and copies it into your project -- by default at **project scope** into `.claude/skills/` (or the equivalent folder for whichever agent you target). Use `-g` to install at **user scope** into `~/.claude/skills/` instead, making it available across all your projects:

```bash
npx skills@latest add PawelGerr/agent-skills --skill thinktecture-runtime-extensions -g
```

The CLI detects the agents in your project and asks if there is more than one. For a non-interactive install -- for example in a setup script -- pin the target agent with `-a` and skip the prompts with `-y`:

```bash
npx skills@latest add PawelGerr/agent-skills --skill thinktecture-runtime-extensions -a claude-code -y
```

| Flag | Purpose |
|------|---------|
| `-s, --skill <skills...>` | Install specific skills by name (use `'*'` for all) |
| `-a, --agent <agents...>` | Target specific agents (e.g. `claude-code`, `cursor`) |
| `-g, --global` | Install to `~/<agent>/skills/` instead of the project `./<agent>/skills/` |
| `-y, --yes` | Skip all confirmation prompts |

### Installing the skill as a Claude Code plugin

Claude Code can install the skill directly from the plugin marketplace `pawelgerr` that the repository provides. Run these commands inside Claude Code:

```
/plugin marketplace add PawelGerr/agent-skills
/plugin install thinktecture-runtime-extensions@pawelgerr
```

### Updating and removing

With the `skills` CLI, re-run the same `add` command to pull the latest version of the skill. To remove it, delete its folder from the install location (for Claude Code at project scope: `.claude/skills/thinktecture-runtime-extensions/`).

With the Claude Code plugin, run `/plugin marketplace update pawelgerr` to refresh the marketplace and `/plugin uninstall thinktecture-runtime-extensions@pawelgerr` to remove the skill.

### Notes

- The skill contains **no executable code** -- it is Markdown guidance (`SKILL.md` plus `references/*.md`) that the agent reads. It does not run during your build and is unrelated to the NuGet packages.
- It works with any agent supported by the `skills` CLI; the install locations follow each agent's own convention.
- Installations made from `PawelGerr/Thinktecture.Runtime.Extensions` receive only a redirect stub on update. Reinstall from `PawelGerr/agent-skills` with the command above.

## Context7 (MCP)

[Context7](https://context7.com) indexes this library's documentation and serves it to AI agents through the Context7 MCP server. If your assistant has Context7 configured, it can pull the current docs for the library on demand. Nothing needs to be set up in your own project. The indexed documentation describes the current development state of the library, which can be newer than the newest stable NuGet package. The documentation of older versions is not part of the index. For the differences from an older version, see the [migration guides](Migrations).

- **Library page:** https://context7.com/pawelgerr/thinktecture.runtime.extensions
- **Context7 library ID:** `/pawelgerr/thinktecture.runtime.extensions`

Reference the library by its ID in your prompt (or simply add `use context7`), and the agent retrieves the relevant snippets directly from the indexed documentation.
