# 07 — Local LLM (llama.cpp + ROCm)

Self-hosted local inference on the RX 9070 XT. A Qwen2.5-Coder 14B model runs
on the GPU via ROCm, served by llama.cpp, and is wired into OpenCode as a
third provider alongside Zen and Go.

## Hardware / backend

- GPU: AMD **Radeon RX 9070 XT** (RDNA4, `gfx1201`), 16 GB VRAM.
- ROCm **7.2.4** (`/opt/rocm-7.2.4`, symlink `/opt/rocm` → `/etc/alternatives/rocm`);
  HIP runtime + hipBLAS/rocBLAS, HIP clang 22. Userspace only — the kernel
  `amdgpu` driver was already loaded, no `amdgpu-install`/dkms.
  (Reinstalled 2026-12-28 after the Dec 24 autoremove purge; the noble build's
  `lld` needs `~/ai/rocm-compat` for builds — see below.)
- Requires the `render` group (and `video`) on the user account to open
  `/dev/kfd`. `jpfeiff` is a member via `sudo usermod -aG render,video jpfeiff`.

## ROCm install (Ubuntu 24.04 / noble — the noble build; repo disabled post-26.04)

AMD's apt repo, pinned above Ubuntu's `universe` (which ships stale ROCm 5.7
packages under the same names and would otherwise win version resolution):

```bash
# key + source
curl -fsSL https://repo.radeon.com/rocm/rocm.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/rocm.gpg
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/rocm.gpg] https://repo.radeon.com/rocm/apt/latest noble main" \
  | sudo tee /etc/apt/sources.list.d/rocm.list
# pin (priority 1001 forces AMD's versions over universe's, permits downgrades)
# -> /etc/apt/preferences.d/rocm.pref  (Package: *, Pin: origin repo.radeon.com, Pin-Priority: 1001)
sudo apt update && sudo apt install -y rocm-hip-sdk cmake ninja-build
```

The pin is the one non-obvious step: without it, Ubuntu's `rocminfo` 5.7.1 /
`rocm-cmake` 6.0.0 / `hipcc` 5.7.1 clash with ROCm 7.2.4's exact-version deps.

### 26.04 upgrade status (2026-12-24)

The 24.04 → 26.04 release upgrade **disabled the ROCm apt source**:
`/etc/apt/sources.list.d/rocm.list` was renamed `rocm.list.disabled` because
it couldn't be auto-migrated to a `.sources` file; it still points at `noble`.
The release upgrade also dropped the ROCm metapackages (`rocm-hip-sdk`,
`rocm-hip-runtime`, `rocm-hip-libraries`, …) as obsolete, which orphaned every
ROCm library — and `apt autoremove` on 2026-12-24 **purged the entire ROCm
userspace**, including `/opt/rocm`. Reinstalled 2026-12-28 with
`sudo bash ~/ai/reinstall-rocm.sh` (re-enables `rocm.list` pointing at `noble`,
installs `rocm-hip-sdk`, marks the lib packages manual so autoremove can't
repeat). AMD has not published a 26.04 build yet:
`repo.radeon.com/rocm/apt/latest/dists/` lists only `noble/`, so the source
can't be re-pointed at `resolute`. Because the reinstalled stack is the noble
build, `lld` needs two 24.04-era libraries on 26.04 — see the llama.cpp
section and `~/ai/rocm-compat/`. The `/etc/apt/preferences.d/rocm.pref` pin
(priority 1001, origin `repo.radeon.com`) is active again now the source is
re-enabled.

## llama.cpp

- Source: `~/llama.cpp`, shallow clone (`git clone --depth 1 https://github.com/ggml-org/llama.cpp.git`),
  updated with `git fetch --depth 1 origin master && git reset --hard FETCH_HEAD`.
  Current: `6a1e889` (2026-12-28), llama 1.2.0-dev / ggml 1.3.0, built with GCC 15.2.
- Built with `GGML_HIP=ON`, `GPU_TARGETS=gfx1201`, `GGML_HIP_NO_VMM=ON`, Release.
  FlashAttention is a runtime flag (`-fa on` in `start-llm.sh`), not a build option.
- Use `~/ai/build-llama.sh` (does fetch/reset + configure + build + version
  print). It exports the two env vars a build on 26.04 needs:

```bash
export PATH=/opt/rocm/bin:$PATH
export LD_LIBRARY_PATH="$HOME/ai/rocm-compat${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -R)" \
  cmake -S ~/llama.cpp -B ~/llama.cpp/build -G Ninja \
    -DGGML_HIP=ON -DGPU_TARGETS=gfx1201 -DGGML_HIP_NO_VMM=ON \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++
cmake --build ~/llama.cpp/build -- -j 16
```

Why `LD_LIBRARY_PATH`: ROCm 7.2.4 is the noble build. Its
`/opt/rocm-7.2.4/lib/llvm/bin/lld` links `libxml2.so.2` and `libicuuc.so.74`,
which Ubuntu 26.04 no longer ships (it has `libxml2-16` / `libicu78`). Without
them cmake fails with "HIP compiler is not able to compile a simple test
program" (`lld: error while loading shared libraries: libxml2.so.2`).
`~/ai/rocm-compat/` holds those two noble libraries (extracted from the noble
`libxml2` + `libicu74` debs) — build-time only; the server does not need them
at runtime. After a release upgrade, also `rm -rf build` before reconfiguring:
a stale `build.ninja` pointed at gcc-13's `/usr/lib/gcc/x86_64-linux-gnu/13/libgomp.so`.

Binaries land in `~/llama.cpp/build/bin/` (`llama-server`, `llama-cli`,
`llama-bench`).

## Models

All in `/media/jpfeiff/NeonDrive/DevZone/Ai_Models/` (Qwen's official GGUF repo,
`Qwen/Qwen2.5-Coder-14B-Instruct-GGUF`; moved off `~/models/` to the NeonDrive
HDD). 14.77B params each:

| File (`qwen2.5-coder-14b-instruct-…`) | Size | bpw | Notes |
|------|------|-----|-------|
| `…-q5_k_m.gguf` | 9.79 GiB | 5.69 | **default** (`start-llm.sh`), 378 tensors: Q5_K + Q6_K output/embed |
| `…-q6_k.gguf` | 11.29 GiB | 6.56 | all non-F32 tensors at Q6_K; fits 64K only barely — see note |
| `…-q4_k_m.gguf` | 8.37 GiB | 4.87 | previous default; still present as a fallback |

Also stored (uncensored / abliterated mirror, bartowski imatrix quant):

| File | Size | bpw | Notes |
|------|------|-----|-------|
| `Qwen2.5-Coder-14B-Instruct-abliterated-Q6_K_L.gguf` | 11.64 GiB | 6.77 | Q6_K with `token_embd` + `output` at Q8_0 (336 Q6_K + 2 Q8_0). GGUF declares `n_ctx_train = 32768` (not 131072), so llama-server caps 64K → 32K and it loads at ~14.78 GiB process VRAM with q4_0 KV. From `bartowski/Qwen2.5-Coder-14B-Instruct-abliterated-GGUF`. |

Select another quant with `LLM_MODEL=… ~/bin/llm -s` (or edit the default in
`start-llm.sh`).

Downloads: `~/bin/hf-get <repo> [file…]` (alias for `hf download` with the
user's stored HF token auto-applied, `HF_XET_HIGH_PERFORMANCE=1`, longer
timeouts; single files land in `Ai_Models/`, whole repos in
`Ai_Models/<repo>/`; `--bg` runs it backgrounded with a log). ~4 MB/s is this
box's WiFi ceiling — parallel connections were slower, don't bother.

## Scripts (NOT in the dotfiles repo — plain files)

- `~/ai/start-llm.sh` — launches `llama-server` with the tuned flags below.
  Has a hard guard: exits with a clear error if the `render` group isn't
  active in the calling shell (prevents silent CPU-only fallback).
- `~/bin/llm` — start/stop wrapper: `llm -s` / `llm -k` (background + pidfile
  + health-check wait). Logs to `~/.local/state/llama-server/server.log`.
- `~/ai/reinstall-rocm.sh` — reinstalls the noble ROCm 7.2.4 userspace (run
  with `sudo bash`); `~/ai/build-llama.sh` — update + rebuild llama.cpp with
  the right env (see the llama.cpp section).

Tuning baked into `start-llm.sh`:

| Flag | Value | Why |
|------|-------|-----|
| `-ngl` | `99` | all layers in VRAM |
| `-fa` | `on` | flash attention |
| `-c` | `65536` | 64K context (see note below) |
| `--cache-type-k/v` | `q4_0` | quantized KV cache (q8_0 no longer fits with the bigger models; see note) |
| `--host --port` | `127.0.0.1:8080` | `LLM_HOST`/`LLM_PORT` override |
| `--alias` | `qwen-coder` | model id exposed via `/v1/models` |

Measured (llama-bench, 14B Q4_K_M, all layers GPU, `-fa on -ctk q8_0 -ctv q8_0`,
2026-12-28, build `6a1e889`): **1998 t/s** pp512, **54.7 t/s** tg128.
Server path (2026-12-28, 64K ctx, q4_0 KV, 64-token generations): Q5_K_M
**~48 t/s** gen, Q6_K **~43 t/s** gen; 2K-token prompt ~1725 t/s on Q4_K_M.
(The server log line "Flash Attention over K/V rows not supported, set to
disabled" is a separate fused-KV-rows optimization being off — FlashAttention
itself stays on; llama-bench confirms `fa=1`.)

### Context / VRAM budget note

OpenCode's build agent sends a ~26K-token prompt (all 11 MCP tool definitions
+ the superpowers plugin), which overflows a 16K server context. 64K context
with a quantized KV cache is what fits the 16 GB card — server process VRAM
(2026-12-28, `-c 65536 --cache-type-k/v q4_0`):

| model | process VRAM | headroom on 16 GB |
|-------|-------------:|------------------:|
| Q4_K_M (8.37 GiB) + q8_0 KV | ~15.0 GiB | ~1 GiB (old config) |
| Q5_K_M (9.79 GiB) + q4_0 KV | **14.37 GB** | ~1.5 GiB — default |
| Q6_K (11.29 GiB) + q4_0 KV | 15.68 GB | ~0.1 GiB — fits, but only just |

Because `q4_0` V-cache needs FlashAttention and the KV cache is half the size
of `q8_0`, swapping q8_0→q4_0 is what buys the room for Q5_K_M/Q6_K at 64K.
For Q6_K as the daily driver, drop `-c` to `32768` (KV halves again, ~1.8 GiB
saved) so the ~0.1 GiB margin isn't a coin flip with long prompts.

**KV cache in system RAM (`-nkvo`)**: `LLM_NKVO=1 ~/bin/llm -s` passes `-nkvo`
to llama-server, which keeps the KV cache in host RAM instead of VRAM. Tested
2026-12-28 with Q5_K_M + `q8_0` KV at 64K: process VRAM dropped 14.37 → 10.16
GB (with q4_0 KV: 14.32 → 10.8 GB), but attention then runs on CPU and reads
the KV over PCIe — generation fell from ~48 → ~25 t/s at 2K context and
~32 → ~10 t/s at 14K context (prompt processing 14K: 1526 → 1224 t/s). Only
worth it if you need the VRAM headroom (e.g. Q6_K with q8_0 KV or a much
bigger context) and can accept the throughput loss; default is KV in VRAM.

## OpenCode integration

`llamacpp` provider in `opencode.jsonc` (`npm: @ai-sdk/openai-compatible`,
`baseURL: http://127.0.0.1:8080/v1`), model id `qwen-coder`. Selected in the
TUI (`Ctrl+X M`) or `opencode run ... --model llamacpp/qwen-coder`. See
[02-opencode.md](./02-opencode.md).

## Gotchas (recap)

1. apt pin — otherwise ROCm won't install (version clash with universe).
2. `render` group — otherwise ROCm silently falls back to CPU (25 → 2229 t/s).
3. A shell that predates the `usermod` keeps the old groups until re-login.
