# Contributing

Contributions are welcome! This is a maintained fork with active CI/CD.

## Development Setup

```bash
git clone https://github.com/torkian/servicenow-mcp.git
cd servicenow-mcp
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

## Running Tests

```bash
pytest tests/ -q
```

Tests use `unittest` with `unittest.mock` for HTTP mocking. No real ServiceNow instance is needed.

## Running Linters

```bash
ruff check .
ruff format --check .
```

## CI Pipeline

Every push and PR runs:

| Job | What it does |
|-----|--------------|
| **Lint** | `ruff check` and `ruff format` |
| **Test** | `pytest` on Python 3.11, 3.12, 3.13 with coverage |
| **Security** | `pip-audit` for dependency vulnerabilities |
| **CodeQL** | Static analysis for security issues |
| **Dependabot** | Weekly dependency update PRs |

## Writing Tests

Follow the existing pattern in `tests/`:

```python
import unittest
from unittest.mock import MagicMock, patch

from servicenow_mcp.auth.auth_manager import AuthManager
from servicenow_mcp.utils.config import AuthConfig, AuthType, BasicAuthConfig, ServerConfig


class TestMyTools(unittest.TestCase):

    def setUp(self):
        self.auth_config = AuthConfig(
            type=AuthType.BASIC,
            basic=BasicAuthConfig(username="test", password="test"),
        )
        self.config = ServerConfig(
            instance_url="https://dev12345.service-now.com",
            auth=self.auth_config,
        )
        self.auth_manager = MagicMock(spec=AuthManager)
        self.auth_manager.get_headers.return_value = {
            "Authorization": "Bearer FAKE_TOKEN",
        }

    @patch("servicenow_mcp.tools.my_tools.requests.get")
    def test_my_function(self, mock_get):
        mock_response = MagicMock()
        mock_response.json.return_value = {"result": [...]}
        mock_response.raise_for_status = MagicMock()
        mock_get.return_value = mock_response

        result = my_function(self.auth_manager, self.config, {...})
        self.assertTrue(result["success"])
```

## Adding a New Tool

1. Create or edit a tool module in `src/servicenow_mcp/tools/`
2. Define a Pydantic params model and implementation function
3. Register in `src/servicenow_mcp/tools/__init__.py`
4. Register in `src/servicenow_mcp/utils/tool_utils.py` (in `get_tool_definitions()`)
5. Add to appropriate packages in `config/tool_packages.yaml`
6. Write tests in `tests/`
7. Update the wiki Tool Reference page

## Pull Request Process

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Write code and tests
4. Ensure CI passes (`ruff check .` and `pytest`)
5. Push and open a PR
6. PRs are reviewed and merged promptly (unlike upstream)
