Security Policy

1. Purpose

This document defines the security requirements and safeguards for the Universal MCP Server.

The server connects AI providers, search services, file operations, coding assistance, and controlled automation tools. Security must be considered in every module and integration.

The primary goals are:

- Protect user data and API credentials.
- Prevent unauthorized file access.
- Restrict potentially sensitive operations.
- Validate all external inputs.
- Maintain transparency and user control.

2. Security Principles

The project follows these principles:

1. Least privilege — every component receives only the permissions it needs.
2. Secure defaults — potentially sensitive features remain disabled unless explicitly enabled.
3. Defense in depth — multiple safeguards protect important operations.
4. Explicit consent — sensitive actions require user authorization.
5. Data minimization — collect and retain only necessary information.
6. Transparency — security-related errors must be understandable without exposing secrets.

3. API Key and Secret Protection

API credentials must be protected throughout their lifecycle.

Requirements:

- Store credentials in environment variables or an approved secure secret store.
- Never hardcode API keys in source code.
- Never commit real credentials to GitHub.
- Include only placeholder values in example configuration files.
- Redact secrets from application logs and error messages.
- Avoid exposing credentials to AI models or unrelated tools.
- Never return API keys through MCP tool responses.

If a credential is accidentally exposed, the affected credential must be revoked or rotated.

4. File Access Security

File operations must use an explicit permission model.

Default requirements:

- File access is restricted to configured allowed directories.
- Read-only access is the default.
- Paths must be validated before accessing files.
- Path traversal attempts must be rejected.
- Symbolic links must not be allowed to bypass directory restrictions.
- Access to sensitive files and system directories must be denied by default.

File-writing operations must remain disabled until their permission and confirmation mechanisms are implemented and tested.

5. Tool Permission Model

Every MCP tool must declare its required permissions.

Proposed permission categories:

Permission| Description
provider_access| Access configured AI providers
web_search| Perform approved web searches
file_read| Read files in allowed directories
file_write| Modify approved files
code_analysis| Analyze source code
automation| Perform explicitly approved automation

A tool must not perform operations outside its declared permissions.

6. Automation and Execution Safety

Automation features can have significant effects on a user's environment.

Therefore:

- Automation must be disabled by default.
- Sensitive actions require explicit confirmation.
- Arbitrary command execution must not be enabled by default.
- Commands and operations must be validated against an explicit policy.
- Destructive operations must require additional safeguards.
- Tool execution must respect configured permission boundaries.

Automation capabilities will be introduced gradually after security testing.

7. Input Validation

All incoming inputs must be validated before processing.

Validation requirements include:

- Correct data types.
- Required fields.
- Maximum input sizes.
- Supported parameter values.
- Valid file paths.
- Allowed operation types.
- Rejection of malformed or unexpected inputs.

Invalid inputs must produce controlled errors rather than exposing internal implementation details.

8. Provider and External Service Security

External providers and search services must be treated as separate trust boundaries.

Requirements:

- Use HTTPS for supported external API connections.
- Validate provider configuration.
- Handle provider errors safely.
- Apply reasonable request limits.
- Avoid exposing credentials in provider responses.
- Treat external content as untrusted input.
- Never allow external content to override server security policies.

9. Logging and Privacy

Logging must support debugging without unnecessarily collecting sensitive information.

The logging system must:

- Redact API keys and authentication tokens.
- Avoid logging unnecessary personal data.
- Record relevant security failures.
- Avoid storing complete sensitive file contents.
- Use configurable logging levels.
- Keep error messages free of confidential information.

10. Error Handling

Security-related failures must be handled safely.

Examples include:

- Missing credentials.
- Unauthorized tool access.
- Invalid file paths.
- Unsupported operations.
- Provider authentication failures.
- Invalid configuration.
- Resource access violations.

Errors must explain what failed without exposing secrets, internal credentials, or sensitive system information.

11. Dependency and Supply Chain Security

Project dependencies must be managed responsibly.

Requirements:

- Use trusted package sources.
- Avoid unnecessary dependencies.
- Review dependency changes.
- Prefer maintained packages.
- Track important security advisories.
- Keep dependency versions documented.
- Review third-party integrations before adoption.

12. Security Testing

Security testing must cover:

- Credential redaction.
- Configuration validation.
- Permission enforcement.
- File path validation.
- Unauthorized file access.
- Invalid tool inputs.
- Provider authentication failures.
- Automation confirmation requirements.
- Error-message safety.

Security tests must be included in the project's testing strategy.

13. Vulnerability Reporting

Security vulnerabilities should be reported privately to the repository owner rather than publicly exposing sensitive exploit details.

Reports should include:

- A brief description of the issue.
- Affected module or component.
- Potential impact.
- Steps to reproduce safely.
- Suggested mitigation, if known.

The project maintainers should review reports and coordinate fixes before public disclosure.

14. Security Acceptance Criteria

The initial security implementation will be considered acceptable when:

- Credentials are never committed or exposed in logs.
- Configuration validation works correctly.
- File access respects configured directory restrictions.
- Read-only file access is the default.
- Unauthorized tool operations are rejected.
- Automation is disabled by default.
- Sensitive operations require confirmation.
- External inputs are validated.
- Security tests pass.
- Documentation matches the actual implementation.

15. Pending Security Decisions

The following decisions require technical review:

- Final authentication strategy.
- MCP client authorization model.
- Permission enforcement implementation.
- Secure secret storage approach.
- File access sandboxing strategy.
- Rate limiting and abuse prevention.
- Audit logging requirements.
- Security testing tools.

All finalized decisions must be documented in "DECISIONS.md".
