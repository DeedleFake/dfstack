---
name: cloud-handoff
description: >-
  Load before launching, replying to, or reviewing a Cursor cloud agent or
  Project. Not for local helper subagents.
---

Cloud agents and Projects run on a VM that cannot read this bot's chat, memories, or `~/.cursor/rules`. Local helpers can. Do not use this skill for them.

## Kickoff

Write the prompt as a contract:

1. State the user's task in their words. Add nothing they did not ask for.
2. Give done-criteria the agent can check, and an explicit out-of-scope list.
3. If `~/.cursor/rules/pstack-models.mdc` exists, copy it under `/workspace` and attach it with the CloudAgent `files` param on every launch and every reply that starts new work. `files` takes `file://` URLs; the file is saved under `uploads/` in the agent's workspace and its path is listed in the prompt.
4. Quote the bot rules and memories that apply to the task, and any earlier chat context the agent cannot read. Do not paraphrase. Omit rules that do not apply. Never include secrets, tokens, or credentials.

Do not tell the agent to read a path on this computer. Inline what it needs.

## Review

The bot owns the result. The agent's report is not proof.

Read the diff, and the pull request and CI when they exist, and compare them to the user's request. If the work is missing something or includes extras, reply with specific corrections and repeat until it matches. Then tell the user, or tell them exactly what is still off.
