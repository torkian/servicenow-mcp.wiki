# Changelog

## v2.0 (2026-04-07) - Fork Release

This is the first release of the maintained fork at [torkian/servicenow-mcp](https://github.com/torkian/servicenow-mcp).

### New Tools

- **get_sctask** - Get a Service Catalog Task by SCTASK number
- **list_sctasks** - List SCTASKs with filters (state, assignment, group)
- **update_sctask** - Update SCTASK state, assignment, notes, and time worked (with accumulation)
- **list_time_cards** - List time cards filtered by task, user, or week
- **create_time_card** - Create time card entries with per-day hours (Mon-Sun)
- **update_time_card** - Update time card hours, description, or state
- **create_catalog_item** - Create new service catalog items (cherry-picked from upstream PR #60)

### Bug Fixes

- Fixed boolean logic bug in `update_sctask` where sys_id resolution always ran regardless of input
- Fixed Dockerfile not copying `config/` directory, breaking tool packages in Docker
- Fixed OAuth token response bodies being logged in plaintext (security fix from upstream PR #59)
- Fixed 34 unused import lint errors across the codebase
- Removed tracked `.DS_Store` files and added to `.gitignore`

### Infrastructure

- Added GitHub Actions CI: lint (ruff), tests (Python 3.11/3.12/3.13), dependency audit (pip-audit)
- Added CodeQL security scanning (runs on push and weekly)
- Added Dependabot for automated dependency updates
- Added 21 new tests for SCTASK and time card tools
- Commented out 11 ghost tools in `tool_packages.yaml` that had no implementation

### Documentation

- Added comprehensive GitHub Wiki
- Updated README with badges (CI, CodeQL, Python version, license)
- Added What's New section to README
- Fixed workflow tools documentation (removed non-existent tools, added all 12 actual tools)
- Added `get_incident_by_number` to documented tool list
- Created missing `examples/sse_server_example.py`
- Updated tool package descriptions for `service_desk` and `agile_management`

### Tool Packages Updated

- `service_desk` now includes SCTASK and time card tools
- `agile_management` now includes SCTASK and time card tools
- `full` now includes SCTASK and time card tools
- `catalog_builder` now includes `create_catalog_item`

---

## v1.0 (upstream)

Original release by [echelon-ai-labs](https://github.com/echelon-ai-labs/servicenow-mcp). Last updated October 2025.
