---
name: design-openui
description: Manage AWX OpenUI widgets for web bots, including the catalog, a bot's pack, components, root CSS, and sync. Use when the user wants a custom widget component, a themed pack, or widget CSS changes.
---

# Design AWX OpenUI widgets

OpenUI components live in the organization catalog. A bot's pack selects which components that bot renders. After changing a pack or component, sync it to the live agent prompt.

## Tools

| Tool | Purpose |
| --- | --- |
| `list_openui_catalog` | Catalog components |
| `list_openui_catalog_groups` | Catalog groups |
| `get_bot_openui_pack` | A bot's current pack |
| `list_bot_openui_components` | Components in a bot's pack |
| `upsert_openui_component` | Create or update a catalog component |
| `update_bot_openui_component` | Update a component in a bot's pack |
| `delete_openui_component` | Delete a catalog component |
| `delete_bot_openui_component` | Remove a component from a bot's pack |
| `update_bot_openui_pack` | Change which components a bot uses |
| `update_bot_openui_root_css` | Set the root CSS for a bot or org default |
| `sync_bot_openui_pack` | Push the pack to the live agent prompt |

## Workflow

1. Inspect: `list_openui_catalog`, `list_openui_catalog_groups`, `get_bot_openui_pack`, `list_bot_openui_components`.
2. Create or edit the component: `upsert_openui_component` (catalog) or `update_bot_openui_component` (bot pack).
3. Attach it: `update_bot_openui_pack`.
4. Style: `update_bot_openui_root_css`.
5. Publish: `sync_bot_openui_pack`.

## Rules

- Always `sync_bot_openui_pack` after pack, component, or CSS changes, otherwise the live widget still uses the old pack.
- `delete_openui_component` affects every bot using it. Confirm first.
- `delete_bot_openui_component` only detaches it from one bot.
- Read the pack before editing so you do not drop components the user still wants.
- Keep component markup and CSS consistent with the existing catalog style.
