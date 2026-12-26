Universal MCP Server — Component & Module Map

1. Purpose

This document defines the proposed software modules, their responsibilities, and their boundaries.

The module structure is provisional and must be reviewed against the selected MCP SDK and implementation language.

2. Proposed Repository Structure

universal-mcp-server/
|
|-- docs/
|   |-- PRODUCT_BRIEF.md
|   |-- REQUIREMENTS.md
|   |-- ARCHITECTURE.md
|   |-- MODULE_MAP.md
|
|-- src/
|   |-- server/
|   |   |-- __init__.py
|   |   |-- app.py
|   |   |-- registry.py
|   |
|   |-- tools/
|   |   |-- __init__.py
|   |   |-- search.py
|   |   |-- files.py
|   |   |-- coding.py
|   |   |-- automation.py
|   |
|   |-- providers/
|   |   |-- __init__.py
|   |   |-- base.py
|   |   |-- provider_one.py
|   |   |-- provider_two.py
|   |
|   |-- services/
|   |   |-- __init__.py
|   |   |-- search_service.py
|   |   |-- filesystem_service.py
|   |
|   |-- security/
|   |   |-- __init__.py
|   |   |-- permissions.py
|   |   |-- validation.py
|   |
|   |-- config/
|   |   |-- __init__.py
|   |   |-- settings.py
|
|-- tests/
|   |-- test_server.py
|   |-- test_tools.py
|   |-- test_providers.py
|   |-- test_security.py
|
|-- .env.example
|-- .gitignore
|-- README.md
|-- requirements.txt

Note: This is a proposed layout, not a requirement to create every file immediately.

3. Module Responsibilities

3.1 Server Module

Location: "src/server/"

Responsibilities:

- Initialize the MCP server.
- Configure the server lifecycle.
- Register tools.
- Coordinate MCP request handling.

3.2 Tools Module

Location: "src/tools/"

Responsibilities:

- Define MCP tool handlers.
- Validate tool inputs.
- Call the appropriate services.
- Return structured results.

Initial tool groups:

- Web search.
- File operations.
- Coding assistance.
- Automation.

3.3 Providers Module

Location: "src/providers/"

Responsibilities:

- Define a common provider interface.
- Implement independent provider adapters.
- Normalize provider responses.
- Handle provider-specific failures.

3.4 Services Module

Location: "src/services/"

Responsibilities:

- Implement reusable business logic.
- Coordinate external service calls.
- Provide filesystem operations.
- Keep tool handlers independent of implementation details.

3.5 Security Module

Location: "src/security/"

Responsibilities:

- Validate permissions.
- Restrict filesystem access.
- Validate potentially sensitive operations.
- Enforce approval requirements.

3.6 Configuration Module

Location: "src/config/"

Responsibilities:

- Load application settings.
- Read environment configuration.
- Validate required credentials.
- Manage enabled features and approved directories.

3.7 Tests Module

Location: "tests/"

Responsibilities:

- Test individual modules.
- Test provider integrations.
- Test MCP tool behavior.
- Test permission boundaries.
- Test error handling.

4. Module Boundaries

- Tools must not directly manage provider credentials.
- Provider adapters must not bypass security controls.
- Filesystem operations must go through the filesystem service.
- Configuration must be centralized.
- Tool registration must remain separate from tool implementation.
- Tests must be organized around module responsibilities.

5. Dependency Direction

The intended dependency direction is:

MCP Server
    |
    v
Tool Registry
    |
    v
Tool Handlers
    |
    v
Core Services
    |
    +---- Provider Adapters
    |
    +---- Filesystem Service
    |
    +---- Security Services
    |
    +---- Configuration

Modules should depend on documented interfaces rather than unnecessary implementation details.

6. Version 1 Implementation Priority

Phase A — Foundation

- Server initialization.
- Tool registration.
- Configuration.
- Basic error handling.

Phase B — Integrations

- Two AI provider adapters.
- Web-search integration.

Phase C — Controlled Tools

- File listing.
- File reading.
- Permission validation.

Phase D — Validation

- Unit tests.
- Integration tests.
- Security tests.
- Documentation.

Coding modifications and automation can be expanded after the initial permission model is validated.

7. Implementation Notes

- Final directory names may change after SDK selection.
- Avoid creating unused modules.
- Keep dependencies minimal.
- Document architectural changes.
- Update this map whenever the actual structure changes.

8. Status

Status: Proposed — pending implementation review.