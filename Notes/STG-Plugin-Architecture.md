- # STG Plugin Architecture

**Documentation:** See [Documentation Checklist](Documentation-Links.md) for the full required docs and links.

- Components:
  - Host (STG core) — exposes APIs and events to plugins.
  - Plugin bootstrap — `background.js` with registration/handshake.
  - Plugin manifest — declares permissions and background scripts.
- Communication patterns:
  - Message bus for commands and events.
  - RPC-style request/response for API calls.
- Security:
  - Limit permissions in `manifest.json`.
  - Validate messages on the host side.
