---
name: era
description: How to get onto Era and work in it from Codex - check the era MCP server is connected (and tell the user exactly what to do when it is not), provision a synthetic company (`create_era_company`), reach its systems over REST or as custom MCP servers, and investigate across them. Use when a task needs a realistic company's Salesforce, Zendesk, Slack, Jira, Gong or Drive data, or when a call to the era MCP server fails with 401.
---

# Era: a synthetic company's internal systems, opened to your agent

Era provisions a synthetic company and hands you the systems it runs on -
Salesforce, HubSpot, Zendesk, Jira/Confluence, Gong, Slack, Google Drive and the
file stores - each as its own MCP server and REST API, in the vendor's own
schema, query language and auth shape. Not a dataset to load: the company's
stack, queried the way you would query the real products. Every environment is
100% synthetic - no real records, no real people - and the data plane is
read-only, so the company does not change under the agent working in it.

## Get in

Era's management tools live in the Eon MCP at https://mcp.eon.io/era, as
`{"type":"http","url":"https://mcp.eon.io/era"}`. Sign-in is Eon OAuth in the MCP client, so installing the plugin is not
enough, and a session cannot do the sign-in itself. To connect it, run `codex mcp login era` and sign in with Eon in the browser.

Start by calling `list_era_companies`. If it answers, you are in. If it fails with
`401 Unauthorized`, the connection was never made or has expired: reconnect the same
way and retry once.

Provisioning is a flow: `create_era_company`, poll `get_era_company` until the build is
complete, then `create_era_company_token`. The token is a *tenant* token and opens the
systems directly: if the user hands you one together with the `*_BASE_URL` / `*_MCP_URL`
lines that `era env` wrote, skip the management server and go to "Reach the systems".

The Era tools on this server:

- `list_era_companies` / `get_era_company` - the companies the account holds and one in full.
- `get_era_catalog` / `estimate_era_company` - the industries, sizes and systems a company can be built from, and what a size costs.
- `create_era_company` - starts a build. It is asynchronous: it answers 202 with the company id,
  so poll `get_era_company` until its build is complete.
- `create_era_company_token` - once the build is complete, mints the tenant token. The token carries
  every system's MCP `url`, the `name` to register it under (`<tenant>-<system>`) and the `headers` that
  product reads. Pass `connectors` (a list of system names) to mint a token for only those systems;
  without it the token opens every system. `add_era_company_connectors` adds systems;
  `delete_era_company` removes the company.
- `get_era_company_usage`, `get_era_account_usage` - what a company and the whole account have consumed.
- `list_era_company_collections` / `read_era_company_collection` - read a system's data through this server.

## Reach the systems

### Through the Eon MCP, no setup

`list_era_company_collections` lists a system's read-only tools with their
arguments and `read_era_company_collection` calls one. Everything goes through the
already-connected `era` server: there is no custom MCP server or token handling,
and a tool that writes is never listed.

With the token and URLs `create_era_company_token` returns, two more doors open:

- **HTTP.** Each system answers plain REST at its base URL with the same token
  in the vendor's own auth shape. This is the door to use from a session: curl
  or a script, no configuration step.
- **MCP.** Add a system as a custom MCP server - `era mcp
  <tenant> --client codex` prints the `codex mcp add` line plus the header table
  Codex reads from `~/.codex/config.toml` - with the `url` and `headers` the tool
  returned. Keep the `<tenant>-<system>` name it prints - one account holds
  several companies, and a bare `slack` answers from whichever was registered
  last.

## Work in it

- Don't survey the estate before working it. The tools are named for the vendor's
  own operations (`run_soql_query`, `slack_search_public`, `search_tickets`,
  `search_files`), so pick from the ones your client already lists and read the
  rest when a call needs them - listing every tool on every server first is
  minutes of silence that answers nothing. Call `tools/list` for a server when
  you are code rather than a client, or when nothing in the list looks right.
- Open with one scoped search, not a whole-company survey: the largest open
  opportunities, the tickets touched this week, last month's calls. One page of
  rows tells you who the customers are, when "now" is in this company and what is
  in trouble - and it is on screen in seconds, before the join begins.
- Say what you are doing while you do it: name the server and tool before you
  call it, and give the finding from each system as you get it rather than after
  the whole investigation. Somebody is usually watching this run. That is
  progress, not preamble - the final answer still leads with the finding.
- Resolve the entity in one system first, then follow it outward: carry its name,
  domain and the emails of its people into the next system, and search a time
  window rather than an id. Expect each system to call it something else.
- Build the timeline before concluding. Put what every system returned on one
  axis by timestamp, and read the order: what came first, what it turned into,
  where the story stops. A conclusion that rests on one system's records is
  usually the wrong one here.
- Answer with `system:id` attribution - a Salesforce id, a Slack channel and ts, a
  Zendesk ticket number. If a system returned nothing, say so rather than
  inferring it from another.
- Answer the question that was asked, then stop. Lead with the finding, put the
  evidence under it, and leave out what was not asked for: no preamble, no
  restatement of the question, no summary of the work, no extra sections. Report
  the part of the investigation the question needs, not everything it turned up.
- Writes are refused (`403 writes_disabled`), so an evaluation scores every run
  against the same company. Advancing an environment a quarter regenerates it
  from its recipe; ids and anything a client wrote are the recipe's again.
- The same systems answer plain HTTP at `_BASE_URL` with the same token, in each
  vendor's own auth shape, when the agent is code rather than a client.


The CLI path (`era init`, `era new`, `era mcp <tenant>`) does the
same from your own terminal. Run `era init` on the machine where you can open
the browser.

Machine-readable facts and limits are at
https://console.era.eon.io/llms.txt; the reference is
https://console.era.eon.io/docs.html.
