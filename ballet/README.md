# Ballet plugin

Build and run [Ballet](https://ballet.dev) playbooks, agents and data tables from your coding agent. Ballet is workflow automation for ops teams, built by the Brainfish team. Playbooks give the same result every run, a person approves the steps that matter, and every step is on record.

## What's included

- **MCP server** `ballet`: remote Streamable HTTP server at `https://api.ballet.dev/mcp`.
- **Tools reference**: [TOOLS.md](./TOOLS.md) lists every MCP tool, grouped by read, write and sensitive write, with the OAuth scopes (`mcp:read` for read-only, `mcp:tools` for full access).
- **Skills**: `ballet` (start here), `playbooks`, `agents`, `data-tables`, `integrations-and-tools`, `triggers`, `debug-runs`.

## Install

Add the `brainfish-ai/ballet-agent-plugins` marketplace and install `ballet`, or install it from the Cursor Marketplace once listed.

## Configuration

No API keys or variables to set. On the first Ballet tool call, a browser window opens for OAuth 2.1 + PKCE sign-in. Approve access, then retry the tool call.

## Account and pricing

Using the MCP server needs a Ballet account. New accounts get a free 14-day trial with no card. The plugin itself is free and MIT licensed. See https://ballet.dev/pricing/.

## Example prompts

- Build a playbook that compiles a weekly pipeline summary and posts it to Slack every Monday.
- Triage new support tickets: classify urgency, draft a reply from our docs, and assign an owner.
- Create an invoice approval flow that routes by amount and waits for finance approval.
- Why did my last playbook run fail? Debug it and suggest a fix.

## Legal

- Terms of service: https://ballet.dev/terms/
- Privacy policy: https://www.brainfishai.com/privacy-policy
- Trust center: https://trust.brainfi.sh

## License

MIT. See the repository [LICENSE](../LICENSE).
