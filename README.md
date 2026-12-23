# Run Qwen4 locally on Windows: Strata + Hermes Agent

A step-by-step guide to running **Qwen4-35B-A3B** entirely on your own PC with
[Strata](https://www.stratat.com), and driving it with a
[Hermes Agent](https://hermes-agent.nousresearch.com) — no cloud AI, no API
bills, nothing leaves the machine during use.

Written for one specific machine:

| Component | Spec |
|---|---|
| OS | Windows 11 (64-bit) |
| GPU | AMD Radeon RX 9070 XT, 16 GB VRAM (RDNA4, `gfx1201`) |
| System RAM | 32 GB |
| Storage | SSD (NVMe strongly preferred) |

If your machine differs, the steps still apply, but the model picks and speed
expectations in this guide are calibrated to the spec above.

> **Status of this guide:** drafted 2026-12-22 against Strata **v0.2.38**
> (the current GitHub release) and its documentation, plus the official Hermes
> Agent Windows docs. The RX 9070 XT is a maintainer-tested card for Strata,
> and two community benchmarks now report measured Qwen4 speeds on a 16 GB
> RX 9070 XT (December 2026) — see section 11 for those numbers and their
> caveats. Strata moves fast; when a command disagrees with your install,
> trust `strata launch --help` and the
> [release notes](https://github.com/Niko1221/Strata/releases).

---

## Table of contents

1. [What you are building (5-minute primer)](#1-what-you-are-building-5-minute-primer)
2. [Before you start](#2-before-you-start)
3. [Step 1 — AMD graphics driver](#3-step-1--amd-graphics-driver)
4. [Step 2 — Install Strata](#4-step-2--install-strata)
5. [Step 3 — Download and start Qwen4-35B-A3B](#5-step-3--download-and-start-qwen4-35b-a3b)
6. [Step 4 — Verify the local server](#6-step-4--verify-the-local-server)
7. [Step 5 — Install Hermes Agent](#7-step-5--install-hermes-agent)
8. [Step 6 — Point Hermes at Strata](#8-step-6--point-hermes-at-strata)
9. [Step 7 — Your first conversation](#9-step-7--your-first-conversation)
10. [Daily use](#10-daily-use)
11. [What speeds to expect (honestly)](#11-what-speeds-to-expect-honestly)
12. [Troubleshooting](#12-troubleshooting)
13. [Optional next steps](#13-optional-next-steps)
14. [Sources and version notes](#14-sources-and-version-notes)

---

## 1. What you are building (5-minute primer)

Three pieces, all on your PC:

- **Qwen4-35B-A3B** — the *model*. Alibaba's first open-weights Qwen4
  (released Dec 3, 2026). It is a Mixture-of-Experts (MoE) model: ~35 billion
  parameters total, but only ~3 billion "active" per token, plus a large
  n-gram lookup table (~20B parameters) that lives on disk. The low active
  count is exactly why a consumer PC can run it at useful speed.
- **Strata** — the *engine and app* that runs the model on your hardware and
  serves it as a local API. Strata is the reason this guide works on a 16 GB
  card: it splits the model across **GPU VRAM** (attention layers and the
  hottest "experts"), **system RAM** (cooler experts, computed by the CPU when
  the GPU cache misses), and **SSD** (the big n-gram/PLE lookup table). Your
  16 GB VRAM + 32 GB RAM + SSD together behave like one much bigger machine.
- **Hermes Agent** — the *agent*. A terminal AI assistant (by Nous Research)
  with tools: file editing, shell commands, web access, memory, skills. It
  talks to Strata over a plain local API (`http://127.0.0.1:8080/v1`), so
  "driving Hermes with Qwen4" just means telling Hermes where the local model
  lives.

```
+------------------------ This PC (Windows 11) ------------------------+
|                                                                      |
|   Hermes Agent (terminal)                                            |
|        |  OpenAI-compatible API, over localhost                      |
|        v                                                             |
|   Strata server   http://127.0.0.1:8080/v1                           |
|        v                                                             |
|   Strata engine (AMD HIP/ROCm) runs Qwen4-35B-A3B split across:      |
|     * GPU 16 GB VRAM : attention, shared parts, hot-expert cache     |
|     * RAM 32 GB      : cooler experts + KV cache (~6-7 GB kept       |
|                        free for Windows automatically)               |
|     * SSD            : model files + the ~11.5 GB n-gram/PLE table   |
+----------------------------------------------------------------------+
```

**Words you will see, in plain English:**

- **Token** — the unit of text a model reads/writes. Roughly 3/4 of a word.
  Speed is measured in tokens/s; this guide's section 11 has the measured
  numbers for this exact card (roughly 100–150 tok/s decode).
- **Context window** — how much text (prompt + conversation + tool output)
  the model can see at once, in tokens. Hermes needs **at least 64K**; this
  guide starts Strata with `--context 128k` so real agent sessions have
  headroom above that floor.
- **VRAM vs RAM** — VRAM is the memory on the graphics card (fast, but only
  16 GB here). RAM is the memory in the PC (32 GB here, slower to reach).
- **Quantization** — storing the model's numbers in fewer bits to make it
  smaller. `IQ3_XXS`, `IQ2_S`, `Q4_K_M` etc. are quant names; lower bits =
  smaller, faster, slightly dumber. The `IQ2_S`/`IQ3_XXS`/`IQ3_S` builds this
  guide uses are from ISTA-DASLab's GSQ-RCO quants.
- **MoE / active parameters** — the model has many small sub-networks
  ("experts"); each token only uses a few. Strata keeps the experts the model
  uses most in VRAM and computes the rest on the CPU from RAM — that is the
  "expert cache".
- **PLE / n-gram table** — a large lookup table (~11.5 GB) that is part of
  this model's architecture. It stays on your SSD and is read from there.
  This is why an SSD is not optional.
- **MTP draft layer (speculative decoding)** — a small extra layer that
  guesses the next tokens so the big model only verifies them. Strata turns it
  on by default; it is worth roughly +40-50% decode speed on this
  architecture.
- **API endpoint** — the local web address (`127.0.0.1:8080`) that Hermes and
  Strata talk over. "127.0.0.1" means "this machine only" — nothing is
  exposed to your network by default.

**What "local" does and does not mean:** inference never leaves the PC. You
still need internet for the one-time downloads (Strata itself, the AMD engine
package, and ~28 GB of model files), and some optional Hermes features (web
search, cloud tool APIs) need their own keys — those are out of scope here.

---

## 2. Before you start

Checklist:

- [ ] Windows 11, fully updated (Windows Update → check for updates).
- [ ] **At least 60 GB free SSD space.** The Qwen4 build downloads ~28 GB
      (model shards, the n-gram table, picture reader), the Strata engine
      package is ~0.5-1 GB, and Strata prepares working copies on first start.
      An NVMe SSD matters: the n-gram table is read from disk constantly.
- [ ] ~30 GB of internet data for the one-time downloads.
- [ ] An hour or two of wall-clock time, most of it waiting on downloads and
      the first-run preparation.
- [ ] (Recommended) Install **Windows Terminal** from the Microsoft Store —
      Strata's monitor and Hermes both look better in it than in the legacy
      console.

Verify your machine matches (2 minutes):

1. **GPU:** right-click Start → Task Manager → Performance → GPU. It should
   say "Radeon RX 9070 XT" with 16 GB dedicated GPU memory.
2. **RAM:** Settings → System → About → "Installed RAM" should read 32 GB.
3. **Disk:** Settings → System → Storage — check free space on your fastest
   drive.

Nothing in this guide needs administrator rights: both installers are
per-user installs.

---

## 3. Step 1 — AMD graphics driver

Strata bundles the whole ROCm/HIP runtime inside its engine package. The only
GPU software you need is AMD's normal driver:

1. Go to <https://www.amd.com/en/support/download/drivers.html> (or open
   AMD Software if it is already installed) and install/update
   **AMD Software: Adrenalin Edition** for the RX 9070 XT.
2. Reboot if the installer asks.

Do **not** install a separate "ROCm" or HIP SDK — Strata does not want one on
Windows, and having it changes nothing.

> Skip this step only if you know your Adrenalin driver is current (released
> within the last few months). Strata's engine checks that the driver can see
> the card before downloading 28 GB of model, and stops with a pointer to
> this driver if it cannot — see Troubleshooting.

---

## 4. Step 2 — Install Strata

This guide uses Strata's **Terminal** (the `strata` command). The desktop app
exists and is fine, but the pieces this guide needs — the guided launcher and
`strata connect hermes` — live in the Terminal. (They share model files, so
you can install the app later too.)

Open **PowerShell** (Start → type "PowerShell") and run the one-line
installer:

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

Then **open a new terminal** (so the PATH update applies) and check:

```powershell
strata --version
```

Notes:

- No admin rights needed; `strata` is added to your user PATH.
- If Windows shows a SmartScreen warning for the downloaded script/installer,
  that is normal for a per-user open-source installer; check the publisher
  and continue.
- The engine (the part that talks to your AMD card) is **not** installed yet —
  it downloads automatically with the first model, chosen for your card (the
  `rx9070` package: RDNA4 `gfx1201` code plus its ROCm runtime).

---

## 5. Step 3 — Download and start Qwen4-35B-A3B

### Which build to pick

Strata offers several quantized builds of Qwen4-35B-A3B. For this machine
(16 GB VRAM + 32 GB RAM), the two sensible ones, both from ISTA-DASLab's
hardware-checked GSQ-RCO quants:

| Build | Download (shard 1) | Why |
|---|---|---|
| **GSQ-RCO-IQ3_XXS** (this guide's pick) | 15.5 GB | Best quality/speed balance Strata validates on AMD for this model. Fits 16 GB VRAM + 32 GB RAM with room to spare. |
| GSQ-RCO-IQ2_S | 13.4 GB | Smaller and faster (less data shuttling between VRAM/RAM/CPU), slightly lower quality. Switch to this if IQ3_XXS feels slow. |

Avoid for now: `Q2_K_XL` (no AMD run recorded yet) and the bigger `IQ3_S` /
Unsloth `UD-Q4_*` builds (more RAM pressure on a 32 GB machine). You do not
have to take this guide's word for it — Strata's model screen labels every
build **fits / tight / does not fit** for *your* machine; trust those labels
if they disagree.

Every build also downloads a shared ~11.5 GB n-gram/PLE table (kept on disk,
not in memory) and a 0.9 GB picture reader.

### Preview the plan (downloads nothing)

```powershell
strata launch --plan --family qwen4-35b-a3b --model GSQ-RCO-IQ3_XXS
```

This prints what would download and how it would be configured. Nothing
changes on disk.

### Run the guided setup

```powershell
strata launch
```

Answer the screens as follows:

1. **Start:** "Set up from the beginning".
2. **Model:** Qwen4-35B-A3B → `GSQ-RCO-IQ3_XXS` (check the fits label).
3. **Folder:** accept the default (it shows free disk space).
4. **Context:** **128K**. (Hermes needs ≥64K to work at all, and its own
   system prompt + tools eat ~13K tokens of every window, so 64K makes real
   agent sessions compact constantly. 128K costs almost nothing here: Qwen4's
   KV cache is int8 at ~10.5 KB/token → ~1.3 GB at 128K, taken from the
   expert cache rather than RAM — and a 9070 XT community benchmark ran this
   card stable at 128K. See "Optional next steps" for going bigger.)
5. **Pictures:** leave on (default). The reader runs on the CPU for a 16 GB
   card and costs a few seconds per picture; turn it off (`--vision off`)
   only if you want to save the 0.9 GB download.
6. **Parallel requests:** accept "fit to your card" (1 on this machine).
7. **Tuning:** accept **quick** (~20 minutes; it measures settings on your
   actual PC) — or skip to get going sooner and run `strata launch --tune
   quick` later.
8. **Access:** "this computer only" (127.0.0.1), port **8080**. If it offers
   to create an API key, note it down (or run `strata launch --show-key`
   later); Hermes needs it in Step 6. Local-only access is private by
   default.
9. Save as a preset when offered (e.g. `qwen4`), then launch.

Equivalent one-shot command if you prefer:

```powershell
strata launch --family qwen4-35b-a3b --model GSQ-RCO-IQ3_XXS --context 128k
```

### What happens next (be patient)

- Strata downloads the AMD engine package for your card, then ~28 GB of model
  files. Time depends on your internet.
- First start also *prepares* the model (splits and packs it, builds the MTP
  draft layer from the file) — a few minutes of CPU work.
- The first inference after that loads weights from SSD; it is slower than
  later requests while the expert cache warms up. Normal.
- When it is up, you get a **monitor** window: view `1` (Overview) shows
  speed, VRAM, RAM, temperature; view `7` (Connect) shows the address, key,
  and per-app setup snippets. Press `q` when done and choose to **keep
  serving in the background**.

---

## 6. Step 4 — Verify the local server

The server should now answer on `http://127.0.0.1:8080`. In PowerShell:

```powershell
# List the model name the server reports (you need this exact string in Step 6).
# If you created an API key, add:  -Headers @{ Authorization = "Bearer ***" }
Invoke-RestMethod http://127.0.0.1:8080/v1/models
```

You should get a model id back (it starts with `qwen4`). **Copy it** — Hermes
must use the exact string.

If the request fails: is the server running? (`strata launch --status`), and
see Troubleshooting.

---

## 7. Step 5 — Install Hermes Agent

Hermes runs natively on Windows 11 — no WSL, no Docker. In PowerShell:

```powershell
iex (irm https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.ps1)
```

Then **open a new terminal** and check:

```powershell
hermes --version
```

Notes:

- No admin rights. Hermes installs under `%LOCALAPPDATA%\hermes` and adds
  `hermes` to your user PATH.
- The installer provisions everything Hermes needs (Git, Python, Node) itself.
- The installer may run a setup wizard and ask you to pick a model/provider.
  You can skip or back out of that — the next step points Hermes at Strata
  directly. (If it finished and picked something, no harm done.)

---

## 8. Step 6 — Point Hermes at Strata

Strata ships a tested Hermes configuration generator. First, *look* at what
it would write:

```powershell
strata connect hermes
```

It prints a ready-to-use Hermes config with your server's real address, key,
model name and context filled in, plus plain-language limits. Two things to
notice before applying it:

- Strata's tested Hermes config uses `provider: lmstudio` with an explicit
  `context_length`. That is deliberate: Hermes refuses context windows under
  64K unless the provider is `lmstudio` with `context_length` set. (The
  provider name is just Hermes's "talk OpenAI-style to this local address"
  profile; it has nothing to do with LM Studio the app.)
- `strata connect hermes --write` writes to `~\.hermes\config.yaml`. On
  native Windows, Hermes keeps its live data under
  `%LOCALAPPDATA%\hermes` — so rather than risk writing to a file Hermes does
  not read, apply the same values with `hermes config set`, which always
  lands in the right place.

### Apply the configuration

Replace `<MODEL>` with the exact model id from Step 4 (or from the
`strata connect hermes` output):

```powershell
hermes config set model.provider lmstudio
hermes config set model.base_url http://127.0.0.1:8080/v1
hermes config set model.default <MODEL>
hermes config set model.context_length 131072
hermes config set compression.enabled true
hermes config set compression.threshold_tokens 66428
hermes config set auxiliary.compression.context_length 131072
```

What these do:

- `model.*` — Hermes talks OpenAI-style to your local Strata server and knows
  the window is 128K.
- `compression.*` — when the conversation grows past ~66K tokens, Hermes
  summarizes it instead of falling off the end of the window. (Hermes's
  system prompt + 20 tools already consume ~13K tokens of every window, so
  compaction matters even at 128K.) `strata connect hermes` prints the exact
  threshold for your server; 66428 is the value for a 128K server.
- `auxiliary.compression.context_length` — the same window for Hermes's
  summarizer requests.

### If your Strata server has an API key

Put it where Hermes reads secrets — the `.env` file in Hermes's data folder
(`%LOCALAPPDATA%\hermes\.env` on native Windows):

```powershell
notepad $env:LOCALAPPDATA\hermes\.env
```

Add a line (no quotes):

```
OPENAI_API_KEY=***
```

Use the key `strata launch --show-key` prints, or the literal text
`strata-local` if your server runs without a key (Strata's tested config uses
that placeholder; any text works when the server has no key).

### Verify the wiring

```powershell
strata connect hermes --check
```

This sends one prompt and one tool call to the server the way Hermes would,
and reports both outcomes. You want both checks to pass. Then sanity-check
Hermes itself:

```powershell
hermes doctor
```

---

## 9. Step 7 — Your first conversation

One-shot test:

```powershell
hermes chat -q "Reply with exactly: LOCAL QWEN4 ONLINE"
```

Then interactive:

```powershell
hermes
```

Try one plain prompt ("write a haiku about a graphics card") and one that
must use a tool ("list the files in this folder") — tool calling is the part
that makes it an *agent*, and it is what `strata connect hermes --check`
already validated.

Expectations for the first minutes: the first reply after a server start is
the slowest (weights load from SSD, expert cache is cold). Later turns are
faster, and repeated agent prompts get faster still because Strata caches
conversation prefixes.

---

## 10. Daily use

| Task | Command |
|---|---|
| Start the model (saved preset) | `strata launch --preset qwen4` (or just `strata launch` and pick the preset) |
| Is it running? | `strata launch --status` |
| Stop it / free the GPU | `strata launch --stop` |
| Show the server's API key | `strata launch --show-key` |
| Update Strata (app, engine, configs) | `strata update` |
| Update Hermes | `hermes update` |
| Change settings / re-pick a model | `strata launch` (screens) |

Good hygiene on a 32 GB machine:

- Strata automatically keeps roughly 6-7 GB of RAM free for Windows and
  reserves ~1.3 GB of VRAM so the desktop does not fight it. Still: close
  games and huge browser sessions while a long agent run is active.
- When you are done for the day, `strata launch --stop` unloads the model and
  gives the VRAM and RAM back.
- The Strata monitor (view `1`) is the place to watch speed, VRAM, RAM and
  temperatures if something feels off.

---

## 11. What speeds to expect (honestly)

**Measured on this exact card** — two community benchmarks report
Qwen4-35B-A3B on a 16 GB RX 9070 XT (`gfx1201`), both December 2026, both
listed in Strata's community benchmark index:

- 2026-12-06, Windows 11, Ryzen 7 9700X (65 W ECO), 31.6 GB RAM, Unsloth
  UD-IQ3_XXS + BF16 MTP sidecar, 128K context, `--vram-reserve-mib 1280`:
  **decode 136–146 tok/s**, prefill **~2,200–2,330 tok/s** flat from 12K to
  117K, first token ~50 s at a 117K prompt, 21/21 requests clean. Read the
  caveats: the decode figures follow cache-proofed prefills (98.8–99.6%
  expert-cache hits during decode — best case, not session throughput), and
  the host was power-capped.
- Same rig with the gfx12 engine defaults instead of the tuned switch:
  ~112 tok/s decode, ~1,050 tok/s prefill. One environment switch
  (`STRATA_ATTN_LANECELL=0`, see Troubleshooting) roughly doubles prefill on
  this card.
- 2026-12-05, Linux, Ryzen 7 7800X3D, 96 GB RAM, same card: UD-IQ3_XXS
  122 tok/s short chat / 155 tok/s agent decode; UD-Q4_K_XL 113 / 147.

**Same architecture, more VRAM (the ceiling)** — Radeon AI PRO R9700 (32 GB,
`gfx1201`), all 10,240 experts resident in VRAM, ISTA GSQ-RCO builds, median
decode:

| Build | No draft layer | With MTP draft (`--spec 3`) |
|---|---|---|
| IQ2_S | ~86-92 tok/s | ~127-154 tok/s |
| IQ3_XXS | ~85-89 tok/s | ~121-149 tok/s |

**Older engine, other models (scale only)** — RX 9070 XT, pre-0.1.40:
Qwen3.8-Flash-Next Q2_0 ~60 tok/s short chat, ~48 at 128K; Coder IQ1_M at
32K on Windows (engine 0.1.34) ~29 tok/s decode, ~181 tok/s prompt read.

**What this means for your machine:** plan on roughly **100–150 tok/s decode**
for IQ3_XXS-class builds with the MTP draft layer (Strata's default), less
under heavy multi-turn agent load, and ~1,000–2,300 tok/s prompt reading
depending on the attention switch. The R9700 rows are the ceiling where every
expert fits in VRAM; a 16 GB card streams some experts from RAM, so real
sessions sit below the best case. That is comfortably fast for chat and agent
work — it is not cloud-model speed, and no quantization choice changes that
fundamental.

Ways to get the most out of it, in order of impact:

1. Keep the MTP draft layer on (Strata's default).
2. Set `STRATA_ATTN_LANECELL=0` (Troubleshooting) — about 2× prefill on
   `gfx1201`.
3. Run `strata launch --tune quick` — it measures settings on your actual PC.
4. Model files and the n-gram table on an NVMe SSD, not a hard drive.
5. If it still feels slow, switch to `GSQ-RCO-IQ2_S` (smaller = less
   VRAM↔RAM↔CPU traffic per token).
6. Close GPU-hungry apps; the desktop compositor uses VRAM too.

---

## 12. Troubleshooting

| Symptom | What it is / fix |
|---|---|
| `strata` or `hermes` "not recognized" | You are in the terminal that was open *before* the install. Open a new terminal. |
| Strata says it can't find an engine / the card | Update AMD Software: Adrenalin (Step 1), reboot, retry. From the Strata folder you can also run `engine\strata-device.exe --list-devices` and `--selftest` to see whether the HIP runtime sees the card. |
| Setup stops before the model download, naming the driver | Same as above — the engine verifies the driver sees the card first. |
| Windows Firewall prompt on first start | Allow it. The server binds to 127.0.0.1 (this machine only); the prompt is about the engine's network sockets. |
| Start appears to hang right after launch on an RX 9000 card | A known cold-start hang, fixed by `STRATA_VERIFY_ASYNC_LAUNCH=1`, which recent Strata sets automatically for `gfx1201`. Run `strata update` and retry. |
| "no host memory for the experts", or the whole PC freezes/stutters | RAM pressure. Close apps (browser with many tabs, games), restart the model (`strata launch --stop` then `--preset ...`). Strata's memory guard already keeps ~6-7 GB for Windows on a 32 GB machine; it cannot invent more. |
| Everything is slow | Run `--tune quick`; confirm files are on NVMe; consider `GSQ-RCO-IQ2_S`; watch the monitor (view `1`) for VRAM/RAM thrash while it runs. |
| Prompt reading stays around ~1,000 tok/s on an RX 9000 card | A measured `gfx1201` quirk: the engine default `STRATA_ATTN_LANECELL=1` (inherited from the R9700, where it helps) costs about half the prefill rate and a fifth of decode on the 9070 XT. Set the engine env var `STRATA_ATTN_LANECELL=0` in Strata's settings and restart the model — the community benchmark measured ~2,300 tok/s with it (on engine 0.1.74; harmless if your engine version ignores it). |
| First long prompt (~30K+ tokens) crashes with `HIP 719` / `0xC0000005` after you raised `--vram-reserve-mib` above 1280 | Known crash family (#8387): with the CPU prefill share armed, a 1536 MiB reserve fails on long first prompts. Go back to 1280 (the automatic value on 16 GB cards), or set `STRATA_PREFILL_CPU_SHARE=0` to keep a larger reserve. |
| Hermes: model not found / 404 / unknown provider | `model.default` must match the server's model id *exactly* (Step 4's `/v1/models` output). Re-run `strata connect hermes` and compare. Also confirm the server is running (`strata launch --status`). |
| Hermes never compacts, or complains about the window | `model.context_length` and `auxiliary.compression.context_length` not set — redo the `hermes config set` commands in Step 6. |
| Hermes auth errors against a local server | The server has an API key and Hermes doesn't know it: put `OPENAI_API_KEY=*** in `%LOCALAPPDATA%\hermes\.env` (see Step 6). |
| First reply takes a very long time | Normal on a cold start: weights load from SSD and the expert cache warms up. Give it a couple of minutes once, then re-test. |
| Weird characters / boxes in the terminal | Use Windows Terminal (Hermes and Strata handle UTF-8 automatically; the legacy `cmd.exe` console does not). |
| `irm \| iex` complains about scripts | The piped form does not need an execution-policy change; if a *downloaded file* is blocked, use `powershell -ExecutionPolicy Bypass -File .\install.ps1` instead. |
| Want to start over cleanly | `strata launch --stop`, then remove the model folder Strata named in its plan (`strata launch --plan` shows the data dir), and re-run Step 3. Hermes config: `hermes config unset model.default` etc. |

---

## 13. Optional next steps

- **Bigger context.** Qwen4's conversation memory is cheap (hybrid attention:
  ~0.3 GB of KV at 32K, ~2.6 GB at 256K in int8), and this guide's 128K is
  already proven stable on this card. 256K and up is possible — one
  community member runs Hermes against Strata at ~256K on a 16 GB-VRAM card —
  at the cost of a larger expert-cache shortfall. The real constraint on
  32 GB RAM is expert residency, not the KV cache.
- **Other builds.** The `strata launch` model step lists everything Strata
  offers for Qwen4-35B-A3B — Unsloth `UD-*` quants, `.strata` tiers
  (Compact/Balanced/Ultra), and SC117's abliterated (uncensored) IQ2_S/IQ3_XXS.
  The fits/tight labels are computed for your machine; the explicit family
  selector is `--family qwen4-35b-a3b --model <NAME>`.
- **Pictures.** Qwen4-35B-A3B reads images; with the default setup the reader
  runs on the CPU (a few seconds per picture on this card). Hermes can be
  shown images once the server reports vision for the model.
- **Other agents.** Strata can configure Claude Code, Codex CLI, OpenCode,
  OpenClaw and others the same way: `strata connect` lists them,
  `strata connect <name> --check` validates.
- **LAN access.** `strata launch --access lan` exposes the server to your
  network (Strata generates an API key; keep it on beyond localhost).
- **Hermes extras.** The Hermes desktop app (`hermes desktop`), web
  dashboard (`hermes dashboard`), and tool integrations (web search etc.)
  all work the same against a local model; cloud-tool keys are separate from
  this setup.

---

## 14. Sources and version notes

Verified 2026-12-22 against:

- Strata **v0.2.38** release (GitHub `Niko1221/Strata`, published 2026-12-22)
  and its docs: `INSTALL.md`, `TERMINAL_LAUNCH.md`, `AMD_HIP.md` (RX 9070 XT /
  `gfx1201` = maintainer-tested; Windows `rx9070` engine package),
  `QWEN4_35B.md` (build list, GSQ-RCO sizes, R9700 measurements, Windows
  memory guard #8413, RX 9000 start-hang fix #7915/#7967), and the
  `strata connect` harness source (tested Hermes config, 64K floor,
  ~12.9K-token Hermes overhead).
- Community benchmarks on a 16 GB RX 9070 XT (`gfx1201`), from Strata's
  `docs/COMMUNITY_BENCHMARKS.md` and `docs/bench-results/`: the 2026-12-06
  Windows report (`2026-12-06-community-rx9070xt-qwen4-reserve1280`) and the
  2026-12-05 Linux report.
- Hermes Agent official docs: Windows (Native) Guide, Platform Support,
  Local Models.
- Qwen4-35B-A3B release coverage (Alibaba, Dec 3 2026): 35B-total / ~3B-active
  MoE plus the n-gram lookup table.

Strata ships releases most weeks; the one-liner installers above always fetch
the current release. If a screen or flag has moved, `strata launch --help`
and the [release notes](https://github.com/Niko1221/Strata/releases) are the
authority.
