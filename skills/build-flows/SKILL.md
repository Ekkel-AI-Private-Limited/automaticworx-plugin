---
name: build-flows
description: Build and maintain AWX conversation flows and their cards. Use when the user wants a new flow, new or reordered cards, a flow activated, duplicated, deleted, or synced with AI.
---

# Build AWX flows

A flow is an ordered set of cards. Flows belong to a bot and to the organization in the MCP session.

## Tools

| Tool | Purpose |
| --- | --- |
| `list_flows` | Flows of a bot |
| `get_flow_catalog` | System flow catalog |
| `create_flow` | Create a flow |
| `update_flow` | Update flow metadata |
| `delete_flow` | Delete a flow |
| `activate_flow` | Make a flow current for its bot |
| `duplicate_flow` | Copy a flow |
| `get_flow_ai_sync` | AI sync payload for a flow |
| `merge_system_flow` | Merge a system flow into a bot flow |
| `list_cards` | Cards of a flow |
| `get_cards_map` | Card map for a flow |
| `save_card` | Create or update a card |
| `move_card` | Change a card's position |
| `delete_card` | Delete a card |

## Workflow

1. `list_flows` to find the flow, then `list_cards` or `get_cards_map` to see its current shape.
2. `create_flow` or `duplicate_flow` for a new flow.
3. `save_card` for each card, then `move_card` to order them.
4. `activate_flow` when the flow should be live.
5. `get_flow_ai_sync` when the AI-side representation must be refreshed.

## Rules

- Read the existing flow before changing it.
- `delete_flow` and `delete_card` are destructive. Confirm the exact flow or card with the user first.
- Activating a flow changes what the bot serves. Confirm before `activate_flow`.
- `merge_system_flow` can overwrite local changes. Inspect the catalog and the target flow first.
- Position changes: prefer `move_card` over recreating cards.
