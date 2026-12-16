# Clema MCP

<p align="center">
  <img src="assets/icon.png" width="120" alt="Clema" />
</p>

<p align="center">
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=ai.clema"><img src="https://img.shields.io/badge/MCP%20Registry-ai.clema%2Fmcp-EE8D46?style=for-the-badge" alt="Official MCP Registry: ai.clema/mcp" /></a>
  <a href="https://clema.ai/mcp"><img src="https://img.shields.io/badge/public%20data%20MCP-no%20sign--in-EE8D46?style=for-the-badge" alt="Public Datasource MCP: no sign-in" /></a>
  <a href="https://clema.ai/docs/mcp"><img src="https://img.shields.io/badge/docs-clema.ai-2C2C2C?style=for-the-badge" alt="Docs" /></a>
  <br/>
  <img src="https://img.shields.io/badge/transport-Streamable%20HTTP-555?style=flat-square" alt="Streamable HTTP" />
  <img src="https://img.shields.io/badge/servers-2-555?style=flat-square" alt="2 servers" />
  <img src="https://img.shields.io/badge/public%20datasets-10%20%2B%202%20synthetic-555?style=flat-square" alt="10 public datasets plus 2 synthetic demo sets" />
  <img src="https://img.shields.io/badge/public%20server-read--only-555?style=flat-square" alt="Public server is read-only" />
</p>

**Two hosted MCP servers for U.S. higher education data.** One is open to anyone with no sign-in and covers 10 public education and labor datasets, plus 2 synthetic demo datasets. The other connects to your Clema account and works your institutional research request queue.

| | [Public Datasource MCP](#public-datasource-mcp-no-sign-in) | [Clema app MCP](#clema-app-mcp) |
|---|---|---|
| URL | `https://public-datasource-mcp.clema.ai/mcp` | `https://mcp.clema.ai/mcp` |
| Sign-in | None | OAuth 2.1 (sign in to Clema in the browser) |
| Plan | None needed | Paid Clema plan (start on the Free plan and upgrade) |
| Tools | 5: `list_datasources`, `search_catalog`, `get_table_details`, `run_sql`, `ask` | 9: five for your account and data requests (tickets), four for IPEDS and College Scorecard |
| Datasets | 12: IPEDS, College Scorecard, Clery campus crime, EADA, PSEO, Pell, CDR, DAPIP, PPD, BLS OEWS, plus two synthetic demo sets | 2: IPEDS and College Scorecard |
| Writes anything? | No. Read-only `SELECT` only | Two tools create or update data requests |
| Best for | Anyone asking questions of public federal data: IR analysts, enrollment teams, counselors, journalists, researchers | IR and IE teams that run their request queue in Clema |

You can connect both at once. Every config in this repo gives them different names: `clema-public-data` and `clema`.

---

## Public Datasource MCP (no sign-in)

```
https://public-datasource-mcp.clema.ai/mcp
```

Paste that URL into any MCP client. No account, no API key, no OAuth prompt. Every query is read-only.

### Install

| Client | How |
|--------|-----|
| **Claude Code** | `claude mcp add --transport http clema-public-data https://public-datasource-mcp.clema.ai/mcp` |
| **Claude.ai / Claude Desktop** | Settings → Connectors → Add custom connector → `https://public-datasource-mcp.clema.ai/mcp` (no authentication) |
| **ChatGPT** | Settings → Connectors (developer mode) → Add → `https://public-datasource-mcp.clema.ai/mcp`, no authentication |
| **Codex** | `codex mcp add clema-public-data --url https://public-datasource-mcp.clema.ai/mcp` (no login step) |
| **Cursor** | Copy the `clema-public-data` entry from [`clients/cursor.json`](clients/cursor.json) into `.cursor/mcp.json` |
| **VS Code (Copilot)** | Copy the `clema-public-data` entry from [`clients/vscode.json`](clients/vscode.json) into `.vscode/mcp.json` |
| **Windsurf** | Copy the `clema-public-data` entry from [`clients/windsurf.json`](clients/windsurf.json) into `~/.codeium/windsurf/mcp_config.json` |
| **Gemini CLI** | `gemini mcp add --transport http clema-public-data https://public-datasource-mcp.clema.ai/mcp` |
| **Clients without remote HTTP** | [`clients/claude-desktop.json`](clients/claude-desktop.json) bridges through `mcp-remote` |

The Claude Code plugin (see [Install the app server](#install-the-app-server)) reads this repo's [`.mcp.json`](.mcp.json), which lists both servers.

### Tools

| Tool | What it does |
|------|--------------|
| `list_datasources` | The 12 datasets (10 public, 2 synthetic) and their ids. Call it first to pick a `datasource`. |
| `search_catalog` | Find tables and columns in one dataset by meaning (text search for the two synthetic sets). |
| `get_table_details` | Columns, joins and example queries for one table. |
| `run_sql` | One read-only `SELECT` or `WITH` statement. Writes and DDL are rejected; results are row-limited. |
| `ask` | A plain-English question in, SQL and rows out. |

### Datasets

| id | Dataset | What it holds | Notes |
|----|---------|---------------|-------|
| `ipeds` | IPEDS | NCES survey of every Title IV college: enrollment, completions, admissions, graduation rates, aid and net price, finance, staff. | Data years 2012 to 2025; the 2025 wave is partial and fall enrollment runs through 2024. [clema.ai/mcp/ipeds](https://clema.ai/mcp/ipeds) |
| `score_card` | College Scorecard | Department of Education outcomes: costs, net price, debt, repayment, completion and graduate earnings. | Institution file 1996 to 2025; field-of-study file 2014 to 2021. [clema.ai/mcp/college-scorecard](https://clema.ai/mcp/college-scorecard) |
| `campus_crime` | Campus Safety and Security (Clery Act) | Criminal offenses, arrests, disciplinary referrals, VAWA offenses, hate crimes and residence-hall fires by campus and location. | Offense counts populated 2010 to 2024. [clema.ai/mcp/campus-crime](https://clema.ai/mcp/campus-crime) |
| `eada` | Equity in Athletics (EADA) | Team participation, revenues, expenses and coaching by sport and gender. | AY 2002-03 to AY 2024-25. [clema.ai/mcp/eada](https://clema.ai/mcp/eada) |
| `pseo` | Post-Secondary Employment Outcomes | Census earnings percentiles and employment flows of graduates by institution, degree level and field of study. | Partner institutions in 32 states; graduation cohorts 2001 to 2019. [clema.ai/mcp/pseo](https://clema.ai/mcp/pseo) |
| `pell` | Pell Grants | Federal Student Aid grant and loan volume: recipients and dollars by institution and quarter. | Award years 1999-2000 to 2025-26. [clema.ai/mcp/pell-grants](https://clema.ai/mcp/pell-grants) |
| `cdr` | Cohort Default Rates | Federal student-loan default rates by institution and cohort year. | Three-year rates FY2009 to FY2022; two-year rates FY1992 to FY2011. [clema.ai/mcp/cohort-default-rates](https://clema.ai/mcp/cohort-default-rates) |
| `dapip` | Accredited Institutions (DAPIP) | Institutions and locations, accrediting agencies, and accreditation actions such as grants, renewals, probation and withdrawals. | Current snapshot, action history through 2026-02-11. [clema.ai/mcp/dapip](https://clema.ai/mcp/dapip) |
| `ppd` | Program Performance Data (PPD) | Program-level accountability file: earnings, debt and outcome measures per institution, credential level and 4-digit CIP. | One release, PPD:2026. [clema.ai/mcp/ppd](https://clema.ai/mcp/ppd) |
| `bls_oews` | BLS Occupational Wages (OEWS) | Employment and wage estimates by SOC occupation, industry and geography (national, state, metro), plus the NCES CIP-to-SOC crosswalk. | One release, May 2025. [clema.ai/mcp/bls-oews](https://clema.ai/mcp/bls-oews) |
| `synth_private_data` | Synthetic institution data | Synthetic student-information-system, LMS, aid and finance data for demos and testing. | Synthetic. Not real students. Described on [clema.ai/mcp](https://clema.ai/mcp#datasets). |
| `scc_cohort` | SCC Cohort | Synthetic student cohort tracking data, term by term. | Synthetic. Not real students. Described on [clema.ai/mcp](https://clema.ai/mcp#datasets). |

### What you can ask

**Institutional research**
- *"Compare our six-year graduation rate with five peer public universities."* (IPEDS)
- *"Which of our programs fall below the earnings benchmark in the PPD file?"* (PPD)
- *"How has our Pell recipient count changed over the last ten award years?"* (Pell)

**Enrollment and admissions**
- *"Which colleges in our state award the most nursing bachelor's degrees each year?"* (IPEDS completions)
- *"Show admission rate and average net price by income band for colleges like ours."* (College Scorecard)

**Counselors and advisors**
- *"What do computer science graduates in Texas earn one and five years after graduating?"* (PSEO)
- *"Is this college accredited, and by which agency?"* (DAPIP)
- *"What do registered nurses earn in the Columbus, Ohio metro, and which programs lead to the job?"* (BLS OEWS with the CIP-to-SOC crosswalk)

**Journalists and researchers**
- *"Which colleges reported the most VAWA offenses in the latest Clery year?"* (Campus crime)
- *"How do men's and women's athletics expenses compare across Division I schools?"* (EADA)
- *"Which schools had three-year default rates above 20 percent in the FY2018 cohort, the last one measured mostly before the repayment pause?"* (CDR)

### Limits

- Public data only. Nothing from your own institution's systems is in this server.
- `synth_private_data` and `scc_cohort` are synthetic demo data. Do not quote them as facts about any real college or student.
- Each dataset lags its federal release by a different amount. Check the data year in every answer; [clema.ai/mcp](https://clema.ai/mcp) has per-dataset notes.
- BLS OEWS and PPD each hold a single release, so they give a snapshot, not a trend.

---

## Clema app MCP

**Your AI client works the institutional research request queue and answers from IPEDS and College Scorecard.**

```
https://mcp.clema.ai/mcp
```

Paste that URL into Claude, ChatGPT, Cursor, Codex, VS Code or any MCP client. Sign in to Clema once in the browser. Nothing to install, no API key to copy.

**Claude Code**

```bash
claude mcp add --transport http clema https://mcp.clema.ai/mcp
```

or as a plugin, which adds both servers and the Clema skill:

```
/plugin marketplace add wilsonbright/clema-mcp
/plugin install clema@clema-mcp
```

**Codex**

```bash
codex mcp add clema --url https://mcp.clema.ai/mcp && codex mcp login clema
```

More clients in [Install the app server](#install-the-app-server).

> Needs a paid Clema plan. You can start on the Free plan at [app.clema.ai/sign-up](https://app.clema.ai/sign-up?ref=github-mcp) and upgrade.


Institutional research offices run on requests. A dean wants retention by college, a provost wants peer graduation rates for a board deck, someone needs an enrollment number by Friday. The requests live in one place, the federal data in another, and the analyst stitches them together.

[Clema](https://clema.ai) is an AI analyst for IR and IE teams in U.S. higher education. This MCP server puts two parts of it inside the AI client you already use: the data request queue, and the public IPEDS and College Scorecard datasets.

### What you can ask the app server

**Triage your inbox.** *"What data requests are assigned to me, and which are due this week?"* `tickets_list` filtered to your inbox, then `ticket_details` on the urgent ones.

**Pick up where a request stands.** *"Summarize the enrollment dashboard request from the provost's office."* `ticket_details` returns the intake, the audience and every status change.

**File a request without leaving chat.** *"Ask IR for fall-to-fall retention by college for the last five years."* `create_ticket` raises it; an owner or admin assigns it with `update_ticket_settings`.

**Benchmark against peers.** *"Compare our six-year graduation rate with five similar public universities."* `institution_search` resolves the schools, `data_dictionary_search` finds the variable, `data_query` pulls the numbers.

**Check program outcomes.** *"What do graduates of our nursing program earn?"* College Scorecard tables through `data_tables` and `data_query`.

### App server tools

#### Data requests (tickets)

| Tool | What it does | Changes anything? |
|------|--------------|-------------------|
| `account_details` | Who is connected: name and email, organizations and role in each, and each organization's team (names and roles). Call it first to learn organization ids. | No |
| `tickets_list` | The organization's data requests, newest activity first, with status, priority, assignee and requester. Filter by your inbox or unassigned, status and priority. | No |
| `ticket_details` | One request in full: status, priority, due date, requester, assignee, feedback, intake (what, why, output format, audience) and activity timeline. No conversation messages. | No |
| `create_ticket` | Raise a new data request with IR. Does not set priority or assignee. | **Yes** |
| `update_ticket_settings` | Close or reopen, change priority or assignee, under the same role rules as the Clema app. Nothing changes if any part isn't allowed. | **Yes** |

#### IPEDS and College Scorecard

| Tool | What it does | Changes anything? |
|------|--------------|-------------------|
| `institution_search` | Find an institution by name or alias and get its `unitid` (same number as `institution_id` in College Scorecard). | No |
| `data_dictionary_search` | Find variables by name, title or description, with coded values. Use before writing SQL. | No |
| `data_tables` | Tables with row counts, or the columns of one table. Multi-year `v_*` views where they fit. | No |
| `data_query` | Read-only SQL `SELECT` against IPEDS or College Scorecard, paged results. | No |

Every tool carries `readOnlyHint` / `destructiveHint` annotations, so clients can ask before the two write tools run. No tool deletes anything.

### Roles

The server follows the Clema app's rules. Owners and admins can assign a request to any owner, admin or member. Members can assign only to themselves. Data Requesters cannot use tickets. Reopening a request assigns it to whoever reopened it. Teammates are returned by name and role, never by email.

### Install the app server

The server is remote: nothing to download, run or update.

| Client | How |
|--------|-----|
| **Claude Code** | `claude mcp add --transport http clema https://mcp.clema.ai/mcp`, or the plugin above |
| **Claude.ai / Claude Desktop** | Settings → Connectors → Add custom connector → `https://mcp.clema.ai/mcp` |
| **ChatGPT** | Add a custom connector (developer mode) with `https://mcp.clema.ai/mcp` |
| **Codex** | `codex mcp add clema --url https://mcp.clema.ai/mcp` then `codex mcp login clema` |
| **Cursor** | Copy [`clients/cursor.json`](clients/cursor.json) into `.cursor/mcp.json` |
| **VS Code (Copilot)** | Copy [`clients/vscode.json`](clients/vscode.json) into `.vscode/mcp.json` |
| **Windsurf** | Copy [`clients/windsurf.json`](clients/windsurf.json) into `~/.codeium/windsurf/mcp_config.json` |
| **Gemini CLI** | `gemini extensions install https://github.com/wilsonbright/clema-mcp` |
| **Clients without remote HTTP** | [`clients/claude-desktop.json`](clients/claude-desktop.json) bridges through `mcp-remote` |
| **Agent skill** | `npx skills add wilsonbright/clema-mcp` |

OAuth is discovered from `https://mcp.clema.ai/.well-known/oauth-protected-resource/mcp` (PKCE, dynamic client registration).

### Honest limits

- Needs a paid Clema plan (you can start on the Free plan and upgrade). There is no anonymous access to this server; for public data without sign-in, use the [Public Datasource MCP](#public-datasource-mcp-no-sign-in).
- The app server's federal data tools cover IPEDS and College Scorecard; the other ten datasets are on the Public Datasource MCP. Your own institution's systems are not exposed through this server.
- `ticket_details` does not return conversation messages.
- The server is hosted by Clema and is not open source. This repository holds the public listing material for both servers: README, registry entry, client configs, plugin manifests and skill.

---

## FAQ

**Is it open source?** No. Both servers are hosted by Clema. This repo is MIT-licensed listing material.

**What does it cost?** The Public Datasource MCP is free and needs no account. The Clema app MCP needs a paid plan; you can start on the Free plan, which does not expire, and upgrade. See [clema.ai/pricing](https://clema.ai/pricing).

**Which one should I connect?** For answers from public federal data, the Public Datasource MCP. If your IR team works its request queue in Clema, the app MCP. Both can be connected side by side.

**Where is it listed?** The app server is in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=ai.clema) as `ai.clema/mcp`, and in MCP directories that import from it. The Public Datasource MCP is documented at [clema.ai/mcp](https://clema.ai/mcp).

## Links

- Public Datasource MCP: https://clema.ai/mcp (server landing page: https://public-datasource-mcp.clema.ai/)
- App server docs: https://clema.ai/docs/mcp
- Website: https://clema.ai
- Security: https://clema.ai/security · [SECURITY.md](SECURITY.md)
- Support: support@clema.ai

## License

MIT for the contents of this repository. See [LICENSE](LICENSE).
