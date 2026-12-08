---
name: manage-bots
description: Create and maintain AWX web bots and their widget settings. Use when the user wants a new bot, changes to branding, colors, greeting, site context, languages, embed code, or bot media.
---

# Manage AWX web bots

Bots are AWX agent configurations for the `web` channel. Every call runs inside the organization from the MCP session, so never ask for or pass an organization ID.

## Tools

| Tool | Purpose |
| --- | --- |
| `list_bots` | List the organization's active web bots |
| `get_bot` | Read one bot's full configuration |
| `create_bot` | Create a bot cloned from the default prompts |
| `update_bot` | Partial update of widget and branding fields |
| `delete_bot` | Delete a bot with its flows and cards |
| `get_bot_embed_snippet` | Return the `<script>` tag for a website |
| `import_media_from_url` | Fetch a public image URL into S3 and return its key |
| `create_media_upload` | Presigned upload for hosts that can send bytes |

## Setup order for a new bot

1. `create_bot` with the bot name.
2. `import_media_from_url` for the logo and backgrounds, or `create_media_upload` when the user has a local file.
3. `update_bot` with branding, colors, greeting, site context, languages, and the S3 keys from step 2.
4. Use the `design-openui` skill if the widget needs OpenUI components.
5. Use the `manage-prompts` skill to set the agent prompt.
6. `get_bot_embed_snippet` for the embed code.

## Rules

- Read before writing: call `get_bot` before `update_bot` when the request touches existing settings.
- `update_bot` is partial; send only changed fields.
- `delete_bot` is destructive. Confirm the bot name with the user first. The default bot cannot be deleted.
- Media keys come from `import_media_from_url` or `create_media_upload`. Do not invent S3 keys.
- If a tool returns "Bot not found", the ID is wrong or belongs to another organization. List bots again instead of retrying.
