# Getting Started

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/torkian/servicenow-mcp.git
cd servicenow-mcp
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -e .
```

### 3. Configure credentials

Create a `.env` file in the project root:

```env
SERVICENOW_INSTANCE_URL=https://your-instance.service-now.com
SERVICENOW_USERNAME=your-username
SERVICENOW_PASSWORD=your-password
SERVICENOW_AUTH_TYPE=basic
```

See [Authentication](Authentication) for OAuth and API Key options.

## Running the Server

### Standard mode (stdio)

```bash
python -m servicenow_mcp.cli
```

### SSE mode (HTTP)

```bash
servicenow-mcp-sse --host=0.0.0.0 --port=8080
```

See [SSE Mode](SSE-Mode) for details.

## Integration with Claude Desktop

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "ServiceNow": {
      "command": "/path/to/servicenow-mcp/.venv/bin/python",
      "args": ["-m", "servicenow_mcp.cli"],
      "env": {
        "SERVICENOW_INSTANCE_URL": "https://your-instance.service-now.com",
        "SERVICENOW_USERNAME": "your-username",
        "SERVICENOW_PASSWORD": "your-password",
        "SERVICENOW_AUTH_TYPE": "basic"
      }
    }
  }
}
```

Restart Claude Desktop after saving.

## Using Tool Packages

To limit which tools are exposed (useful for role-based access):

```bash
export MCP_TOOL_PACKAGE=service_desk
python -m servicenow_mcp.cli
```

See [Tool Packages](Tool-Packages) for all available packages.

## Verify It Works

Ask Claude: _"List all high priority incidents"_

If configured correctly, Claude will use the `list_incidents` tool to query your ServiceNow instance.
