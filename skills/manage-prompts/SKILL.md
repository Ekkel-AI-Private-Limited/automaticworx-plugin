---
name: manage-prompts
description: Read and update AWX agent prompts across live, sandbox, and foundation scopes, including prompt versions and reverts. Use when tuning how an agent behaves, testing a prompt safely, or restoring an earlier prompt.
---

# Manage AWX agent prompts

Prompts are versioned. Prefer reading the current prompt and its versions before changing anything.

## Tools

| Tool | Purpose |
| --- | --- |
| `get_agent_by_channel` | Live agent configuration and prompt for a channel |
| `get_agent_prompt` | Current live prompt for an agent |
| `update_agent_prompt` | Update the live prompt |
| `list_agent_prompt_versions` | History of prompt versions |
| `revert_agent_prompt` | Restore a previous version |
| `get_sandbox_prompt` | Prompt used by the sandbox agent |
| `update_sandbox_prompt` | Update the sandbox prompt |
| `revert_sandbox_prompt` | Restore a sandbox version |
| `get_foundation_prompt` | Organization foundation prompt |
| `update_foundation_prompt` | Update the foundation prompt |

## Workflow

1. Inspect: `get_agent_by_channel` or `get_agent_prompt`.
2. For risky edits, test in sandbox first: `get_sandbox_prompt`, `update_sandbox_prompt`, run the `chat-with-awx` skill against the sandbox if available, then promote the wording with `update_agent_prompt`.
3. To undo: `list_agent_prompt_versions`, pick the version, then `revert_agent_prompt` or `revert_sandbox_prompt`.

## Rules

- Never overwrite a prompt without reading it first.
- The foundation prompt affects every agent in the organization. Confirm with the user before `update_foundation_prompt`.
- Reverts are versioned too; list versions again after a revert.
- Keep prompt edits scoped to what the user asked. Do not silently rewrite unrelated instructions.
