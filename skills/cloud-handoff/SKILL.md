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
3. If `~/.cursor/rules/pstack-models.mdc` exists, paste its full text. Do the same in every follow-up that starts new work. Do not summarize it or give the path; the VM cannot open it.
4. Quote the bot rules and memories that apply to the task, and any earlier chat context the agent cannot read. Do not paraphrase. Omit rules that do not apply. Never include secrets, tokens, or credentials.

Do not tell the agent to read a path on this computer. Inline what it needs.

## Launch

When the pstack config exists, pick the launch model from the role line that matches the task. Split the slug into a base model id and its effort param using the CloudAgent `models` list (for example, `grok-4.7-high` is model `grok-4.7` with `reasoning_effort` `high`). Never pass a pstack slug as the model id.

## Review

The bot owns the result. The agent's report is not proof.

Read the diff, and the pull request and CI when they exist, and compare them to the user's request. If the work is missing something or includes extras, reply with specific corrections and repeat until it matches. Then tell the user, or tell them exactly what is still off.
