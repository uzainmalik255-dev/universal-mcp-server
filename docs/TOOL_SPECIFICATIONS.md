Universal MCP Server — Tool Specifications

1. Purpose

This document defines the proposed MCP tools for Universal MCP Server.

Each tool must have a clear purpose, validated inputs, predictable outputs, permission requirements, and documented error handling.

Tool names and schemas are proposed for review before implementation.

2. Tool Design Principles

- Each tool must perform one clearly defined task.
- Inputs must be validated.
- Outputs must use consistent structures.
- Errors must be understandable.
- Sensitive operations must require authorization.
- Tools must not expose credentials or secrets.
- Filesystem tools must respect approved directory boundaries.

3. Proposed Tool Inventory

Tool| Purpose| Initial priority
web_search| Search the web| High
list_files| List approved files| High
read_file| Read permitted files| High
list_providers| List configured providers| High
generate_response| Generate an AI response| High
write_file| Write approved files| Deferred
analyze_code| Analyze source code| Later
run_automation| Execute predefined workflows| Later

4. Tool Specifications

4.1 web_search

Purpose: Search the web using a configured search provider.

Inputs:

- query: string, required.
- max_results: integer, optional.
- provider: string, optional.

Validation:

- Query must not be empty.
- Result limit must be within configured bounds.
- Provider must be supported.

Output:

- Query.
- Search provider.
- List of results containing title, URL, and snippet.

Permissions:

- Network access must use the configured provider.
- Provider credentials must remain private.

Errors:

- Invalid query.
- Missing provider credentials.
- Rate limit exceeded.
- Network failure.

4.2 list_files

Purpose: List files and directories within approved locations.

Inputs:

- directory: string, required.
- recursive: boolean, optional.

Validation:

- Directory must resolve inside an approved root.
- Recursive listing must respect configured limits.

Output:

- Approved directory.
- List of file and directory entries.

Permissions:

- Read/list permission required.
- Access outside approved roots must be rejected.

Errors:

- Directory not found.
- Permission denied.
- Invalid path.

4.3 read_file

Purpose: Read a permitted file.

Inputs:

- path: string, required.
- encoding: string, optional.

Validation:

- Path must resolve inside an approved root.
- File size must respect configured limits.
- Unsupported file types must be handled safely.

Output:

- File path.
- File content or supported content representation.
- Content metadata where appropriate.

Permissions:

- Read permission required.

Errors:

- File not found.
- Permission denied.
- Unsupported encoding.
- File too large.

4.4 list_providers

Purpose: List configured AI provider adapters.

Inputs:

- No required inputs.

Output:

- Provider identifier.
- Display name.
- Configuration status.
- Supported capabilities.

Security:

- Never return API keys or secret values.

Errors:

- Provider registry unavailable.

4.5 generate_response

Purpose: Generate an AI response through a selected configured provider.

Inputs:

- prompt: string, required.
- provider: string, required.
- model: string, optional.

Validation:

- Prompt must not be empty.
- Provider must be configured and supported.
- Model must be supported by the selected provider.

Output:

- Provider identifier.
- Model identifier.
- Generated response.
- Usage metadata if available.

Security:

- Credentials must be loaded securely.
- Do not expose secrets in output or logs.

Errors:

- Missing credentials.
- Unsupported provider or model.
- Rate limit exceeded.
- Provider timeout.
- Network failure.

4.6 write_file — Deferred

Purpose: Write content to an approved file.

Inputs:

- path: string, required.
- content: string, required.
- overwrite: boolean, optional.

Requirements:

- Disabled by default in the initial release.
- Must validate the target path.
- Must require explicit authorization.
- Must prevent unauthorized overwrites.
- Must report the result clearly.

4.7 analyze_code — Later Phase

Purpose: Analyze source code and provide structured findings.

Potential inputs:

- path: string, required.
- language: string, optional.

Requirements:

- Respect filesystem permissions.
- Treat source files as untrusted input.
- Return findings without modifying files.

4.8 run_automation — Later Phase

Purpose: Execute a predefined automation workflow.

Potential inputs:

- workflow_id: string, required.
- parameters: object, optional.
- dry_run: boolean, optional.

Requirements:

- Only registered workflows may execute.
- Sensitive actions require approval.
- Dry-run should be supported where practical.
- Unrestricted command execution is prohibited.

5. Standard Response Structure

Successful tool responses should follow a consistent structure appropriate to MCP:

- Success status where applicable.
- Structured result data.
- Clear error information when unsuccessful.

Exact MCP content block formats will follow the selected SDK and protocol version.

6. Standard Error Categories

- INVALID_ARGUMENT
- PERMISSION_DENIED
- RESOURCE_NOT_FOUND
- PROVIDER_ERROR
- RATE_LIMITED
- TIMEOUT
- CONFIGURATION_ERROR
- INTERNAL_ERROR

Errors must not include API keys, tokens, or sensitive filesystem details.

7. Initial Implementation Scope

Version 1 should prioritize:

1. web_search
2. list_files
3. read_file
4. list_providers
5. generate_response

File writing and automation remain deferred until permission and approval controls are tested.

8. Review Requirements

Before implementation:

- Confirm tool names.
- Review input schemas.
- Confirm output structures.
- Confirm permission requirements.
- Identify provider dependencies.
- Add test cases for expected behavior.

9. Status

Status: Proposed — pending technical review.
