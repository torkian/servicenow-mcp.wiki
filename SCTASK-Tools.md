# SCTASK Tools

Service Catalog Task (SCTASK) tools manage tasks from the `sc_task` table in ServiceNow. These are the individual tasks generated when a user submits a service catalog request.

## Tools

### get_sctask

Retrieve a single SCTASK by its number.

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `task_number` | Yes | SCTASK number (e.g., `SCTASK0525799`) |

**Returns:** Task details including sys_id, number, description, state, priority, assignment, request info, time worked, and notes.

**Example prompt:** _"Show me the details of SCTASK0525799"_

### list_sctasks

List SCTASKs with optional filters.

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `limit` | No | Max records (default: 10) |
| `offset` | No | Pagination offset (default: 0) |
| `state` | No | Filter by state (1=Open, 2=WIP, 3=Closed Complete, etc.) |
| `assigned_to` | No | Filter by username or sys_id |
| `assignment_group` | No | Filter by group |
| `query` | No | Additional ServiceNow encoded query |

**Example prompts:**
- _"List all open SCTASKs assigned to me"_
- _"Show SCTASKs for the Desktop Support group"_
- _"List the last 20 closed SCTASKs"_

### update_sctask

Update a SCTASK's state, assignment, notes, or time worked.

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `task_number` | Yes | SCTASK number or sys_id |
| `state` | No | New state value |
| `assigned_to` | No | Assign to user |
| `assignment_group` | No | Assign to group |
| `short_description` | No | Update description |
| `work_notes` | No | Add work notes |
| `close_notes` | No | Add closure notes |
| `time_worked` | No | Time to add in `HH:MM:SS` format |

**Time worked accumulation:** When you provide `time_worked`, it is **added** to the existing time, not replaced. For example, if 1:30:00 is already logged and you pass `02:00:00`, the result will be `03:30:00`.

**State values:**
| Value | Meaning |
|-------|---------|
| 1 | Open |
| 2 | Work in Progress |
| 3 | Closed Complete |
| 4 | Closed Incomplete |
| 7 | Closed Skipped |

**Example prompts:**
- _"Update SCTASK0525799 to work in progress and log 2 hours"_
- _"Close SCTASK0525799 with a note that the software was installed"_
- _"Assign SCTASK0525799 to john.doe"_
