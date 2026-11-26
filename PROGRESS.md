# Jarvis — Progress Log

> Update this file after every step. Newest entries go at the top of each log section.
> Instructions for the project: see `PROJECT_BRIEF.md`.

**Last updated:** 2026-11-26
**Current phase:** 0. Project setup
**Next action:** Step 1, the hardware check (see below)

---

## Status at a glance

| # | Step | Status |
|---|---|---|
| 0 | Create project folder + notes files | ✅ Done (2026-11-26) |
| 1 | Hardware check (GPU, VRAM, RAM) | ⬜ Not started |
| 2 | Install Ollama + pull test model | ⬜ Not started. Is Ollama already installed? Unknown |
| 3 | Set `OLLAMA_CONTEXT_LENGTH`, restart Ollama | ⬜ Not started |
| 4 | Install Hermes Agent (official Windows installer) | ⬜ Not started |
| 5 | `hermes setup` → Ollama endpoint | ⬜ Not started |
| 6 | Approvals mode = manual | ⬜ Not started |
| 7 | Smoke test (`ollama ps`, `hermes doctor`) | ⬜ Not started |
| 8 | Test Hermes' built-in voice / wake word | ⬜ Not started |

Legend: ⬜ not started · 🟡 in progress · ✅ done and verified · ❌ blocked

---

## Hardware (fill in after step 1)

| Item | Value |
|---|---|
| CPU | ? |
| RAM | ? |
| GPU | ? |
| VRAM | ? |
| Free disk space | ? |
| Windows build | Windows 11 Home, 10.0.26200 |

---

## Decisions log

- **2026-11-26:** Runner = Ollama. Agent framework = Hermes Agent (Nous Research). Hermes owns the agent loop, so we don't build our own.
- **2026-11-26:** Order: text + file actions → voice → memory → more tools → maybe a UI.
- **2026-11-26:** Voice fallback stack (only if Hermes' built-in voice fails): openWakeWord + faster-whisper + Piper.

---

## Open questions / assumptions to verify

These came from reviewing the plan. Check each one before relying on it.

1. **Context length 64000 may be too much for a laptop.** A longer context makes the model's working memory (the KV cache) much bigger. On a GPU with 6–8 GB of VRAM, 64k context with an 8B model will probably not fit, so Ollama will push part of the work onto the CPU and replies get much slower. Choose the value after step 1. Agent frameworks usually need at least ~16k–32k to work well, so look at the actual VRAM before picking.
2. **Native Windows support for Hermes Agent.** Check the official Hermes docs: is there a native Windows installer, or does it need WSL? Also check which voice and wake word features work on Windows.
3. **`qwen3:8b` fit.** It needs about 5–6 GB at default quantization, plus room for the context. Confirm against the RAM/VRAM numbers.
4. **Small local models and tool use.** 8B models can call tools, but they're less reliable than large models. Expect some failed file actions while testing. That's why approvals stay on manual.

---

## Completed steps

- **2026-11-26 — Step 0:** Created `PROJECT_BRIEF.md`, `PROGRESS.md`, `README.md`, `CLAUDE.md` in `%USERPROFILE%\Documents\jarvis`. The folder was empty before this.

---

## Errors & fixes

_None yet._ Format: `date — step — what happened — exact error text — fix / status`

---

## Next action

**Step 1: hardware check.** In PowerShell (normal, **not** admin), run:

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
"{0:N1} GB RAM" -f ((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB)
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion
Get-PSDrive C | Select-Object @{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}}
nvidia-smi
```

`nvidia-smi` only works on NVIDIA GPUs. It shows the real VRAM. (Windows often reports the wrong VRAM for cards with more than 4 GB, so don't trust the `Win32_VideoController` number for that.) Paste the output back into the chat.
