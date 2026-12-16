---
name: clema
description: Use Clema's two MCP servers for U.S. higher education data. Use when the user asks a question that needs public federal data (IPEDS enrollment, completions, graduation and retention; College Scorecard costs, debt and earnings; Clery campus crime; EADA athletics; Census PSEO graduate earnings; Pell and Title IV volume; cohort default rates; DAPIP accreditation; PPD program outcomes; BLS OEWS occupation wages and the CIP-to-SOC crosswalk), or asks about their IR data request queue (tickets) or wants to file a data request.
---

# Clema: public higher-ed data and IR data requests

Clema is an AI analyst for institutional research (IR) and institutional effectiveness (IE) teams. It runs two MCP servers (both Streamable HTTP):

| Server | URL | Sign-in | Use it for |
|---|---|---|---|
| Public Datasource MCP (`clema-public-data`) | `https://public-datasource-mcp.clema.ai/mcp` | None | Read-only SQL over 10 public datasets plus 2 synthetic demo sets |
| Clema app MCP (`clema`) | `https://mcp.clema.ai/mcp` | OAuth, paid plan | The IR request queue, plus IPEDS and College Scorecard |

For a public-data question, prefer the Public Datasource MCP: it needs no account and covers far more sources. Use the app server for tickets.

## Public Datasource MCP

If its tools are missing, connect it. Claude Code: `claude mcp add --transport http clema-public-data https://public-datasource-mcp.clema.ai/mcp`. Overview and per-dataset notes: https://clema.ai/mcp, which links one page per public dataset (for example https://clema.ai/mcp/ipeds and https://clema.ai/mcp/college-scorecard).

Workflow:

1. `list_datasources` to pick a `datasource` id.
2. `search_catalog(query, datasource)` to find tables and columns. Read the returned business context; it often names the trap.
3. `get_table_details` for one table's columns, joins and examples. On very wide tables, list columns from `information_schema.columns` instead.
4. `run_sql` with one read-only `SELECT`/`WITH`. Aggregate server-side and add `LIMIT`; results are row-limited. `ask` takes a plain-English question when one shot is enough.

Datasets (ids): `ipeds`, `score_card`, `campus_crime` (Clery), `eada` (athletics), `pseo` (Census graduate earnings), `pell` (Pell and Title IV volume), `cdr` (cohort default rates), `dapip` (accreditation), `ppd` (program-level outcomes), `bls_oews` (occupation wages, CIP-to-SOC crosswalk), `synth_private_data` and `scc_cohort`.

Rules that prevent wrong answers:

- `synth_private_data` and `scc_cohort` are synthetic demo data. Never present them as facts about a real college or student.
- Every dictionary schema `<id>_data_dictionary` (`variables`, `value_codes`) is the authority on what a column or code means. Check it rather than guessing.
- IPEDS: in completions, filter `majornum = 1` and exclude the `cipcode = '99'` grand-total row; CIP 2020 recoded programs, so check `variable_years` before a cross-year CIP series. The latest wave is partial.
- BLS OEWS: `fact_oews` mixes national, state, metro, industry and ownership rows. Use `v_oews_national`, `v_oews_state` or `v_oews_metro` (or filter `area_code`, `naics_code = '000000'`, `own_code = '1235'`) to avoid double counting; `v_oews_headline` still stacks national, state and metro rows. It is one release, wages of incumbents, not projections.
- EADA: `academic_year_id` is the start year; per-institution enrollment rides on every sport row, so take `max()` per institution-year, never `sum()`.
- Campus crime counts before 2010 are null. PSEO covers partner institutions only.
- Wording: completions are graduates or degrees awarded, never students enrolled. PPD programs under the earnings benchmark are "below the benchmark in the published data" (flagged), never "failing". Clery figures are reported incidents on Clery geography, never crime rates or safety rankings. CDR schools "met the published threshold"; FY2020 to FY2022 rates are near zero because of the repayment pause, so use FY2018 for comparisons.
- Cite the dataset, table and data year in every answer.

## Clema app MCP

If its tools are missing, connect it. Claude Code: `claude mcp add --transport http clema https://mcp.clema.ai/mcp`. A paid Clema plan is required; new users can start on the Free plan at https://app.clema.ai/sign-up and upgrade.

### Data requests (tickets)

1. Call `account_details` first. It returns the user's organizations (with ids), their role in each, and the team.
2. `tickets_list` for the queue (filter by the user's inbox or unassigned, status, priority). `ticket_details` for one request: intake, due date, assignee, activity timeline. It does not include conversation messages.
3. `create_ticket` raises a new request. `update_ticket_settings` closes, reopens, reprioritizes or reassigns.

Rules the server enforces, so explain them rather than retrying:

- Data Requesters cannot use tickets.
- Members can assign a ticket only to themselves; owners and admins can assign to any owner, admin or member.
- Reopening assigns the ticket to whoever reopened it.
- People come back by name and role, never by email. Don't ask for or guess email addresses.

Confirm with the user before `create_ticket` or `update_ticket_settings`; both change data in Clema.

### IPEDS and College Scorecard

Always in this order:

1. `institution_search` to resolve each school to its `unitid` (the same number is `institution_id` in College Scorecard). If several match, ask which one.
2. `data_dictionary_search` to find the real variable names and their coded values.
3. `data_tables` to see which table or multi-year `v_*` view holds them, and its columns.
4. `data_query` with a read-only `SELECT`. Results are paged; aggregate or filter rather than pulling many pages.

In the answer, cite the tables and variables used and the data year.
