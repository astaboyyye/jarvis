# Jarvis

A personal, local desktop AI assistant for Windows 11. It runs on Ollama (local models) and Hermes Agent (agent loop).

## Files in this folder

| File | What it's for |
|---|---|
| `PROJECT_BRIEF.md` | Goal, decisions, setup plan, safety rules and how to work with me. **The instructions for any AI chat.** |
| `PROGRESS.md` | Live log: status, hardware, decisions, completed steps, errors, next action. **Read this to find out where we are.** |
| `CLAUDE.md` | Short pointer file that Claude Code reads automatically when it opens this folder. |

## Using this with a Claude Desktop project

1. Create a project in Claude Desktop called "Jarvis".
2. Add this folder (or these files) to the project's knowledge.
3. Paste the contents of `PROJECT_BRIEF.md` into the project's custom instructions, or tell Claude to read it.
4. Start each new chat with: *"Read PROGRESS.md and continue from the next action."*

Note: if Claude Desktop **copies** the files into the project instead of linking to the folder, the copies won't update when `PROGRESS.md` changes. Re-upload `PROGRESS.md` after big updates, or connect the folder with the filesystem connector so Claude reads the live file.
