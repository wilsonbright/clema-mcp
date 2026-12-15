# Changelog

## 1.1.0 (2026-12-15)

- Added the no-sign-in Public Datasource MCP at `https://public-datasource-mcp.clema.ai/mcp`: five read-only tools (`list_datasources`, `search_catalog`, `get_table_details`, `run_sql`, `ask`) over 12 datasets: 10 public (`ipeds`, `score_card`, `campus_crime`, `eada`, `pseo`, `pell`, `cdr`, `dapip`, `ppd`, `bls_oews`) and 2 synthetic demo sets (`synth_private_data`, `scc_cohort`).
- README dataset links now use the clema.ai/mcp page slugs (for example `college-scorecard`, `cohort-default-rates`); "free trial" corrected to the Free plan.
- README: comparison of the two servers, install steps for the public server in eight clients, dataset table and example questions by audience.
- `clema-public-data` entry added next to `clema` in `.mcp.json` and every file in `clients/`.
- Skill covers both servers, with per-dataset query rules.
- The app server (`ai.clema/mcp`) and its registry entry are unchanged.

## 1.0.0 (2026-11-25)

- First public listing of the hosted Clema MCP server at `https://mcp.clema.ai/mcp`.
- Nine tools: `account_details`, `tickets_list`, `ticket_details`, `create_ticket`, `update_ticket_settings`, `institution_search`, `data_dictionary_search`, `data_tables`, `data_query`.
- Client configs, Claude Code plugin, Gemini CLI extension and agent skill.
