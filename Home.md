# ServiceNow MCP Server Wiki

Welcome to the **ServiceNow MCP Server** documentation. This MCP server enables AI assistants to interact with ServiceNow instances through the Model Completion Protocol.

## Quick Navigation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, setup, and first run |
| [Authentication](Authentication) | Basic, OAuth, and API Key configuration |
| [Tool Reference](Tool-Reference) | Complete list of all 80+ available tools |
| [Tool Packages](Tool-Packages) | Role-based tool subsets for scoped access |
| [SCTASK Tools](SCTASK-Tools) | Service Catalog Task management |
| [Time Card Tools](Time-Card-Tools) | Time tracking and hour logging |
| [Docker Deployment](Docker-Deployment) | Running in containers |
| [SSE Mode](SSE-Mode) | Server-Sent Events transport |
| [Contributing](Contributing) | How to contribute to this project |
| [Changelog](Changelog) | Version history and release notes |

## Architecture Overview

```
Claude / AI Assistant
        |
        | (MCP Protocol - stdio or SSE)
        |
  ServiceNow MCP Server
        |
        |--- Auth Manager (Basic / OAuth / API Key)
        |--- Tool Registry (80+ tools, package filtering)
        |--- Tool Packages (role-based subsets)
        |
  ServiceNow REST API
        |
  ServiceNow Instance
```

## Supported ServiceNow Modules

- **Incident Management** - Create, update, resolve, and query incidents
- **Service Catalog** - Manage catalog items, categories, variables, and optimization
- **Change Management** - Full change request lifecycle with approvals
- **Knowledge Base** - Articles, categories, and publishing workflows
- **Workflow Management** - Create and manage workflows and activities
- **User & Group Management** - CRUD operations on users, groups, and roles
- **Agile Development** - Stories, epics, scrum tasks, and projects
- **Service Catalog Tasks (SCTASKs)** - Task tracking with time logging
- **Time Cards** - Daily hour tracking per task
- **Script Includes** - Server-side script management
- **Changesets** - Deployment and version management

## Requirements

- Python 3.11+
- A ServiceNow instance with REST API access
- Valid credentials (Basic auth, OAuth, or API Key)
