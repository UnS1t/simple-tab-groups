- # Minimal JavaScript for Extensions

**Documentation:** See [Documentation Checklist](Documentation-Links.md) for the full required docs and links.

- Keep `background.js` small; export a single `init()`.
- Example: listen for a message and create a tab/group.

Example snippet:

```js
// background.js
browser.runtime.onMessage.addListener((msg, sender) => {
  if (msg && msg.action === 'create-group') {
    // call STG host API or send handshake message
  }
});
```
