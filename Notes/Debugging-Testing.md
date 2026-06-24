- # Debugging and Testing

**Documentation:** See [Documentation Checklist](Documentation-Links.md) for the full required docs and links.

- Load extension unpacked in Firefox/Chrome for live debugging.
- Use `console.*` in background and content scripts.
- Inspect background/service worker via browser extension devtools.
- Automated: write unit tests for shared logic; use `web-ext` for Firefox automation.
- Test cases: permission errors, message timeouts, API contract changes.
