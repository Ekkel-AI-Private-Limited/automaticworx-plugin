# AutomatiCworX plugin documentation

The AutomatiCworX plugin connects Claude to the AWX MCP server so Claude can manage your organization's AWX agents, flows, OpenUI widgets, and conversations.

## What you can do

| Skill | What it covers |
| --- | --- |
| `manage-bots` | Web bots, widget settings, media, embed snippets |
| `manage-prompts` | Live, sandbox, and foundation prompts, versions, reverts |
| `build-flows` | Conversation flows, cards, activation, AI sync |
| `design-openui` | OpenUI catalog, bot packs, components, CSS, sync |
| `chat-with-awx` | Chat with AWX AI, list threads, read messages |

## Requirements

- An AWX account and organization.
- Claude, Claude Code, or Cowork with plugin and MCP support.
- Network access to `https://app.automaticworx.com`.

## Install

In Claude Code, from this repository:

```bash
claude --plugin-dir ./automaticworx-plugin
```

Or from a marketplace:

```bash
claude plugin marketplace add Ekkel-AI-Private-Limited/automaticworx-plugin
claude plugin install automaticworx@automaticworx
```

In Claude on the web or Cowork, install the plugin from the directory or upload the zip, then connect the bundled AWX connector.

## Authentication

The MCP server is `https://app.automaticworx.com/api/v1/mcp`. The first tool call opens AWX OAuth consent. Sign in, choose the organization, and approve. Every tool runs with that organization's scope; the organization is never taken from tool input.

To switch organizations, revoke the connector in Claude and connect again.

## Tool reference

### manage-bots

`list_bots`, `get_bot`, `create_bot`, `update_bot`, `delete_bot`, `get_bot_embed_snippet`, `import_media_from_url`, `create_media_upload`

### manage-prompts

`get_agent_by_channel`, `get_agent_prompt`, `update_agent_prompt`, `list_agent_prompt_versions`, `revert_agent_prompt`, `get_sandbox_prompt`, `update_sandbox_prompt`, `revert_sandbox_prompt`, `get_foundation_prompt`, `update_foundation_prompt`

### build-flows

`list_flows`, `get_flow_catalog`, `create_flow`, `update_flow`, `delete_flow`, `activate_flow`, `duplicate_flow`, `get_flow_ai_sync`, `merge_system_flow`, `list_cards`, `get_cards_map`, `save_card`, `move_card`, `delete_card`

### design-openui

`list_openui_catalog`, `list_openui_catalog_groups`, `get_bot_openui_pack`, `list_bot_openui_components`, `upsert_openui_component`, `update_bot_openui_component`, `delete_openui_component`, `delete_bot_openui_component`, `update_bot_openui_pack`, `update_bot_openui_root_css`, `sync_bot_openui_pack`

### chat-with-awx

`chat_with_awx_ai`, `list_threads`, `get_thread_messages`

## Safety

Tools that delete or overwrite data ask for confirmation in the skill instructions. The MCP server enforces organization scoping on every call.

## Troubleshooting

- **401 or repeated consent**: revoke the connector in Claude, then reconnect and approve again.
- **Thread not found**: the thread belongs to another organization or was deleted.
- **Chat timeout**: `chat_with_awx_ai` waits up to 300 seconds for AWX AI. Retry with a shorter prompt or continue the thread later.
- **Empty reply**: the AI returned no content. Retry, or check the agent prompt with `manage-prompts`.

## Support

ahsan@ekkel.ai
