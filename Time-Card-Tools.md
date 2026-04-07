# Time Card Tools

Time Card tools manage entries in the `time_card` table in ServiceNow. They allow tracking hours worked per day against specific tasks.

## Tools

### list_time_cards

List time cards with optional filters.

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `task_number` | No | Filter by SCTASK number (e.g., `SCTASK0525799`) |
| `task_sys_id` | No | Filter by task sys_id directly |
| `user` | No | Filter by username or sys_id |
| `week_start` | No | Filter by week start date (`YYYY-MM-DD`) |
| `limit` | No | Max records (default: 10) |
| `offset` | No | Pagination offset (default: 0) |

**Example prompts:**
- _"Show my time cards for this week"_
- _"List time cards for SCTASK0525799"_
- _"Show all time cards for john.doe in January"_

### create_time_card

Create a new time card entry for a task.

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `task_number` | Yes | SCTASK number to log time against |
| `week_start` | Yes | Week start date (`YYYY-MM-DD`) |
| `monday` | No | Hours for Monday (default: 0) |
| `tuesday` | No | Hours for Tuesday (default: 0) |
| `wednesday` | No | Hours for Wednesday (default: 0) |
| `thursday` | No | Hours for Thursday (default: 0) |
| `friday` | No | Hours for Friday (default: 0) |
| `saturday` | No | Hours for Saturday (default: 0) |
| `sunday` | No | Hours for Sunday (default: 0) |
| `short_description` | No | Description of work done |

**Example prompts:**
- _"Create a time card for SCTASK0525799 with 8 hours on Monday and 4 hours on Tuesday"_
- _"Log 40 hours this week for SCTASK0525799, 8 hours each weekday"_

### update_time_card

Update an existing time card entry.

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `time_card_sys_id` | Yes | sys_id of the time card to update |
| `monday` - `sunday` | No | Updated hours for each day |
| `short_description` | No | Updated description |
| `state` | No | New state (e.g., `Submitted`) |

**Example prompts:**
- _"Update my time card to add 4 hours on Wednesday"_
- _"Submit my time card for this week"_

## Workflow

A typical time tracking workflow:

1. **Find your task:** `get_sctask` with the SCTASK number
2. **Log time:** `create_time_card` with hours for each day
3. **Review:** `list_time_cards` to see your entries
4. **Submit:** `update_time_card` to change state to Submitted
