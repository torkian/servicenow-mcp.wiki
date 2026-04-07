# Docker Deployment

## Build

```bash
docker build -t servicenow-mcp .
```

## Run

```bash
docker run -p 8080:8080 \
  -e SERVICENOW_INSTANCE_URL=https://your-instance.service-now.com \
  -e SERVICENOW_USERNAME=your-username \
  -e SERVICENOW_PASSWORD=your-password \
  -e SERVICENOW_AUTH_TYPE=basic \
  servicenow-mcp
```

### With a tool package

```bash
docker run -p 8080:8080 \
  -e SERVICENOW_INSTANCE_URL=https://your-instance.service-now.com \
  -e SERVICENOW_USERNAME=your-username \
  -e SERVICENOW_PASSWORD=your-password \
  -e SERVICENOW_AUTH_TYPE=basic \
  -e MCP_TOOL_PACKAGE=service_desk \
  servicenow-mcp
```

### With an env file

```bash
docker run -p 8080:8080 --env-file .env servicenow-mcp
```

## Endpoints

Once running, the server exposes:

- `http://localhost:8080/sse` - SSE connection endpoint
- `http://localhost:8080/messages/` - Message endpoint

## Docker Compose

```yaml
version: "3.8"
services:
  servicenow-mcp:
    build: .
    ports:
      - "8080:8080"
    env_file:
      - .env
    restart: unless-stopped
```

## Notes

- The Dockerfile copies `config/tool_packages.yaml` into the container, so tool packages work correctly
- The server runs in SSE mode by default (`servicenow-mcp-sse`)
- For stdio mode in Docker, override the CMD
