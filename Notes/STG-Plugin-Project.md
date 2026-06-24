- # STG Plugin Project

**Documentation:** See [Documentation Checklist](Documentation-Links.md) for the full required docs and links.

- Purpose: Small plugin ecosystem for Simple Tab Groups (STG).
- Scope: WebExtension plugins interacting with STG via messages and APIs.
- Key concepts:
  - Lightweight background scripts and content scripts.
  - Messaging: `runtime.sendMessage` / `runtime.onMessage`.
  - Manifest v2/v3 considerations.
- Minimal example goal: add a plugin that creates a new group or tab.
