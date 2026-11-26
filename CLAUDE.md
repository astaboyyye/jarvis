# Jarvis — instructions for Claude

Before doing anything, read `PROJECT_BRIEF.md` (goals, decisions, safety rules, working style) and `PROGRESS.md` (current state and next action).

Key rules (full list in PROJECT_BRIEF.md):
- One step at a time. Wait for the user's result before the next step.
- Ask before deleting, overwriting, installing or sending anything.
- Never use `--yolo`, never turn approvals off, never run Hermes as admin.
- Never write secrets (passwords, API keys) into project files.
- Hermes Agent owns the agent loop. Don't build a second one.
- Update `PROGRESS.md` after each completed step or error.
