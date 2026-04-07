# Tool Packages

Tool packages let you expose only a subset of tools based on the user's role. This is useful when you want to limit scope or stay under tool count limits.

## Configuration

Set the `MCP_TOOL_PACKAGE` environment variable:

```bash
export MCP_TOOL_PACKAGE=service_desk
```

Or in your Claude Desktop config:

```json
{
  "env": {
    "MCP_TOOL_PACKAGE": "service_desk"
  }
}
```

## Available Packages

### `full` (default)
All implemented tools. Used when `MCP_TOOL_PACKAGE` is not set.

### `service_desk`
For help desk agents handling incidents and tasks.

- Incident: create, update, comment, resolve, list, get by number
- SCTASKs: get, list, update
- Time Cards: list, create, update
- Users: get, list
- Knowledge: get article, list articles

### `catalog_builder`
For catalog administrators building the service catalog.

- Catalog items: list, get, update
- Categories: list, create, update, move items
- Variables: create, list, update
- Optimization recommendations

### `change_coordinator`
For change managers handling the change lifecycle.

- Change requests: create, update, list, get details
- Tasks: add change task
- Approval: submit, approve, reject

### `knowledge_author`
For knowledge base content creators.

- KB management: create, list
- Categories: create, list
- Articles: create, update, publish, list, get

### `platform_developer`
For developers building on the ServiceNow platform.

- Script Includes: list, get, create, update, delete
- Workflows: full lifecycle management
- Workflow Activities: add, update, delete, reorder
- Changesets: full lifecycle management

### `agile_management`
For agile teams managing sprints and projects.

- Stories: create, update, list, dependencies
- Epics: create, update, list
- Scrum Tasks: create, update, list
- Projects: create, update, list
- SCTASKs: get, list, update
- Time Cards: list, create, update

### `system_administrator`
For system admins managing users and groups.

- Users: create, update, get, list
- Groups: create, update, list, add/remove members

### `none`
No tools loaded. Only `list_tool_packages` is available.

## Introspection

The `list_tool_packages` tool is always available (except in `none` package). It returns all package names and which one is currently active.

## Custom Packages

Edit `config/tool_packages.yaml` to create your own packages:

```yaml
my_custom_package:
  - create_incident
  - update_incident
  - list_incidents
  - get_user
  - list_users
```
