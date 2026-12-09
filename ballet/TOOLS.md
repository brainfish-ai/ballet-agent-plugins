# Ballet MCP tools

This is the full list of tools on the Ballet MCP server at `https://api.ballet.dev/mcp`, grouped by what they can change. Ballet is workflow automation for ops teams, built by the Brainfish team.

- **Read** tools only retrieve information. They don't change data, account state or permissions.
- **Write** tools create or change things in your Ballet workspace, such as a playbook's working copy, a data table record or a report.
- **Sensitive write** tools can have consequences outside the workspace or can't be undone. They run live automations, execute code, make a change go live, store credentials, open outbound connections, or permanently delete something. Clients should ask the user for approval every time they call one.

Any tool that both reads and writes is listed as a write.

## Setup and authentication

- Transport: Streamable HTTP at `https://api.ballet.dev/mcp`.
- Sign-in: OAuth 2.1 with PKCE (S256). Clients can register themselves through dynamic client registration at `https://api.ballet.dev/oauth/register`. Discovery is at `https://api.ballet.dev/.well-known/oauth-protected-resource`. There are no API keys.
- Scopes:
  - `mcp:read` gives read-only access.
  - `mcp:tools` gives full tool access, including writes and sensitive writes.
- Account: you need a Ballet account. New accounts get a 14-day free trial with no card, then a paid plan. Playbook runs use credits. See https://ballet.dev/pricing/.

## Drafts and publishing

Playbooks and triggers have a working copy and a live version. Edits only change the working copy. Nothing that runs changes until `publish_playbook` or `publish_trigger` is called. New triggers start unpublished, so nothing runs until they are published.

## Read

| Tool | What it does |
|---|---|
| `get_agent` | Get an agent's instructions, model, tools and skills. |
| `get_builder_guide` | Return a Ballet authoring guide in markdown, for example for automations, agents, tools or reports. |
| `get_data_table` | Get a data table and its typed field schema. |
| `get_data_table_record` | Get one data table record by key, including its version. |
| `get_mcp_server` | Get an outbound MCP server's configuration and live connection status. |
| `get_panel_data` | Get a saved report panel's data for a date range. |
| `get_playbook` | Get an automation's steps and configuration. |
| `get_report` | Get a workspace report's definition. |
| `get_run` | Get the status and result of an automation run. |
| `get_run_steps` | Get the result of each step of an automation run. |
| `get_skill` | Get a skill's full instructions. |
| `get_tool` | Get a custom HTTP tool's definition, with secrets masked. |
| `get_trigger` | Get a trigger's working copy, schedule, last check and the automations that use it. |
| `get_workspace_daily_trends` | Get daily workspace activity over a date range, such as run volume and outcomes. |
| `get_workspace_health` | Get the workspace's adoption health score and trailing 30-day signals. |
| `get_workspace_roi` | Get the estimated time and labor value that automation runs saved over a date range. |
| `list_agents` | List the AI agents in the workspace. |
| `list_builder_guides` | List the authoring guides available to the workspace. |
| `list_collections` | List the collections (groups of automations) in the workspace. |
| `list_data_table_records` | List or query records in a data table, with filter, sort, search and paging. |
| `list_data_tables` | List the workspace's data tables and their fields. |
| `list_integrations` | List the native integrations registered for the workspace and their operations. |
| `list_mcp_servers` | List the outbound MCP servers connected to the workspace and their status. |
| `list_mcp_tools` | List the tools available from a connected outbound MCP server. |
| `list_models` | List the models available to the workspace. |
| `list_panel_types` | List the panel types a report can contain, with their schemas. |
| `list_playbooks` | List the automations in the workspace, optionally filtered by collection. |
| `list_report_versions` | List a report's saved versions, newest first. |
| `list_reports` | List the workspace's reports. |
| `list_runs` | List recent automation runs, optionally for one automation. |
| `list_secrets` | List secret names and descriptions. Secret values are never returned. |
| `list_skills` | List the built-in and custom skills available to agents. |
| `list_tools` | List the custom HTTP tools in the workspace, with secrets masked. |
| `list_triggers` | List the workspace's triggers and the app and change each one watches. |
| `preview_panel` | Run a draft report panel query against workspace data without saving it. |
| `try_playbook_filter` | Try filter code on a trigger's recent records and report how many would match. |
| `verify_playbook` | Check an automation's dataflow and configuration without running it. |

## Write

| Tool | What it does |
|---|---|
| `add_panel` | Add one panel to a report and save a new report version. |
| `add_panels` | Add several panels to a report in one new version. |
| `connect_playbook_to_trigger` | Connect an automation to a trigger on the automation's working copy. It takes effect when the automation is published. |
| `create_agent` | Create an AI agent in the workspace. |
| `create_collection` | Create a collection to group automations. |
| `create_data_table` | Create a data table with a typed schema. |
| `create_data_table_record` | Add a record to a data table. |
| `create_playbook` | Create a multi-step automation. It isn't live until it is published. |
| `create_report` | Create a workspace report. |
| `create_skill` | Create a custom skill that agents can use. |
| `create_tool` | Create a custom HTTP tool for an API that isn't a native integration. |
| `create_trigger` | Create a trigger. It starts unpublished, so nothing runs. |
| `disconnect_playbook_from_trigger` | Disconnect an automation from a trigger on the automation's working copy. It takes effect when the automation is published. |
| `move_panels` | Rearrange panels on a report. |
| `pause_trigger` | Pause a trigger so it stops checking for new items. |
| `remove_panel` | Remove a panel from a report. The report's earlier versions are kept. |
| `rename_data_table_field` | Rename a field on a data table and on every record. |
| `request_playbook_setup` | Create a setup request for the secrets and connections an automation still needs, without collecting secret values in chat. |
| `restore_report_version` | Roll a report back to an earlier version, saved as a new version. |
| `set_trigger_schedule` | Change how often a trigger's working copy checks for changes. |
| `test_trigger` | Test a trigger's working copy on recent records and record the result. A passing test is required before publishing. |
| `update_agent` | Update an agent's instructions, model, tools or skills. |
| `update_data_table` | Rename a data table, add fields or change field order and descriptions. |
| `update_data_table_record` | Update fields on a data table record, with a version check. |
| `update_panel` | Replace one panel on a report. |
| `update_playbook` | Update an automation's working copy. |
| `update_report` | Update a report's title, default range, controls or panels. |
| `update_skill` | Update a custom skill. |
| `update_tool` | Update a custom HTTP tool. |
| `update_trigger` | Update a trigger's working copy. |
| `upsert_data_table_record` | Create a data table record or fully replace an existing one. |

## Sensitive write

| Tool | What it does |
|---|---|
| `run_playbook` | Run a live automation. Depending on its steps, a run can send messages or change data in connected apps, and it uses credits. |
| `run_scratch_code` | Run JavaScript or TypeScript in the workspace sandbox. The code can call external services. |
| `publish_playbook` | Make an automation's working copy its live version. Webhooks, schedules and runs then use it. |
| `publish_trigger` | Make a trigger live, so it checks its app on schedule and starts the automations that use it. |
| `resume_trigger` | Resume a paused trigger, so automatic runs start again. |
| `create_secret` | Store a new workspace credential. The value is never returned. |
| `update_secret` | Replace a stored workspace credential. |
| `create_mcp_server` | Add an outbound MCP server connection and connect to it. |
| `connect_mcp_server` | Connect or reconnect to an outbound MCP server. |
| `update_mcp_server` | Change an outbound MCP server's URL, transport, headers or name, then reconnect. |
| `delete_agent` | Permanently delete an agent. |
| `delete_data_table` | Permanently delete a data table and all its records. |
| `delete_data_table_field` | Delete a field from a data table and from every record. |
| `delete_data_table_record` | Permanently delete a data table record. |
| `delete_mcp_server` | Remove an outbound MCP server connection. |
| `delete_playbook` | Permanently delete an automation, including its schedules and runs. |
| `delete_report` | Permanently delete a report. |
| `delete_skill` | Permanently delete a custom skill. |
| `delete_tool` | Permanently delete a custom HTTP tool. |

## Errors and limits

Tools return an error message when a request can't be completed. For example, a record key already exists, a record version is out of date, a delete is refused because something still uses the item, or a trigger can't be published before it has been tested. Playbook runs stop when the workspace runs out of credits.

## Support

- Docs: https://ballet.dev/docs
- Terms of service: https://ballet.dev/terms/
- Privacy policy: https://www.brainfishai.com/privacy-policy
- Trust center: https://trust.brainfi.sh
