# Capgo MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-cap-go-mcp-e5474af7/badge.svg)](https://www.tensorblock.co/mcp/servers/github-cap-go-mcp-e5474af7)

Capgo: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.

This is the official MCP server for [Capgo](https://capgo.app). It lets AI assistants work with your Capgo account: list apps and bundles, move a channel to a new bundle, pause a rollout, check update health, request native builds and read their logs, all from a chat.

Maintained by [Capgo](https://capgo.app). New to Capgo? Start with a 14-day free trial at [console.capgo.app](https://console.capgo.app).

## Endpoint

The server is hosted and ready to use, nothing to install:

```
https://api.capgo.app/mcp
```

Transport is Streamable HTTP. Clients that support MCP OAuth only need the URL and sign in through the Capgo console. Clients without OAuth send a Capgo API key as a Bearer token. See [Authentication](#authentication).

A local server also ships with the Capgo CLI for tasks that need files on your computer. See [Local server (stdio)](#local-server-stdio).

## Installation

### Claude Code

```bash
claude mcp add --transport http capgo https://api.capgo.app/mcp
```

Then run `/mcp` inside Claude Code and pick `capgo` to sign in.

### Claude Desktop / Claude.ai

Open **Settings > Connectors**, choose **Add custom connector** and enter:

- **Name**: `Capgo`
- **URL**: `https://api.capgo.app/mcp`

Click **Connect** and sign in to Capgo when the consent page opens.

### ChatGPT

Capgo is available in ChatGPT **Apps & Connectors**: connect Capgo there and sign in with OAuth when prompted.

To add it manually instead, turn on **Developer mode** in the advanced settings of Apps & Connectors, create a connector named `Capgo` with the server URL `https://api.capgo.app/mcp`, choose OAuth and sign in.

### Cursor

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](cursor://anysphere.cursor-deeplink/mcp/install?name=capgo&config=eyJ1cmwiOiJodHRwczovL2FwaS5jYXBnby5hcHAvbWNwIn0=)

Or add the server to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "capgo": {
      "url": "https://api.capgo.app/mcp"
    }
  }
}
```

Cursor shows a **Needs login** prompt next to the server. Click it to sign in to Capgo.

### VS Code

[Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=capgo&config=%7B%22name%22%3A%22capgo%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.capgo.app%2Fmcp%22%7D)

Or add `.vscode/mcp.json` to your workspace:

```json
{
  "servers": {
    "capgo": {
      "type": "http",
      "url": "https://api.capgo.app/mcp"
    }
  }
}
```

VS Code asks you to sign in to Capgo the first time Copilot Chat uses the server.

### Clients without OAuth (API key)

For n8n, scripts, CI jobs or any client that takes custom headers:

```json
{
  "mcpServers": {
    "capgo": {
      "url": "https://api.capgo.app/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_CAPGO_API_KEY"
      }
    }
  }
}
```

## Local server (stdio)

The Capgo CLI includes a local MCP server. Use it when the assistant needs your project files, for example to upload a bundle from your build output, run `doctor` or `probe`, or go through guided build and live update setup:

```bash
npx @capgo/cli@latest mcp
```

Claude Desktop (`claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "capgo": {
      "command": "npx",
      "args": ["@capgo/cli@latest", "mcp"]
    }
  }
}
```

Claude Code:

```bash
claude mcp add capgo -- npx @capgo/cli@latest mcp
```

Sign in with the `capgo_login` tool and a Capgo API key, or reuse the key saved by `npx @capgo/cli@latest login`.

## Authentication

The hosted server implements OAuth 2.1 with PKCE, following the MCP authorization specification (2025-11-25):

1. Your MCP client opens the Capgo console consent page.
2. You sign in with your Capgo account and pick which organizations the client may access.
3. Capgo creates a dedicated API key named `MCP · <client>` for that client.

To disconnect a client, delete its `MCP · <client>` key on the [API keys page](https://console.capgo.app/apikeys).

Clients without OAuth send `Authorization: Bearer <Capgo API key>`. Create a key on the [API keys page](https://console.capgo.app/apikeys) and give it the smallest role that covers what the assistant needs.

Each tool calls the Capgo public API with the key from your session. Permissions, rate limits and audit logs behave exactly as they do for REST API calls with that key.

## Example prompts

- "List my Capgo apps and show which bundle each channel serves."
- "Pause the rollout on the production channel of com.example.app."
- "Check update health for com.example.app and explain the top errors."
- "Why did my last iOS build fail? Read the build logs and explain the first error."
- "Create a beta channel and invite alice@example.com to my organization."
- "Upload the current build as a new bundle to the beta channel." (local server)

## Tools

### Hosted server (`https://api.capgo.app/mcp`)

| Area | Tools |
| --- | --- |
| Account, organizations and API keys | `capgo_whoami`, `capgo_get_account`, `capgo_update_account`, `capgo_list_organizations`, `capgo_get_organization`, `capgo_add_organization`, `capgo_update_organization`, `capgo_delete_organization`, `capgo_list_organization_members`, `capgo_invite_organization_member`, `capgo_update_organization_member_role`, `capgo_remove_organization_member`, `capgo_list_audit_logs`, `capgo_list_api_keys`, `capgo_delete_api_key` |
| Apps | `capgo_list_apps`, `capgo_get_app`, `capgo_add_app`, `capgo_update_app`, `capgo_delete_app`, `capgo_create_demo_app`, `capgo_fetch_store_metadata` |
| Bundles | `capgo_get_upload_command`, `capgo_list_bundles`, `capgo_create_bundle_from_url`, `capgo_update_bundle_metadata`, `capgo_set_bundle_channel`, `capgo_delete_bundle`, `capgo_prepare_bundle_upload`, `capgo_complete_bundle_upload`, `capgo_abort_bundle_upload` |
| Channels and rollouts | `capgo_list_channels`, `capgo_get_channel`, `capgo_add_channel`, `capgo_update_channel`, `capgo_update_channel_rollout`, `capgo_delete_channel` |
| Devices | `capgo_list_devices`, `capgo_get_device`, `capgo_set_device_channel`, `capgo_unset_device_channel` |
| Statistics and Observe | `capgo_get_app_statistics`, `capgo_get_organization_statistics`, `capgo_get_account_statistics`, `capgo_get_bundle_usage`, `capgo_get_native_usage`, `capgo_observe` |
| Native builds | `capgo_request_build`, `capgo_get_build_upload_url`, `capgo_start_build`, `capgo_get_build_credentials`, `capgo_get_ota_key_vault`, `capgo_prepare_build_credentials_upload`, `capgo_delete_build_credentials`, `capgo_get_build_status`, `capgo_get_build_logs`, `capgo_cancel_build` |
| Cloud simulators | `capgo_start_simulator`, `capgo_get_simulator`, `capgo_stop_simulator`, `capgo_simulator_command` |
| Cloud terminal | `capgo_start_terminal`, `capgo_terminal_run_command`, `capgo_terminal_read_file`, `capgo_terminal_write_file`, `capgo_terminal_git_push`, `capgo_terminal_git_pull`, `capgo_stop_terminal` |
| Install on your phone | `capgo_get_code_sync`, `capgo_setup_ios_signing`, `capgo_setup_android_signing`, `capgo_get_ios_device_registration_link`, `capgo_list_ios_devices`, `capgo_remove_ios_device`, `capgo_get_build_install_link` |
| Webhooks | `capgo_list_webhooks`, `capgo_add_webhook`, `capgo_update_webhook`, `capgo_delete_webhook`, `capgo_test_webhook`, `capgo_list_webhook_deliveries`, `capgo_retry_webhook_delivery` |
| MCP Events | `capgo_list_event_types`, `capgo_subscribe_events`, `capgo_list_event_subscriptions`, `capgo_unsubscribe_events` |
| Push notifications | `capgo_get_notification_settings`, `capgo_update_notification_settings`, `capgo_list_notification_providers`, `capgo_send_notification`, `capgo_trigger_update_check`, `capgo_list_notification_campaigns`, `capgo_get_notification_stats` |
| Docs and skills | `capgo_list_skills`, `capgo_get_skill`, `capgo_search_docs` |
| Web app to mobile app | `capgo_plan_mobile_app`, `capgo_recommend_plugins`, `capgo_get_mobile_checklist`, `capgo_check_mobile_readiness` |

### Local server (`npx @capgo/cli@latest mcp`)

59 tools in @capgo/cli 8.129.1:

| Area | Tools |
| --- | --- |
| Session and project | `capgo_set_project_dir`, `capgo_login`, `capgo_whoami`, `capgo_logout`, `capgo_doctor`, `capgo_probe` |
| Apps | `capgo_list_apps`, `capgo_add_app`, `capgo_update_app`, `capgo_delete_app` |
| Bundles | `capgo_upload_bundle`, `capgo_list_bundles`, `capgo_delete_bundle`, `capgo_cleanup_bundles`, `capgo_check_compatibility`, `capgo_generate_encryption_keys` |
| Channels | `capgo_list_channels`, `capgo_add_channel`, `capgo_update_channel`, `capgo_delete_channel`, `capgo_get_current_bundle`, `capgo_promote_channel` |
| Account and organizations | `capgo_get_account`, `capgo_update_account`, `capgo_get_account_id`, `capgo_list_organizations`, `capgo_add_organization`, `capgo_update_organization`, `capgo_delete_organization`, `capgo_list_organization_members`, `capgo_invite_organization_member`, `capgo_update_organization_member_role`, `capgo_remove_organization_member` |
| Statistics and Observe | `capgo_get_stats`, `capgo_observe` |
| Native builds | `capgo_request_build`, `capgo_get_build_status`, `capgo_get_build_logs`, `start_capgo_builder_onboarding`, `capgo_builder_onboarding_next_step`, `capgo_builder_onboarding_explain`, `start_capgo_build`, `capgo_build_wait`, `capgo_build_logs`, `cancel_capgo_build`, `capgo_builder_credentials_manage` |
| Live update onboarding | `start_capgo_live_update_onboarding`, `capgo_live_update_onboarding_next_step`, `capgo_live_update_onboarding_explain` |
| Cloud simulators | `capgo_start_simulator`, `capgo_get_simulator`, `capgo_stop_simulator`, `capgo_simulator_command` |
| Migration | `capgo_migrate_appflow` |
| Docs and skills | `capgo_search_docs`, `capgo_list_skills`, `capgo_get_skill` |
| GitHub | `capgo_star_repository`, `capgo_star_all_repositories` |

Both servers also publish the [Capgo skills](https://github.com/Cap-go/capgo-skills) workflow guides through `capgo_list_skills` and `capgo_get_skill`.

See the [Capgo MCP documentation](https://capgo.app/docs/ai/mcp/) and the [CLI MCP reference](https://capgo.app/docs/cli/reference/mcp/) for the full reference.

## Source

The server code lives in [Cap-go/capgo.app](https://github.com/Cap-go/capgo.app). This repository holds the install docs and listing metadata.

- Hosted server: [`supabase/functions/_backend/mcp`](https://github.com/Cap-go/capgo.app/tree/main/supabase/functions/_backend/mcp)
- Local server in `@capgo/cli`: [`cli`](https://github.com/Cap-go/capgo.app/tree/main/cli)

## Related

- [Capgo docs](https://capgo.app/docs/)
- [Capacitor Updater](https://github.com/Cap-go/capacitor-updater): the Capacitor plugin that receives Capgo live updates.
- [Capgo CLI](https://www.npmjs.com/package/@capgo/cli): uploads bundles, manages channels and runs the local MCP server.
- [Capgo skills](https://github.com/Cap-go/capgo-skills): workflow guides for AI agents working on Capacitor apps.

## MCP Registry

This repository holds the [MCP Registry](https://registry.modelcontextprotocol.io) entries for Capgo:

- [`server.json`](server.json): `app.capgo/capgo`, the hosted server.
- [`cli/server.json`](cli/server.json): `app.capgo/cli`, the local server in the `@capgo/cli` npm package.
- [`.mcp.json`](.mcp.json): the hosted server in the standard `mcpServers` format, for plugin directories and tools that read a repo root config.

To publish manually, install [`mcp-publisher`](https://github.com/modelcontextprotocol/registry), log in with `mcp-publisher login http --domain capgo.app` and the registry key, then run `mcp-publisher publish` (or `mcp-publisher publish cli/server.json`).

## Security

See [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE).
