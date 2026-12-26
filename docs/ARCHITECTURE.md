Universal MCP Server — System Architecture

1. Purpose

This document describes the proposed high-level architecture of Universal MCP Server.

The architecture separates MCP communication, tool execution, provider integrations, configuration, and security controls.

2. Architecture Overview

The system consists of the following logical layers:

1. MCP Interface Layer
2. Tool Registry and Execution Layer
3. Core Services Layer
4. Provider Adapter Layer
5. Security and Permission Layer
6. Configuration Layer

3. Component Responsibilities

3.1 MCP Interface Layer

Responsibilities:

- Initialize the MCP server.
- Handle client connections.
- Register available tools.
- Receive tool requests.
- Return structured responses.

The selected MCP SDK and transport will be documented after technical evaluation.

3.2 Tool Registry and Execution Layer

Responsibilities:

- Maintain registered tools.
- Validate tool arguments.
- Dispatch requests to the correct handlers.
- Normalize tool responses.
- Handle tool-level errors.

3.3 Core Services Layer

Responsibilities:

- Coordinate application logic.
- Provide shared service interfaces.
- Manage common error handling.
- Coordinate provider and tool operations.

3.4 Provider Adapter Layer

Responsibilities:

- Integrate external AI model providers.
- Normalize provider requests and responses.
- Handle provider-specific errors.
- Manage timeouts and rate limits.

Each provider must have an independent adapter.

3.5 Security and Permission Layer

Responsibilities:

- Validate filesystem access.
- Enforce approved directory boundaries.
- Protect credentials.
- Validate sensitive operations.
- Require approval for restricted actions.

Security checks must be applied before sensitive operations execute.

3.6 Configuration Layer

Responsibilities:

- Load application settings.
- Read provider credentials securely.
- Configure enabled tools.
- Configure approved filesystem locations.
- Validate required configuration.

4. Proposed Request Flow

A typical MCP tool request follows this sequence:

1. MCP client sends a tool request.
2. MCP Interface Layer receives the request.
3. Tool Registry identifies the requested tool.
4. Input validation checks the arguments.
5. Security Layer checks required permissions.
6. The relevant Core Service executes the operation.
7. Provider adapters are called if required.
8. The result is normalized.
9. MCP Interface Layer returns the response.

5. Logical Architecture Diagram

              MCP CLIENT
                  |
                  v
          MCP INTERFACE LAYER
                  |
                  v
        TOOL REGISTRY / EXECUTOR
                  |
          +-------+-------+
          |               |
          v               v
      VALIDATION      SECURITY LAYER
          |               |
          +-------+-------+
                  |
                  v
           CORE SERVICES
                  |
       +----------+----------+
       |          |          |
       v          v          v
    AI MODEL   WEB SEARCH  FILE TOOLS
    ADAPTERS    SERVICE     SERVICE
       |          |          |
       v          v          v
   AI PROVIDERS SEARCH API  APPROVED FILES

6. Initial Provider Strategy

Version 1 will support two selected AI providers.

Provider selection must consider:

- API availability.
- Free-tier availability.
- Documentation quality.
- SDK compatibility.
- Rate limits.
- Reliability.

Final provider choices remain pending research.

7. Filesystem Architecture

File operations must use a restricted filesystem service.

Requirements:

- Configured root directories only.
- Path validation.
- Rejection of unauthorized paths.
- Explicit approval for file modifications.
- No unrestricted filesystem access.

8. Error Handling

Errors must be handled at the appropriate component boundary.

Examples:

- Invalid MCP requests.
- Unknown tools.
- Invalid arguments.
- Provider failures.
- Permission violations.
- Filesystem errors.
- Configuration errors.

Responses must not reveal API keys or sensitive internal information.

9. Extensibility

The architecture should allow:

- Adding new AI providers.
- Registering new MCP tools.
- Adding search providers.
- Extending file operations.
- Introducing additional automation services.

New components should integrate through documented interfaces.

10. Technical Decisions Pending

The following decisions require evaluation before implementation:

- Programming language and supported runtime.
- MCP SDK.
- MCP transport.
- Initial AI providers.
- Web-search provider.
- Configuration format.
- Testing framework.
- Packaging approach.

Record final decisions in "docs/DECISIONS.md".

11. Architecture Status

Status: Proposed — pending technical review.

Both contributors should review this architecture before implementation begins.