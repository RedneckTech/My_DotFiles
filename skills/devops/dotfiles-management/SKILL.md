---
name: dotfiles-management
description: Use when managing the ~/.user_config dotfiles via stow.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [dotfiles, stow, symlinks, config, setup]
---

# Dotfiles Management (~/.user_config + GNU Stow)

## When to Use

- Reconcile symlinks on a machine ("update stow", "apply the dotfiles").
- Set up a fresh machine from the dotfiles repo.
- A config file is stale or absent in `$HOME` but present in the repo.

The repo `~/.user_config/` (remote `RedneckTech/My_DotFiles`, branch `master`)
is the source of truth. It is split into a shared `home/` package (stowed by
every machine) plus per-host `host-<hostname>/` packages for machine-specific
files; stow links the packages into `~`.

## Agent-created skills (shared `skills/`)

The repo's top-level `skills/` dir is the shared home for Hermes agent-created
(self-improving) skills — the ones NOT in Hermes's bundled catalog. It is
git-tracked but NOT stowed; each host points Hermes at it with BOTH settings:

    hermes config set skills.create_dir '~/.user_config/skills'
    hermes config set skills.external_dirs '["~/.user_config/skills"]'

The two keys do different jobs and BOTH are required:

- `skills.create_dir` — where `skill_manage` writes NEW skills (empty = the
  profile-local `~/.hermes/skills/`). It also feeds the agent's startup skill
  list, but it is NOT scanned by the `skill_view` / `skills_list` tools.
- `skills.external_dirs` — extra read-only dirs the tools DO scan. Without it,
  `skill_view('<name>')` returns "not found" for every shared skill even though
  the files exist and the prompt lists them.

New skills the agent writes land in `create_dir`; edits to existing skills
happen in place. Sync the usual way: commit + push after a session, `git pull`
on the other host.

Caveats: bundled skills stay in `~/.hermes/skills/` (seeded by `hermes update`).
Local `~/.hermes/skills/` takes precedence over the external/create dirs, so a
skill present in both places shadows the shared copy — remove the local
duplicate when a skill moves into `skills/`. Never commit `~/.hermes/skills/`
runtime state (`.curator_ledger.jsonl`, `.usage.json`, `.locks/`,
`.bundled_manifest`).

## Shared AI assets (`ai/`)

The `home/ai/` dir is the portable, cross-machine home for AI-facing assets.
It lives in the shared `home/` stow package, so stow links the whole tree at
`~/ai/` on every machine:

- `home/ai/scripts/` → `~/ai/scripts/` — reusable helper scripts, one subdir
  per tool (`x3270/`, `bbs/`). Run by path; not on `$PATH`.
- `home/ai/references/` → `~/ai/references/` — verified, authoritative
  reference docs, one subdir per subject (`timesharing-basic/`). These are
  what the AI should trust over a vendor manual.

Each dir carries its own `README.md` index. Both hold COPIES of a project's
working copy (the project keeps the canonical one) — improve the project
copy, then re-copy here so every machine gets it; the READMEs record which
copy is canonical so the two don't silently diverge. Re-copy the WHOLE set
and its `README.md`, not just the file you edited: an index that predates a
new doc hides it from any agent that lists the directory before opening
files, and a partial copy leaves old and new docs side by side. Verify with
a diff loop (`for f in <src>/*.md; do diff -q "$f" "<dst>/$(basename $f)"; done`)
before committing. `.gitignore` covers `__pycache__/` and `*.pyc` so
bytecode from these scripts never gets committed.

## Core command

```
# dry run (always first) — home + the current host's package (host pkg optional)
stow -nR --no-folding -d ~/.user_config -t ~ home "host-$(hostname)"
# apply
stow -R  --no-folding -d ~/.user_config -t ~ home "host-$(hostname)"
```

The repo also ships two drivers: `update_dotfiles.sh` (simple: dry-run, confirm,
stow, then commit/push) and `update_dotfiles_safe.sh` (adds `--adopt` conflict
handling with backups to `~/.local/state/dotfiles-stow/backups/<ts>/`). Use the
safe one when a machine has existing-file conflicts.

Dry-run noise: stow prints `BUG in find_stowed_path? Absolute/relative
mismatch between Stow dir .user_config and path ~/.steam/...` for
pre-existing symlinks in the target that point outside the stow dir (Steam
runtime links are the usual case). It is harmless — the run still applies
and exits 0. Judge a dry run by the trailing "would cause conflicts" list,
not by these warnings.

## Rules

1. **Always pass `--no-folding`.** Without it stow folds whole directories into
   a single symlink, which collides with real dirs that must also hold
   non-managed content — `~/.config/opencode/` must stay a real directory so
   `node_modules/` can live alongside the stowed files.

2. **Host packages hold ALL machine-specific divergence — not just Hermes.**
   The `host-<hostname>/` package is the general home for any file that differs
   between machines: per-host live state, hardware-specific settings, secrets,
   machine-local config, generated/expanded content — anything not identical on
   every box. Rule of thumb: a file belongs in shared `home/` only if every
   machine uses the byte-identical copy; everything else goes in the package of
   the host that owns it.

   Hermes is one instance: `~/.hermes/config.yaml` is live state Hermes rewrites
   at runtime (carries `_config_version`, grows between checks) — put it in
   `host-<hostname>/.hermes/config.yaml` so each machine keeps its own regular
   file. `~/.hermes/SOUL.md` (persona) is read-only and identical everywhere —
   keep it in shared `home/` and let it be symlinked.

   Because the host package IS stowed, the tracked `config.yaml` would otherwise
   be symlinked over the live regular file and abort every stow run. Each host
   package therefore carries a `host-<hostname>/.stow-local-ignore` with
   `^/\.hermes/config\.yaml$` so stow skips it (stow auto-discovers this file;
   no `--ignore` flag or script change needed). The live `~/.hermes/config.yaml`
   is a regular file kept in sync with the host copy via `cp`, never a symlink.
   `hermes config set` writes ONLY the live `~/.hermes/config.yaml` — the repo
   copy `host-<hostname>/.hermes/config.yaml` goes stale and must be synced with
   `cp ~/.hermes/config.yaml host-<hostname>/.hermes/config.yaml` before
   committing, or the change never reaches git.

3. **Resolve machine-specific files with a host package, not `--adopt`.**
   `--adopt` MOVES the live file into the repo (overwriting the committed copy)
   then symlinks — it pollutes the repo with the machine's expanded/generated
   content, and a following `-R` restow rolls the whole change back anyway if a
   conflict remains. `--ignore` is a stopgap that leaves the file unmanaged. The
   durable fix is to move the divergent file into `host-<hostname>/` so only the
   owning machine tracks it.

4. **Back up before any destructive stow.** Before `--adopt`, copy both the live
   target AND the repo/package version, plus `git status` / `git diff`
   snapshots. The safe script already does this; reproduce it manually when
   driving stow directly.

5. **Stow is atomic on conflict.** If any target is "neither a link nor a
   directory", the whole operation aborts and nothing is applied. Diagnose with
   the `-n` dry run and read the trailing "would cause conflicts" list — do not
   assume a partial apply happened.

6. **Pulling with local WIP: stash, fast-forward, pop — rename detection does
   the rest.** When the remote renamed a file you have uncommitted edits to
   (e.g. `home/.hermes/config.yaml` → `host-<hostname>/.hermes/config.yaml`), a
   plain `git pull` refuses with "would be overwritten". `git stash push` →
   `git pull --ff-only` → `git stash pop` works cleanly: git's rename detection
   re-applies the stashed edit to the new path. Verify with `git diff` on the
   renamed file afterward.

7. **Only `home/` and `host-<hostname>/` are stow packages — a top-level repo
   dir is NOT.** `skills/` and `sys_docs/` sit at the repo root, git-tracked
   but never linked into `~`; that is deliberate (agents read them by repo
   path). To make a NEW tree appear in `~`, it must live UNDER a package:
   `home/ai/` links to `~/ai/`, a root-level `ai/` links to nothing. Never
   `stow` a root-level dir to "make it visible" — stow links its CONTENTS into
   `~` (`~/scripts`, `~/references`, even `~/README.md`). Move the tree under
   `home/` instead (`git mv ai home/ai`), then update the path references
   inside its own docs and any mirrored copy to the new `~/<name>/` location.
   `--no-folding` links into a PRE-EXISTING real directory without clobbering
   its unmanaged files, so a `~/ai/` that already held other files is fine as
   long as no individual target filename collides.

8. **Remote moved while you have LOCAL COMMITS: rebase, don't merge.**
   `git push` is rejected when `origin/master` has commits you do not have.
   `git fetch origin`, then check `git log --oneline master..origin/master`
   (remote-only) and `origin/master..master` (local-only), then
   `git rebase origin/master` and push. Rebase replays your UNPUSHED commits
   on top of the remote's and keeps history linear; a merge commit buries
   them. Never rebase commits that are already published — use a merge
   there.

9. **Commit only what the task touched — stage explicit paths, never
   `git add -A`.** The repo accumulates WIP from parallel agent tasks (skill,
   agent, and doc edits), so an unqualified add sweeps unrelated changes into
   your commit under a misleading message. `git status --short` first, `git add`
   the exact files, commit, then `git push origin master`. Report any unrelated
   modified/untracked files you left unstaged so the user can commit them
   separately. Commit messages follow the house style: short lowercase summary,
   no conventional-commit prefix.

## Reinstall checklist (`init-software.txt`)

`init-software.txt` at the repo root is the reinstall checklist for software
outside the default Kubuntu install. To regenerate it from the live system
(which commands to run, what to filter out of `apt-mark showmanual` / `brew
list` / `snap list`), see `references/init-software-checklist.md`.

## Secrets convention

Secrets live in gitignored `.env` files under the repo (e.g.
`home/.config/opencode/.env`) and are sourced by `~/.bashrc`. Whenever you touch
one (full treatment in the `mcp-server-setup` skill):

- **`export` the value, don't assign it bare.** `~/.bashrc` sources the file with
  plain `.`, and a bare `KEY=value` is shell-local — child processes don't
  inherit it. Write `export KEY=value`.
- **Gitignore before creating.** A fresh repo's `.gitignore` often doesn't cover
  `.env`; `git check-ignore` it first, add the path if missing, then `chmod 600`.
