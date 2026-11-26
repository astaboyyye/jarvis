# Jarvis — Project Brief

> The standing instructions for any AI chat working on this project.
> Read this first, then read `PROGRESS.md` to see where things stand.

## Goal

Build **Jarvis**, a local desktop AI assistant on my Windows 11 laptop.

- Project folder: `%USERPROFILE%\Documents\jarvis`
- Build order:
  1. Text chat + file actions
  2. Voice: speech-to-text, text-to-speech, wake word
  3. Memory
  4. More tools
  5. Maybe a desktop UI

## Decisions so far

| Area | Choice | Notes |
|---|---|---|
| Local model runner | **Ollama** | Serves models through an OpenAI-compatible API at `http://127.0.0.1:11434/v1` |
| Agent framework | **Hermes Agent** (Nous Research), native Windows | It runs the agent loop. **Do not build a second agent loop on top of it.** |
| First test model | `qwen3:8b` | Assumes 16 GB+ RAM. Confirm after the hardware check. |
| Voice fallback (only if Hermes' built-in voice doesn't work) | openWakeWord (wake word), faster-whisper (STT), Piper (TTS) | Test Hermes' built-in voice first |

## Planned setup

Check each step against the current official docs before running it.

1. Check hardware in PowerShell (GPU, RAM, `nvidia-smi` if NVIDIA).
2. Pull a test model: `ollama pull qwen3:8b`.
3. Set `OLLAMA_CONTEXT_LENGTH` to `64000` and restart Ollama.
4. Install Hermes Agent with the official Windows installer.
5. Run `hermes setup` with custom endpoint `http://127.0.0.1:11434/v1` and a blank API key.
6. Set approvals mode to **manual** in `config.yaml`.
7. Test in an empty folder, then check with `ollama ps` and `hermes doctor`.
8. Check whether Hermes' built-in voice and wake word work on this machine before building a separate voice layer.

## Safety rules (non-negotiable)

- Never use `--yolo` and never turn approvals off.
- Never run Hermes as administrator.
- Ask me before **deleting, overwriting, installing, or sending** anything.
- Never store passwords or API keys in project notes. Use environment variables or a secrets manager, and keep them out of this folder's notes.

## How to work with me

- Tell me clearly what you can do directly and what I have to run myself.
- **One step at a time.** Wait for my result before giving the next step.
- Explain new concepts simply: first an analogy, then the technical version.
- Correct me if my assumptions or architecture are wrong. Don't just go along with them.
- Keep `PROGRESS.md` up to date with decisions, completed steps, errors and next actions, so a later chat can continue from it.
