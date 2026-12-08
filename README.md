# AutomatiCworX for Claude

Connect Claude to AutomatiCworX (AWX) through the AWX MCP server. The plugin adds skills for managing web bots, agent prompts, conversation flows, OpenUI widgets, and chat threads, plus a tool that lets Claude chat with AWX AI and use the reply in the rest of the conversation.

## Requirements

- An AutomatiCworX account with access to an organization.
- Claude, Claude Code, or Cowork with plugin and MCP support.
- Network access to `https://app.automaticworx.com`.

## Install

For local development, load the folder directly:

```bash
claude --plugin-dir ./automaticworx-plugin
```

From a marketplace:

```bash
claude plugin marketplace add Ekkel-AI-Private-Limited/automaticworx-plugin
claude plugin install automaticworx@automaticworx
```

In Claude on the web or Cowork, install the plugin from the directory once listed, or upload the plugin zip, then connect the bundled AWX connector.

## Authentication

The bundled MCP server connects to `https://app.automaticworx.com/api/v1/mcp`. The first tool call opens AWX OAuth consent: sign in, choose the organization, and approve. Every tool runs with that organization's scope. Revoke the connector in Claude to switch organizations.

## Documentation

- [Documentation](https://automaticworx.com/docs/claude-plugin)
- [Privacy policy](https://automaticworx.com/privacy-policy)

The bundled MCP server connects to `https://app.automaticworx.com/api/v1/mcp` and authenticates with OAuth the first time it is used. You pick the AWX organization during consent.

## Skills

- `manage-bots` - create, inspect, update, and remove web bots; import media; get embed snippets.
- `manage-prompts` - read and update live, sandbox, and foundation prompts; manage versions and reverts.
- `build-flows` - build and maintain conversation flows and cards.
- `design-openui` - manage the OpenUI catalog, a bot's pack, components, CSS, and sync.
- `chat-with-awx` - chat with AWX AI, list threads, and read thread messages.

## Data

Claude sends tool calls and the content you provide to AWX over HTTPS. AWX returns bot configuration, flows, widgets, prompts, and chat messages scoped to your organization. Nothing is sent to a third party beyond what the AWX service already uses to operate.

## Support

ahsan@ekkel.ai

## License

Proprietary. Copyright (c) 2026 Ekkel AI F.Z.E. The plugin may not be copied, forked, modified, or redistributed. See [LICENSE](LICENSE).
