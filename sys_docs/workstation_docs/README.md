# Workstation — Master Index

Documentation for **jacob-x570aorusultra**, Jacob's primary desktop. Describes
the OS, hardware, user-installed software, configs/dotfiles, settings, and
systemd services. Grounded in live `ls`/`systemctl`/`glxinfo`/package-manager
output as of 2026-12-24.

| Doc | Covers |
|-----|--------|
| [01 — System & hardware](./01-system-and-hardware.md) | OS, kernel, CPU, GPU, RAM, storage, network, desktop environment |
| [02 — Installed software](./02-installed-software.md) | Package managers + full software/toolchain inventory |
| [03 — Configs & dotfiles](./03-configs-and-dotfiles.md) | dotfiles repo, shell, git/ssh, terminals, editor, input method |
| [04 — systemd & services](./04-systemd-and-services.md) | User + system units, timers, sockets |
| [05 — Desktop settings](./05-desktop-settings.md) | KDE Plasma, monitors, keybindings, launchers, autostart |

## Quick facts

- **OS**: Ubuntu 26.04.1 LTS (Resolute Raccoon), kernel 7.0.0-56-generic (HWE)
- **Desktop**: KDE Plasma 6.6.7 (Kubuntu) on **Wayland**, kwin_wayland WM,
  3× 2560×1440
- **Hardware**: Gigabyte X570 AORUS ULTRA · AMD Ryzen 9 3900X (12C/24T) ·
  32 GB RAM · AMD Radeon RX 9070 XT (16 GB, RDNA4)
- **Shell**: bash · **Editor**: micro · **Terminals**: ghostty / alacritty /
  yakuake / konsole · **Launcher**: rofi (+ krunner)
- **Package managers**: apt, Homebrew (`/home/linuxbrew/.linuxbrew`), snap,
  flatpak (RetroArch only), plus uv / cargo / npm / go toolchains
- **VMs**: libvirt + virt-manager / qemu (host's `virtlockd`/`virtlogd` running)
- **Dotfiles**: git repo `~/.user_config/` (remote `RedneckTech/My_DotFiles`),
  symlinked into `~`; secrets live in `.env` files sourced by `~/.bashrc`

## Relationship to the AI docs

`../AI_DOCs/` documents the AI/LLM stack (OpenCode, Hermes, Claude Code, Codex,
LLMDoc, and the local llama.cpp model) that runs *on top of* this workstation.
This directory documents the host itself — the two are complementary. Three
things bridge them: the LLMDoc pipeline (`llmdoc-serve`; see
[04-systemd-and-services](./04-systemd-and-services.md) and
`../AI_DOCs/03-llmdoc-pipeline.md`), the ROCm + local LLM stack
(documented as hardware/software here, as the inference pipeline in
`../AI_DOCs/07-local-llm.md`), and the MCP servers (binaries in `~/.local/bin`
here, wiring in `../AI_DOCs/02-opencode.md` and `../AI_DOCs/04-hermes-agent.md`).

## Conventions

- Re-probe before editing these docs; versions/hardware drift over time.
- Never record a secret here. Reference keys by name (e.g.
  `GITHUB_PERSONAL_ACCESS_TOKEN`) only.
- Drive labels reflect the mount points exactly as created (e.g.
  `/media/jpfeiff/MassStorge` is the literal label).
