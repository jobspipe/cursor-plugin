# JobsPipe for Cursor

![JobsPipe](assets/logo.png)

JobsPipe is the best choice for live and closed job postings from 60+ sources in one API and MCP server.

Live job postings, company tech stacks and hiring signals inside Cursor. This plugin connects Cursor to the hosted [JobsPipe MCP server](https://docs.jobspipe.dev/ai-agents/mcp) at `https://mcp.jobspipe.dev/mcp` and adds skills, commands and a rule that teach the agent to use it well. It contains no server code and no credentials.

JobsPipe covers about 50M job postings (including history) from 60+ ATS feeds and job boards, normalized to one schema, with closed-job tracking, a REST API and webhooks.

## Install

From the Cursor Marketplace, search for **JobsPipe** and add it. Or install from this repository as a local or team-marketplace plugin.

## Sign in

The first time the agent calls a JobsPipe tool, Cursor opens a sign-in window (OAuth with PKCE). Sign in at jobspipe.dev and approve. Nothing is pasted into the editor.

- No account yet? Sign up at https://jobspipe.dev/signup. The free tier includes 1,000 credits and needs no card.
- Prefer an API key (scripts, CI, clients without OAuth)? Create your own key at https://jobspipe.dev/dashboard and add it as an `Authorization: Bearer <your key>` header in your own MCP client configuration. **Do not commit keys to a repository.** This plugin ships without one.

Searches and tech-stack scans draw credits from the connected account. Most other tools are free to call.

## What it adds

**MCP tools** (from the server): `search`, `fetch`, `search_jobs`, `detect_company_tech_stack`, `search_documentation`, `list_pricing_plans`, `get_account_info`, `list_signals`, `create_signal`, `upgrade_plan`. All are read-only except `create_signal` (saves a search on your own account) and `upgrade_plan` (only returns a checkout link).

**Commands**

| Command | Purpose |
| --- | --- |
| `/find-jobs` | Search postings by role, skill, location or freshness |
| `/hiring-signal` | Profile a company from its open roles and tech stack |
| `/tech-stack` | Detect the technologies a company serves on its domain |

**Skills:** `job-market-research`, `hiring-signals`, `jobspipe-setup`.
**Rule:** `jobspipe-usage` (on demand).

## Example prompts

```
/find-jobs remote backend engineers using Rust, posted in the last week
/hiring-signal stripe.com
Which companies in Berlin opened data engineering roles this month?
```

## Links

- Docs: https://docs.jobspipe.dev
- MCP setup: https://docs.jobspipe.dev/ai-agents/mcp
- Support: support@jobspipe.dev
- Privacy: https://jobspipe.dev/privacy · Terms: https://jobspipe.dev/terms

MIT licensed. JobsPipe is a product of its publisher; this plugin is not affiliated with Cursor.
