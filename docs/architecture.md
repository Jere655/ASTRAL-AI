# Architecture

## Current status

This document describes project goals, not a verified implementation. The actual architecture will be updated after reviewing the exported source code from Base44.

## Intended components

- **Client application:** the user-facing workspace.
- **Application/backend services:** authentication, application logic, and secure provider communication, if required by the exported architecture.
- **Provider adapters:** a consistent way to communicate with supported AI services.
- **Coding-agent workflow:** staged tasks such as research, planning, audit, implementation, and verification.
- **Execution boundary:** controlled access to project files and command execution, with permissions and confirmation for risky actions.

## Design principles

1. Keep credentials out of client-side source code and public repositories.
2. Apply least-privilege access to files, tools, and commands.
3. Ask for confirmation before destructive or sensitive operations.
4. Make model/provider limitations and errors visible.
5. Test the real exported application before documenting deployment commands.

## To verify after export

- Frontend framework and build command.
- Backend services and hosting requirements.
- Authentication and database implementation.
- Provider integrations and secret storage.
- Agent tool permissions and execution environment.
- Supported platforms and packaging process.
