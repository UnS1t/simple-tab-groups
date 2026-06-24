# Documentation Checklist for STG Plugin Project

This file collects authoritative documentation and links you should read while working on the STG plugin project. Follow the sections in order.

---

## 1) Repository / STG host references (read first)
- STG plugin example(s) in repo: `plugins/stg-plugin-create-new-group/manifest.json` and `plugins/stg-plugin-create-new-group/background.js` (open these files in the workspace).
- STG host runtime and APIs (in-repo): `addon/src/background.js`, `addon/src/js/messages.js`, `plugins/modules/module-runner.js` — inspect these to learn the host <-> plugin message contract.

## 2) WebExtension / Browser extension docs (essential)
- MDN WebExtensions overview: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions
- `manifest.json` reference: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json
- Background scripts and service workers (MV2 vs MV3): https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Background_pages
- Messaging: `runtime.sendMessage` and `runtime.onMessage`: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/sendMessage and https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessage
- External messaging (`onMessageExternal`): https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/API/runtime/onMessageExternal
- Permissions: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/permissions
- Packaging and distribution: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/Distribution
- Firefox `web-ext` tool (testing & packaging): https://extensionworkshop.com/documentation/develop/web-ext-command-reference/

## 3) JavaScript language & modern patterns (essential)
- MDN JavaScript Guide (modern JS): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide
- ES6 modules: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules
- `async` / `await`: https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Async_await
- Promises: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise
- Optional chaining, nullish coalescing: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining

## 4) Git, branching, and recovery (must-read)
- Pro Git book (free): https://git-scm.com/book/en/v2
- Git branching model and workflows: https://www.atlassian.com/git/tutorials/comparing-workflows
- Recovering commits: `git reflog` and `git cherry-pick`: https://git-scm.com/docs/git-reflog and https://git-scm.com/docs/git-cherry-pick
- Stashing and temporary work: https://git-scm.com/docs/git-stash

## 5) Debugging and developer tools (practical)
- Debugging extensions (Firefox): https://extensionworkshop.com/documentation/develop/debugging/ and https://developer.mozilla.org/en-US/docs/Tools about devtools basics
- Console & service worker debugging: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Debugging
- Using `console.*` and persistent logs: https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Logging
- Unit testing JS modules locally: Jest docs (if you use unit tests): https://jestjs.io/docs/getting-started

## 6) Security and permissions (important)
- Content Security Policy (CSP) for extensions: https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP
- Best practices for extension permissions: https://extensionworkshop.com/documentation/publish/permissions-and-privacy/

## 7) Packaging, release, and signing
- Firefox Add-on distribution: https://extensionworkshop.com/documentation/publish/distribution/
- Chrome (if relevant) packaging and manifest differences: https://developer.chrome.com/docs/extensions/mv3/

## 8) Automation and CLI (helpful)
- `web-ext` usage (run, lint, sign, build): https://extensionworkshop.com/documentation/develop/web-ext-command-reference/
- `npm` packaging basics (if you add build tooling): https://docs.npmjs.com/cli/v9/commands/npm-pack

## 9) STG-specific notes and design (repo documents)
- Read the project's top-level README.md and `STG-plugin-plan.md` in the repository root for project goals.
- Look at `plugins/modules` for shared utilities and `plugins/*/manifest.json` examples to mirror.

## 10) Optional learning resources (courses & reading)
- MDN learning area (Web development fundamentals): https://developer.mozilla.org/en-US/docs/Learn
- Udemy course suggestions (paid): search for "Browser Extension Development" and "Modern JavaScript"

---

Follow sequence: 1) repo files, 2) WebExtension docs, 3) JS language pages, 4) Git docs, 5) Debugging & testing, 6) Security, 7) Packaging, 8) Automation tools.

If you want, I can embed direct line-level links from specific repo files into each `Notes/*.md` file (e.g., exact path to `plugins/stg-plugin-create-new-group/background.js`) — tell me to proceed and I'll patch them in.
