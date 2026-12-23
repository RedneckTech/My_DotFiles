---
name: ai-setup-docs
description: Use when updating docs in ~/.user_config/sys_docs/.
version: 1.0.0
author: Jacob Pfeiff (RedneckTech)
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [Documentation, Dotfiles, OpenCode, LLMDoc, Hermes, AI Setup]
    related_skills: []
---

# System & AI Setup Documentation

`~/.user_config/sys_docs/` holds ALL of the user's system docs, git-tracked in
the `~/.user_config/` repo (NOT under `~/.user_config/home/`). Three trees:

- `AI_DOCs/` — the AI/LLM tooling stack (OpenCode, Hermes, Claude Code, Codex,
  LLMDoc, local llama.cpp). Update after ANY change to configs, agents, skills,
  MCP servers, pipelines, or cron.
- `workstation_docs/` — the desktop host (`jacob-x570aorusultra`).
- `laptop_docs/` — the laptop host.

After any change to the thing a doc describes, update the relevant doc before
finishing the task, then commit and push (see "Commit & push").

## Doc files

- `README.md` — master index (tool table + "symlink into git repo" primer)
- `01-dotfiles-config-management.md` — `.user_config` repo, symlink map, .bashrc wiring, secrets rules
- `02-opencode.md` — MCP servers, agents, permission model, references
- `03-llmdoc-pipeline.md` — gen-llms-txt.py -> systemd serve -> MCP -> DuckDB index
- `04-hermes-agent.md` — config.yaml, model, skills catalog, active secrets
- `05-claude-code.md` — skills (now symlinked into the repo)
- `06-codex.md` — config.toml, trusted projects

## Host docs (workstation_docs/ and laptop_docs/)

When the task is "update this system's docs" or "the installed software list",
the target is the CURRENT HOST's tree, not `AI_DOCs/`:

- `workstation_docs/` = desktop (`jacob-x570aorusultra`); `laptop_docs/` = laptop.
- Both share a numbered layout: `01-system-and-hardware.md`,
  `02-installed-software.md`, `03-configs-and-dotfiles.md`,
  `04-systemd-and-services.md`, `05-desktop-settings.md`, plus `README.md`
  (laptop adds `06-mcp-servers.md`).
- The **installed software list** is `02-installed-software.md`. Two edits for a
  new tool: add the binary to the `~/.local/bin` backtick list, and add a
  dedicated `## <topic> (built from source)` section for anything compiled from
  source (llama.cpp, nvtop, hercules) — build flags, `--prefix`, install layout,
  and how it resolves at runtime. A package-manager install only needs its
  apt/snap/flatpak/brew entry.
- Re-probe the live state before writing (actual `--version` output, install
  paths, module counts) — these docs go stale fast; never write versions from
  memory.

## Architecture facts (get these right)

- Source of truth is the git repo `~/.user_config/` (remote
  `git@github.com:RedneckTech/My_DotFiles.git`, branch `master`).
- Live configs are SYMLINKS into that repo (not copies): `~/.bashrc`,
  `~/.config/starship.toml`, `~/.hermes/SOUL.md`,
  `~/.config/opencode/{opencode.jsonc,package.json,agents/*.md}`,
  `~/.claude/skills`. EXCEPTION: `~/.hermes/config.yaml` is a REGULAR file
  (Hermes rewrites it at runtime) — its repo copy lives at
  `host-<hostname>/.hermes/config.yaml` and is synced with `cp`, never a
  symlink (stow skips it via `.stow-local-ignore`).
- OpenCode secrets: `~/.user_config/home/.config/opencode/.env` (sourced by
  `~/.bashrc` line ~265). Hermes secrets: `~/.hermes/.env`.
- LLMDoc active index is DuckDB at `~/.local/share/llmdoc/index.db` (NOT
  sqlite3; there is no `~/.llmdoc` anymore — it was stale and removed).
- LLMDoc `.llms.txt` sources served by systemd user unit `llmdoc-serve.service`
  at `127.0.0.1:8099` from `~/.local/share/llmdoc/sources/`.

## Re-scan when changes happen

Run these to rediscover the live state before editing docs:

```bash
# OpenCode config + agents
cat ~/.user_config/home/.config/opencode/opencode.jsonc
ls ~/.user_config/home/.config/opencode/agents/

# Hermes (live config is a regular file; repo copy at host-<hostname>/.hermes/config.yaml)
cat ~/.hermes/config.yaml

# Codex / Claude
cat ~/.codex/config.toml
ls ~/.claude/skills

# LLMDoc index stats (DuckDB)
~/.local/share/uv/tools/llmdoc/bin/python -c "
import duckdb
c=duckdb.connect('/home/jpfeiff/.local/share/llmdoc/index.db', read_only=True)
for r in c.execute('''select d.source_name,count(c.id) from documents d left join chunks c on c.doc_id=d.id group by 1 order by 2 desc''').fetchall():
    print(r)"

# symlinks (keep the map current)
find ~ -maxdepth 2 -type l 2>/dev/null | while read l; do t=$(readlink "$l"); case "$t" in *user_config*) echo "$l -> $t";; esac; done
```

## Commit & push

After editing docs (or skills), commit in `~/.user_config/` and push to
`origin master`, scoping the commit to the files this task touched (stage
explicit paths, never `git add -A`). The full git workflow and the house
commit-message style live in the `dotfiles-management` skill.

## Hard rules

- NEVER copy a secret value into docs. Reference keys by NAME only
  (e.g. `GITHUB_PERSONAL_ACCESS_TOKEN`), redact values with `<redacted>`.
- Ground every claim in actual file reads — do not document from memory
  or guess. Re-read configs after changes.
- Keep the README's tool table and per-tool docs consistent when tools
  are added/removed.
