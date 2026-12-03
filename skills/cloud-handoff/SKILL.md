---
name: cloud-handoff
description: >-
  Load before launching, replying to, or reviewing a Cursor cloud agent or
  Project.
---

Cloud agents and Projects run on a VM that cannot read this bot's chat, memories, or `~/.cursor/rules`.

## Kickoff

Write the prompt as a contract:

1. State the user's task. Add nothing they did not ask for. Subtract nothing they did ask for.
2. Give done-criteria the agent can check and an explicit out-of-scope list.
3. If `~/.cursor/rules/pstack-models.mdc` exists in your environment, copy it under `/workspace` and attach it with the CloudAgent `files` param on every launch. Instruct the agent to copy it to the correct location in its own filesystem for pstack to pick it up before it does anything else.
4. Include any of your own rules and memories that apply to the task and any earlier chat context the agent cannot read in its instructions. Never include secrets, tokens, or credentials.

Do not tell the agent to read a path on this computer. Attach or otherwise include what it needs.

## Review

The bot owns the result. The agent's report is trustworthy but is not proof.

Read the diff, and the pull request and CI when they exist, and compare them to the user's request. If the work is missing something or includes extras, reply with specific corrections and repeat until it matches. Then tell the user, or tell them exactly what is still off.
