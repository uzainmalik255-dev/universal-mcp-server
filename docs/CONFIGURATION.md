Configuration Guide

1. Purpose

This document defines how the Universal MCP Server will manage application settings, AI provider configuration, search provider configuration, security options, and environment variables.

The configuration system must be modular, secure, easy to understand, and suitable for different deployment environments.

Provider choices and implementation details remain subject to technical review.

2. Configuration Principles

The configuration system must follow these principles:

- Keep API keys and secrets outside committed configuration files.
- Support multiple AI providers.
- Allow providers to be enabled or disabled independently.
- Validate configuration before starting the server.
- Provide safe default settings.
- Avoid requiring users to modify source code for basic configuration.
- Never expose credentials in logs or error messages.

3. Configuration Sources

The planned configuration sources are:

1. Configuration file — non-sensitive application settings.
2. Environment variables — API keys and deployment-specific values.
3. Internal defaults — safe fallback values.

Environment variables must override corresponding values in the configuration file.

The exact loading mechanism will be finalized during implementation.

4. Example Configuration Structure

The following is a conceptual example, not a finalized runtime schema.

server:
  name: universal-mcp-server
  log_level: INFO

providers:
  default: null
  entries:
    provider_id:
      enabled: false
      model: ""
      api_key_env: PROVIDER_API_KEY

search:
  default: null
  entries:
    search_provider_id:
      enabled: false
      api_key_env: SEARCH_API_KEY

security:
  file_access:
    enabled: true
    read_only: true
    allowed_paths: []

  automation:
    enabled: false
    require_confirmation: true

logging:
  level: INFO
  redact_secrets: true

5. Environment Variables

Environment variables will be used for sensitive credentials and deployment-specific settings.

Planned variable categories:

Variable| Purpose
PROVIDER_API_KEY| AI provider credential
SEARCH_API_KEY| Search provider credential
MCP_LOG_LEVEL| Logging level
MCP_CONFIG_PATH| Configuration file location

Provider-specific variable names will be documented after provider selection.

Never place real API keys in example files or public commits.

6. AI Provider Configuration

Each AI provider configuration should support:

- Provider identifier
- Enabled/disabled status
- Model identifier
- API key environment variable
- Optional API base URL
- Provider-specific settings where required

The system must support multiple configured providers while allowing one provider to be selected as the default.

An unavailable or incorrectly configured provider must produce a clear error.

7. Search Provider Configuration

Search providers must be configured independently from AI providers.

Each search provider should support:

- Provider identifier
- Enabled/disabled status
- API key environment variable
- Optional provider-specific settings

The default search provider must be configurable.

The initial provider selection remains pending research and technical review.

8. Security Configuration

The configuration system must enforce the following safeguards:

- Never store real API keys in Git.
- Never print secrets in logs.
- Restrict file operations to explicitly allowed paths.
- Keep file access read-only by default.
- Keep automation disabled by default.
- Require explicit confirmation for sensitive operations.
- Validate security settings before enabling tools.

9. Validation Requirements

Before server startup, configuration validation should check:

- Required fields are present.
- Values use supported types.
- Provider identifiers are valid.
- Enabled providers have the required credentials.
- Referenced environment variables exist.
- Security settings use supported values.
- Unsupported configuration options are rejected or clearly reported.

Errors should identify the invalid setting without revealing secret values.

10. Example Environment File

A future ".env.example" may contain placeholders:

PROVIDER_API_KEY=your_api_key_here
SEARCH_API_KEY=your_search_api_key_here
MCP_LOG_LEVEL=INFO

This file must never contain real credentials.

The actual ".env" file must be excluded from version control.

11. Pending Technical Decisions

The following decisions require implementation review:

- Final configuration file format.
- Configuration loading library.
- Provider-specific environment variable names.
- Runtime configuration reload support.
- Command-line configuration overrides.
- Final server transport settings.
- Configuration validation library.

These decisions must be recorded in "DECISIONS.md".

12. Acceptance Criteria

The configuration system will be considered ready when:

- Multiple AI providers can be configured.
- Search providers can be configured independently.
- Credentials are loaded securely.
- Environment variables override file settings.
- Invalid configurations produce understandable errors.
- Secrets are never exposed in logs.
- Safe security defaults are enforced.
- Configuration documentation matches the implementation.
