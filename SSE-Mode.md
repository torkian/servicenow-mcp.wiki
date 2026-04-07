# SSE Mode

The server can run as an HTTP server using Server-Sent Events (SSE) instead of stdio. This enables integrations beyond Claude Desktop.

## Starting the SSE Server

### CLI

```bash
servicenow-mcp-sse \
  --instance-url=https://your-instance.service-now.com \
  --username=your-username \
  --password=your-password
```

### Custom host/port

```bash
servicenow-mcp-sse --host=127.0.0.1 --port=9000
```

Default: `0.0.0.0:8080`

### From Python

```python
from servicenow_mcp.server import ServiceNowMCP
from servicenow_mcp.server_sse import create_starlette_app
from servicenow_mcp.utils.config import ServerConfig, AuthConfig, AuthType, BasicAuthConfig
import uvicorn

config = ServerConfig(
    instance_url="https://your-instance.service-now.com",
    auth=AuthConfig(
        type=AuthType.BASIC,
        config=BasicAuthConfig(
            username="your-username",
            password="your-password"
        )
    ),
    debug=True,
)

mcp_server = ServiceNowMCP(config)
app = create_starlette_app(mcp_server, debug=True)
uvicorn.run(app, host="0.0.0.0", port=8080)
```

See `examples/sse_server_example.py` for a complete example.

## Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/sse` | GET | SSE connection (long-lived) |
| `/messages/` | POST | Send messages to the server |

## Connecting a Client

The SSE transport follows the MCP specification. Any MCP-compatible client can connect by:

1. Opening an SSE connection to `/sse`
2. Sending JSON-RPC messages to `/messages/`
3. Receiving responses and notifications via the SSE stream
