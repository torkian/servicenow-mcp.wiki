# Authentication

The ServiceNow MCP server supports three authentication methods.

## Basic Authentication

The simplest method. Uses a ServiceNow username and password.

```env
SERVICENOW_AUTH_TYPE=basic
SERVICENOW_INSTANCE_URL=https://your-instance.service-now.com
SERVICENOW_USERNAME=your-username
SERVICENOW_PASSWORD=your-password
```

## OAuth Authentication

Uses client credentials for token-based auth. Recommended for production.

```env
SERVICENOW_AUTH_TYPE=oauth
SERVICENOW_INSTANCE_URL=https://your-instance.service-now.com
SERVICENOW_CLIENT_ID=your-client-id
SERVICENOW_CLIENT_SECRET=your-client-secret
SERVICENOW_TOKEN_URL=https://your-instance.service-now.com/oauth_token.do
```

### Setting up OAuth in ServiceNow

1. Navigate to **System OAuth > Application Registry**
2. Create a new OAuth API endpoint for external clients
3. Note the Client ID and Client Secret
4. The token URL is typically `https://your-instance.service-now.com/oauth_token.do`

### Security Note

OAuth token response bodies are **not** logged to prevent credential leakage. This was fixed in this fork to address a security concern in the upstream project.

## API Key Authentication

Uses a ServiceNow API key.

```env
SERVICENOW_AUTH_TYPE=api_key
SERVICENOW_INSTANCE_URL=https://your-instance.service-now.com
SERVICENOW_API_KEY=your-api-key
```

## Required Roles

The ServiceNow user or OAuth client needs appropriate roles for the tools being used:

| Tool Area | Required Role |
|-----------|--------------|
| Incidents | `itil` or `incident_manager` |
| Changes | `itil` or `change_manager` |
| Service Catalog | `catalog_admin` or `itil` |
| Knowledge | `knowledge_admin` or `knowledge` |
| Users/Groups | `user_admin` |
| Workflows | `workflow_admin` |
| Script Includes | `admin` |
