# agent-cloud-setup

Sets up a coding-agent cloud environment (Claude Code on the web, and other Ubuntu-based cloud agents) for Boundless work: the tools, the coding agents, and AWS access with no browser login. It is public on purpose. There are no credentials in it. Each person supplies their own through their cloud environment's variables.

## What it installs

| Tool | Notes |
|---|---|
| jq, GitHub CLI | Normally already in the image; installed if missing |
| uv 0.11.19 + Python 3.10.20, graphify | Versions pinned by bng-platform's MCP servers |
| AWS CLI v2, sops 3.13.3, pnpm 10.34.2 | |
| OpenCode, Codex, Pi, Hermes Agent | OpenCode, Pi and Hermes default to DeepSeek V4.1 Flash on Fireworks |

## Set it up (about 5 minutes, once)

**1. In your cloud environment's setup script, put this one line:**

```bash
curl -fsSL https://raw.githubusercontent.com/boundlessdigital/agent-cloud-setup/main/setup.sh | bash
```

**No permission prompts (optional, personal environments only).** Cloud sessions don't offer bypass-permissions mode. The closest equivalent is this line instead:

```bash
curl -fsSL https://raw.githubusercontent.com/boundlessdigital/agent-cloud-setup/main/setup.sh | bash -s -- --no-permission-prompts
```

It starts Claude Code in **Accept edits** mode with every tool pre-approved (built-in tools by allow rules, MCP tools by a hook, because Claude Code has no single allow rule for all MCP servers), so nothing prompts and the auto-mode safety filter doesn't run. Keep the session's mode dropdown on **Accept edits**: in **Auto**, Claude Code ignores broad approvals and the filter comes back. Production AWS writes still need an MFA code.

On Claude Code on the web: claude.ai/code → the environment's gear icon → **Setup script**. The result is cached for about a week. To pick up a newer version sooner, edit the setup script (adding a comment is enough).

**2. In the environment's variables, add your own values:**

| Variable | Required | What it is |
|---|---|---|
| `CLOUD_AWS_ACCESS_KEY_ID`, `CLOUD_AWS_SECRET_ACCESS_KEY` | For AWS | Your cloud IAM user's access key. Not the standard `AWS_*` names on purpose. |
| `CLOUD_AWS_PROFILES` | For AWS | Your profiles, comma-separated `name:account_id:role:region` |
| `AWS_PROFILE`, `AWS_REGION` | For AWS | The profile and region commands use by default |
| `CLOUD_AWS_PROFILES_<SUFFIX>`, `CLOUD_AWS_WRITE_TARGETS_<SUFFIX>` | No | Extra groups in the same formats, e.g. `CLOUD_AWS_PROFILES_LEGACY`. They are joined to the base lists, so a new group of accounts doesn't mean editing the existing line. |
| `CLOUD_AWS_MFA_SERIAL`, `CLOUD_AWS_WRITE_TARGETS` | For production write | Your MFA device ARN, and comma-separated `target:account_id:profile:region` |
| `NODE_AUTH_TOKEN` | Yes | GitHub token with `read:packages` (and `write:packages` to publish) |
| `FIREWORKS_API_KEY` | Yes | Model key for OpenCode, Pi and Hermes |
| `CEREBRAS_API_KEY` | No | Optional second model provider |

Ask Sidney for your IAM user, profile list and MFA setup.

**3. AWS profiles load by themselves.** A setup script can't see your variables, so `setup.sh` installs `cloud-session-start`, which writes your profiles once per machine start-up. It runs from every shell start-up, and from wrappers around `aws` and `sops`. This works in any repository and for any agent, with nothing to remember. To run it by hand: `cloud-session-start`.

**4. Check everything:**

```bash
cloud-doctor --agents
```

## MCP servers in every session

Setup registers these at user scope, so they're there in every repository. A repository's own `.mcp.json` entry with the same name takes precedence.

| Server | Needs variable |
|---|---|
| `meraki-docs` (Meraki API documentation) | `MERAKI_DOCS_MCP_TOKEN` |
| `aws-compliance-rules` (AWS compliance rules) | `AWS_COMPLIANCE_RULES_MCP_TOKEN` |
| `awslabs.aws-documentation-mcp-server` (AWS documentation, pinned 1.1.28) | none |

Tokens stay in the environment's variables; the config only holds `${VAR}` references.

Both servers are served by Boundless's internal app at `https://mcp.boundlessdigital.ai/<server id>/mcp` (since
2026-11-29; before, they ran on Railway). Their tokens come from the internal app's MCP section and start with `mcp_`;
one token can cover both servers. An environment with limited network access must allow `mcp.boundlessdigital.ai`.

**If your environment already has these variables:** setup and `cloud-update` keep their values, and tokens of the
earlier Railway servers are refused at the new address. Get a token from the internal app's MCP section, put it in both
`MERAKI_DOCS_MCP_TOKEN` and `AWS_COMPLIANCE_RULES_MCP_TOKEN` in the environment's settings. The server addresses are
written only when `setup.sh` runs, and its result is cached for about a week, so also edit the environment's setup
script (adding a comment is enough) to make new sessions rebuild with the new addresses. Then start a new session. In a
session that is already running, `cloud-update` rewrites the addresses, but the new token values reach only new sessions.

## Day to day

| Task | How |
|---|---|
| Open production write for one hour | `cloud-production-write <6-digit code> [target]` |
| Log Codex in | `codex login --device-auth`, then approve on your phone. Needed per session. |
| Update the current session to the latest setup | `cloud-update`, or tell the agent "update the cloud environment". Every agent's start-up instructions (`~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.config/opencode/AGENTS.md`) list these commands. New sessions keep the cached build until the setup script is edited. |
| Use it without a default environment | Run the setup line above inside any cloud session, then `cloud-session-start` |

## Security notes

- The scripts never print a secret. `session-start.sh` removes the key and every profile it wrote if the key variables disappear.
- Environment variables are readable by anything running in the session. Keep the environment personal, and use the narrowest tokens you can.
- The long-lived AWS key can only assume roles. Production write additionally needs an MFA code at most five minutes old, and lasts one hour.
