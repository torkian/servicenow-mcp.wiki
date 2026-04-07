# Tool Reference

Complete list of all tools available in the ServiceNow MCP server.

## Incident Management (6 tools)

| Tool | Description |
|------|-------------|
| `create_incident` | Create a new incident |
| `update_incident` | Update an existing incident |
| `add_comment` | Add a comment to an incident |
| `resolve_incident` | Resolve an incident with notes |
| `list_incidents` | List incidents with filters |
| `get_incident_by_number` | Get incident details by INC number |

## Service Catalog (11 tools)

| Tool | Description |
|------|-------------|
| `list_catalog_items` | List catalog items |
| `get_catalog_item` | Get a specific catalog item |
| `create_catalog_item` | Create a new catalog item |
| `update_catalog_item` | Update a catalog item |
| `list_catalog_categories` | List categories |
| `create_catalog_category` | Create a category |
| `update_catalog_category` | Update a category |
| `move_catalog_items` | Move items between categories |
| `create_catalog_item_variable` | Add a variable to a catalog item |
| `list_catalog_item_variables` | List variables for a catalog item |
| `update_catalog_item_variable` | Update a catalog item variable |

## Catalog Optimization (1 tool)

| Tool | Description |
|------|-------------|
| `get_optimization_recommendations` | Get catalog optimization suggestions |

## Change Management (8 tools)

| Tool | Description |
|------|-------------|
| `create_change_request` | Create a change request |
| `update_change_request` | Update a change request |
| `list_change_requests` | List change requests |
| `get_change_request_details` | Get change request details |
| `add_change_task` | Add a task to a change |
| `submit_change_for_approval` | Submit for approval |
| `approve_change` | Approve a change |
| `reject_change` | Reject a change |

## Service Catalog Tasks (3 tools)

| Tool | Description |
|------|-------------|
| `get_sctask` | Get SCTASK by number |
| `list_sctasks` | List SCTASKs with filters |
| `update_sctask` | Update SCTASK (state, assignment, time) |

See [SCTASK Tools](SCTASK-Tools) for detailed documentation.

## Time Cards (3 tools)

| Tool | Description |
|------|-------------|
| `list_time_cards` | List time cards by task/user/week |
| `create_time_card` | Create a time card with daily hours |
| `update_time_card` | Update time card hours or state |

See [Time Card Tools](Time-Card-Tools) for detailed documentation.

## Workflow Management (12 tools)

| Tool | Description |
|------|-------------|
| `list_workflows` | List workflows |
| `get_workflow_details` | Get workflow details |
| `list_workflow_versions` | List workflow versions |
| `get_workflow_activities` | Get activities in a workflow |
| `create_workflow` | Create a workflow |
| `update_workflow` | Update a workflow |
| `activate_workflow` | Activate a workflow |
| `deactivate_workflow` | Deactivate a workflow |
| `add_workflow_activity` | Add an activity |
| `update_workflow_activity` | Update an activity |
| `delete_workflow_activity` | Delete an activity |
| `reorder_workflow_activities` | Reorder activities |

## Changeset Management (7 tools)

| Tool | Description |
|------|-------------|
| `list_changesets` | List changesets |
| `get_changeset_details` | Get changeset details |
| `create_changeset` | Create a changeset |
| `update_changeset` | Update a changeset |
| `commit_changeset` | Commit a changeset |
| `publish_changeset` | Publish a changeset |
| `add_file_to_changeset` | Add a file to a changeset |

## Script Includes (5 tools)

| Tool | Description |
|------|-------------|
| `list_script_includes` | List script includes |
| `get_script_include` | Get a script include |
| `create_script_include` | Create a script include |
| `update_script_include` | Update a script include |
| `delete_script_include` | Delete a script include |

## Knowledge Base (9 tools)

| Tool | Description |
|------|-------------|
| `create_knowledge_base` | Create a knowledge base |
| `list_knowledge_bases` | List knowledge bases |
| `create_category` | Create a KB category |
| `list_categories` | List KB categories |
| `create_article` | Create an article |
| `update_article` | Update an article |
| `publish_article` | Publish an article |
| `list_articles` | List articles |
| `get_article` | Get an article by ID |

## User & Group Management (9 tools)

| Tool | Description |
|------|-------------|
| `create_user` | Create a user |
| `update_user` | Update a user |
| `get_user` | Get user by ID/username/email |
| `list_users` | List users with filters |
| `create_group` | Create a group |
| `update_group` | Update a group |
| `add_group_members` | Add members to a group |
| `remove_group_members` | Remove members from a group |
| `list_groups` | List groups |

## Agile Management (12 tools)

| Tool | Description |
|------|-------------|
| `create_story` | Create a user story |
| `update_story` | Update a story |
| `list_stories` | List stories |
| `create_story_dependency` | Create a dependency |
| `delete_story_dependency` | Delete a dependency |
| `list_story_dependencies` | List dependencies |
| `create_epic` | Create an epic |
| `update_epic` | Update an epic |
| `list_epics` | List epics |
| `create_scrum_task` | Create a scrum task |
| `update_scrum_task` | Update a scrum task |
| `list_scrum_tasks` | List scrum tasks |

## Project Management (3 tools)

| Tool | Description |
|------|-------------|
| `create_project` | Create a project |
| `update_project` | Update a project |
| `list_projects` | List projects |
