# Zentrik plugin for Claude Code

Connects Claude to the product context your team keeps in [Zentrik](https://zentrik.ai): customer signals, insights, ideas, opportunities, initiatives, Studies, accounts, OKRs, product context, personas, and feature maps.

The plugin bundles the production Zentrik remote MCP connector with four workflow skills.

## Install

```bash
claude plugin marketplace add Zentrik-AI/claude-plugins
```

```bash
claude plugin install zentrik@zentrik
```

Run `/reload-plugins` to activate it in a running session.

## Start here

Once the connector is authenticated, ask Claude about whatever you are already working on:

> What does our workspace know about the thing I'm building?

You get back the initiative behind the work, what customers actually said, and the questions still open, each with the Zentrik record ID so you can check it.

## Skills

| Skill | What it does |
|---|---|
| `/zentrik:brief-product-work` | Finds the customer reports behind a change, checks later corrections and links claims to their sources. Works for read-only roles. |
| `/zentrik:set-up-product-workspace` | Inventories the connected workspace, asks for the smallest missing set of first-party sources, routes each one to the correct Zentrik surface, applies only approved changes, and returns a setup receipt with tool-returned IDs and remaining gaps. |
| `/zentrik:import-product-evidence` | Imports supplied calls, tickets, reviews, feedback, or research as evidence, one coherent source per call, with a preview and approval step for batches or ambiguous metadata. Asked for the ideas in a call, it leaves drafts only you can see, each with the customer's own words. |
| `/zentrik:manage-product-study` | Plans one private Study from an Idea or Initiative, refines its activities safely, reviews aggregate response coverage, and generates evidence-grounded draft findings for human review. |

Claude can also invoke these skills when the task matches. A request to import one clearly identified source or make a specific draft edit can authorize that change. Review batches and proposed merges before they run.

## Authentication

The bundled connector points at `https://zentrik.ai/mcp`. Claude opens Zentrik OAuth when authentication is required.

During consent you choose one Zentrik workspace. Access stays bounded by that workspace, your Zentrik role, and the granted OAuth scopes. Read-only use works for Viewer roles; creating, updating, or importing records requires a write-capable role such as Editor, Admin, or Owner.

The plugin contains no credentials and no local executable code. If you already have a Claude connection to the same endpoint, the client may reuse it.

## Requirements

A Zentrik account and membership in at least one Zentrik workspace. No API key.

Briefing is worth most against a workspace that already holds product context or Discovery data. An empty workspace connects fine and Claude will tell you plainly that there is nothing to retrieve rather than filling the gap with generic advice; `set-up-product-workspace` exists for exactly that case.

## Documentation and support

- Setup guide: https://zentrik.ai/docs/integrations/mcp-claude
- MCP reference: https://zentrik.ai/docs/integrations/mcp
- Support: support@zentrik.ai

## License

Apache-2.0.
