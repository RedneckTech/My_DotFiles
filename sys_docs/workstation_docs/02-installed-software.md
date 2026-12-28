# 02 — Installed Software

Software is installed through **five** paths. Know which one a tool came from
before upgrading it, or you'll break a symlink / leave an orphan.

| Manager | Prefix / scope | Notes |
|---------|---------------|-------|
| **apt** (`dpkg`) | system | 114 manually-installed packages (the base + user apps) |
| **ROCm** (AMD apt repo) | `/opt/rocm-7.2.4` | HIP SDK 7.2.4, `repo.radeon.com` pinned above `universe` (local LLM compute) |
| **Homebrew** | `/home/linuxbrew/.linuxbrew` | 259 formulae (18 top-level; the Qt6/mesa/ffmpeg stack lives here) |
| **snap** | `/snap` | 6 user apps + bases |
| **flatpak** | system | 1 app (RetroArch) |
| **uv / npm / cargo / go** | `~/.local`, `~/.hermes`, `~/.cargo`, `~/go` | language toolchains + agent-managed tools |

## Toolchain versions (probe, don't trust these over time)

- C/C++: gcc/g++ 15.2 (`/usr/bin`; gcc 13/14/16 also present as compat);
  `make`, `pkg-config`, `clangd` (apt).
- Rust 1.98.1 — via Homebrew (`/home/linuxbrew/.linuxbrew/bin/{rustc,cargo}`).
- Go 1.27.1 — via Homebrew (`/home/linuxbrew/.../go/1.27.1`); `GOPATH=~/go`
  currently empty.
- Java — OpenJDK via Homebrew (`openjdk`).
- Python 3.14 — Homebrew `python@3.14` (system `python3` is 3.14.9, PEP 668
  externally-managed → use a venv/uv, never bare `pip install`).
- Node v26.8.2 / npm 11.19.1 — **Hermes-managed** (`~/.local/bin/node`,
  symlinked to `~/.hermes/node`). Global npm packages install into
  `~/.local/lib/node_modules`.
- Zig — `~/.local/bin/zig` with language server `~/.local/bin/zls`.

## Homebrew — top-level (`brew leaves`)

`fastfetch glances glew glfw go gum lazygit libxpm openjdk patchelf qt ripgrep
rust sdl2_image sdl2_ttf shellcheck starship superfile`

Highlights: the full **Qt6 stack** (`qt`, ~20 `qt*` formulae — used by the gui
agent), **mesa/ffmpeg/llvm** (transitive for the graphics stack), plus CLI
tools `ripgrep`, `shellcheck`, `fastfetch`, `glances`, `gum`, `lazygit`,
`superfile`. One cask: **codex** (OpenAI Codex CLI).

## User-local binaries (`~/.local/bin`)

`codegraph cua-driver fbc gen-llms-txt.py github-mcp-server hermes hermes-acp
hermes-agent hercules inv invoke llmdoc lua-language-server markitdown-mcp
mcp-filesystem-server mcp-server-memory mcp-server-sequential-thinking node
npm npx playwright-mcp tealdeer terminal-driver-mcp tldr zig zls`

This is the agent/toolchain layer (Hermes, its MCP servers, uv-installed
tools, language servers). `uv` itself lives at `~/.hermes/bin/uv`. The MCP
servers wire into both OpenCode (`../AI_DOCs/02-opencode.md`) and Hermes
(`../AI_DOCs/04-hermes-agent.md`).

`tealdeer` (the `tldr` client) is a manual GitHub-release binary because the
apt `tldr`/`tealdeer` (< 1.8.0) are broken — `tldr.sh/assets/tldr.zip` now
serves an HTML redirect, so `--update` fails with "Could not find central
directory end". tealdeer ≥ 1.8.0 downloads from the GitHub releases asset.

## uv tools (`uv tool list`)

- `huggingface-hub` v2.2.0 (→ `hf`, `tiny-agents`)
- `llmdoc` v0.3.1
- `markitdown-mcp` v0.0.1a7

## ROCm & local LLM stack

- **ROCm 7.2.4** — AMD HIP SDK at `/opt/rocm-7.2.4` (symlink `/opt/rocm`),
  installed via `rocm-hip-sdk` (+ `cmake`, `ninja-build`) from
  `repo.radeon.com/rocm/apt/latest`, pinned above `universe` in
  `/etc/apt/preferences.d/rocm.pref`. For the RX 9070 XT (`gfx1201`).
- **Post-26.04 upgrade**: the `repo.radeon.com` apt source was disabled by the
  release upgrade (`/etc/apt/sources.list.d/rocm.list` → `rocm.list.disabled`;
  it couldn't be auto-migrated to a `.sources` file and still points at
  `noble`). The upgrade also dropped the ROCm metapackages as obsolete, and
  `apt autoremove` (2026-12-24 21:20) purged the whole ROCm userspace. It was
  reinstalled 2026-12-28 with `sudo bash ~/ai/reinstall-rocm.sh` (noble 7.2.4
  build; re-enables the source and marks the libs manual). The noble `lld`
  needs two pre-26.04 libs (`libxml2.so.2`, `libicu*.so.74`) at build time —
  kept in `~/ai/rocm-compat/`. AMD has not published a 26.04 (`resolute`)
  build yet (`repo.radeon.com/rocm/apt/latest/dists/` lists only `noble/`).
  See `../AI_DOCs/07-local-llm.md`.
- **llama.cpp** — built from source at `~/llama.cpp` (`GGML_HIP=ON`,
  `GGML_HIP_NO_VMM=ON`, `gfx1201`); binaries in `~/llama.cpp/build/bin/`
  (`llama-server`, `llama-cli`, `llama-bench`). Rebuild/update:
  `~/ai/build-llama.sh`.
- **Models** (Qwen2.5-Coder-14B-Instruct, 14.77 B params, in
  `/media/jpfeiff/NeonDrive/DevZone/Ai_Models/`): `qwen2.5-coder-14b-instruct-q5_k_m.gguf`
  (9.79 GiB, default), `…-q6_k.gguf` (11.29 GiB), `…-q4_k_m.gguf` (8.37 GiB,
  previous default). Server runs 64K ctx with `q4_0` KV cache (Q5_K_M fits with
  ~1.5 GiB VRAM to spare; Q6_K fits at ~15.68 GB, only ~0.1 GB spare).
- **Scripts** (plain files, not in the dotfiles repo): `~/ai/start-llm.sh`
  (server launch, tuned flags) and `~/bin/llm` (`llm -s` / `llm -k`).
- **nvtop 3.3.2** — built from source at `~/nvtop` (tag `3.3.2`, `AMDGPU_SUPPORT=ON`)
  and installed to `~/.local/bin/nvtop`, shadowing apt's `3.0.2` which aborts on
  RDNA4 when a process saturates VRAM (`assert gpu_memory_percentage <= 100`).
  Needs `libudev-dev` at build time (present).

Full details (install, tuning, OpenCode wiring): `../AI_DOCs/07-local-llm.md`.

## Mainframe — Hercules Hyperion (built from source)

- **Hercules Hyperion** (SDL 4.x), the IBM S/370 · S/390 · z/Arch mainframe
  emulator, built from source at `~/MainFrames/hyperion` (git master of
  SDL-Hercules-390/Hyperion, HEAD `e4b3c8b8`).
- **Version**: 4.9.1.11618-SDL-ge4b3c8b8 (built 2026-11-18).
- **Build**: autotools. The `-dev` headers (zlib, bzip2, libltdl) come from
  Homebrew (`/home/linuxbrew/.linuxbrew`), passed via
  `CPPFLAGS=-I/home/linuxbrew/.linuxbrew/include` and
  `LDFLAGS=-L/home/linuxbrew/.linuxbrew/lib -Wl,-rpath,...`.
  `./configure --prefix=$HOME/.local`, then `make clean && make -j16 && make
  install`. (A `make clean` is required after any `--prefix` change:
  `-DMODULESDIR` is baked into object files at compile time and make won't
  recompile them on its own.)
- **Installed under `~/.local`** (on PATH):
  - `~/.local/bin` — `hercules` + ~40 utilities (`dasdinit`, `dasdconv`,
    `dasdcopy`, `cckdcdsk`, `cckdcomp`, `cckdmap`, `tapecopy`, `hetget`,
    `vmfplc2`, `card2txt`, …; several are `dasdcopy` symlink aliases such as
    `fba2cfba`).
  - `~/.local/lib` — shared libs `libherc{,.d,.s,.t,.u}.so`.
  - `~/.local/lib/hercules` — 17 device modules (`hdt*.so`) + `dyncrypt` /
    `dyngui`.
- **Runs from anywhere**: libs resolve via rpath to `~/.local/lib` (no
  `ld.so.conf` change needed); device modules dlopen from the baked-in
  `MODULESDIR` (`~/.local/lib/hercules`).
- **Guest-OS material** lives in `~/MainFrames/`: the TK4- distribution
  (`mvs-tk5/`), TK4-/MVS 3.8 zips and manuals. The 3270 BBS server project is
  separate — see `01-system-and-hardware.md` (BlackBox) and the 3270DEV agent
  in `../AI_DOCs/02-opencode.md`.

## snap

User apps: `discord`, `firefox`, `ghostty` (terminal), `marktext` (markdown
editor), `thunderbird`, `bash-language-server`. Plus snap bases/runtimes
(`core20/22/24/26`, `mesa-2404`, `gnome-*-2204/2404`, `gtk-common-themes`,
`snapd`, `firmware-updater`).

## flatpak

- `org.libretro.RetroArch` (game emulator frontend).

## Clipboard history (cliphist + rofi)

- `cliphist` 0.5.0 (apt) + `wl-clipboard` — Wayland clipboard history, picked
  via rofi on Mod1+v. Daemon: `cliphist.service` (systemd user unit) running
  `wl-paste --watch cliphist store`.
- **wl-clipboard is built from source at 2.3.0** (tag `v2.3.0`, meson), installed
  to `~/.local/bin` and shadowing apt's 2.2.1. Ubuntu 26.04 ships 2.2.1, which
  only speaks the wlroots `wlr-data-control` protocol; KWin implements
  `ext-data-control-v1` instead, and wl-clipboard only supports that from 2.3.0
  onward. With 2.2.1, `wl-paste --watch` dies with "Watch mode requires a
  compositor that supports the wlroots data-control protocol". Build:
  `meson setup build --prefix=$HOME/.local -Dfishcompletiondir=no && ninja -C
  build install` (needs `meson` + `wayland-protocols` >= 1.39 from apt; the
  ext-data-control XML comes from the system `wayland-protocols` 1.47 package,
  not the bundled 1.24 subproject fallback).
- Picker command: `cliphist list | rofi -dmenu -display-columns 2 | cliphist
  decode | wl-copy`. The service uses the built `~/.local/bin/wl-paste` by
  absolute path (systemd's user PATH doesn't include `~/.local/bin`).

## apt — notable manually-installed packages

Grouped (full manual list is 114 packages):

- **Desktop env**: `kubuntu-desktop`, `kubuntu-wallpapers`, `kde-config-fcitx5`.
- **Terminals/editors/launchers**: `alacritty`, `yakuake`, `micro`, `rofi`.
- **Dev tooling**: `shellcheck`, `shfmt`, `python3-pylsp`, `clangd`, `stow`,
  `eza`, `zoxide`, `fzf`, `nala`, `cmake`, `ninja-build`, `meson`,
  `wayland-protocols`.
- **FPGA/Verilog**: `iverilog` (12.0), `verilator` (5.020).
- **BBS/3270**: `x3270`, `c3270`.
- **Media/gaming**: `vlc`, `steam:i386`, `qpittorrent`, emulators via flatpak
  (RetroArch) — PCSX2/RPCS3 config dirs exist under `~/.config`.
- **GPU/monitoring**: `nvtop`, `radeontop`, `lm_sensors`, `mesa-utils`,
  `mesa-vulkan-drivers`, `xserver-xorg-video-amdgpu`.
- **Virtualization**: `qemu-system-x86`, `virt-manager`, `ovmf`,
  `libvirt-clients`, `libvirt-daemon-system`.
- **Storage/filesystems**: `btrfs-progs`, `lvm2`, `xfsprogs`, `jfsutils`,
  `reiserfsprogs`, `exfatprogs`, `dmraid`, `dmeventd`, `kpartx`,
  `thin-provisioning-tools`.
- **Cloud/transfer**: `rclone`, `p7zip-full`, `unrar`.
- **Input**: `fcitx5-chinese-addons`, `fcitx5-frontend-all`,
  `fcitx5-material-color`.
- **Security/util**: `clamav`, `mokutil`, `htop`, `tree`.
- **CLI niceties** (also some via brew): `fzf`, `ripgrep`, `eza`, `zoxide`,
  `gum`, `lazygit`, `superfile`.
- **Clipboard (Wayland)**: `cliphist`, `wl-clipboard` — rofi picker on Mod1+v
  (see "Clipboard history" below).

## Language servers (LSP) present

`bash-language-server` (snap) · `python3-pylsp` (apt) · `clangd` (apt) ·
`lua-language-server` (`~/.local/bin`) · `zls` (zig, `~/.local/bin`).
