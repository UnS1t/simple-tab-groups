# STG Plugin Project Plan

## Goal
Build a Simple Tab Groups (STG) plugin quickly and safely, using focused learning, Git discipline, and practical testing.

## How to use this file
- Use Obsidian or any note tool to track progress.
- Keep this as your single source of truth.
- Mark sections done as you complete them.

---

## 1. Project setup

### Notes to create
- `STG Plugin Project`
- `STG Plugin Architecture`
- `WebExtension Basics`
- `Minimal JavaScript for Extensions`
- `Git Safety and Recovery`
- `Plugin Implementation Steps`
- `Debugging and Testing`
- `Course Notes`
- `Weekly Progress`
- `Questions / unknowns`

### Initial setup tasks
- [ ] Create an Obsidian vault for `simple-tab-groups`
- [ ] Create the main note with objective, deadlines, and one-week milestones
- [ ] Add tags: `#learning`, `#plugin`, `#git`, `#extension`, `#done`

---

## 2. Understanding the plugin flow

### Read these files
- `plugins/stg-plugin-create-new-group/manifest.json`
- `plugins/stg-plugin-create-new-group/background.js`
- `plugins/modules/utils.js`
- `addon/src/background.js`
- `addon/src/js/constants.js`
- `addon/src/js/messages.js`

### Write a summary
- [ ] How plugin sends `sendExternalMessage`
- [ ] How STG validates plugin
- [ ] Which actions are allowed
- [ ] What `i-am-back` means

---

## 3. Proof-of-concept plugin

### Build steps
- [ ] Duplicate `stg-plugin-create-new-group` into `stg-plugin-your-first`
- [ ] Change manifest ID, name, and title
- [ ] Change the action name and button text
- [ ] Install the plugin temporarily in Firefox
- [ ] Verify the host receives the message
- [ ] Add `console.log()` statements and inspect the extension console

### Document results
- [ ] What worked
- [ ] What failed
- [ ] How it was fixed

---

## 4. JavaScript for extensions

### Topics to learn
- `const` / `let`
- objects and arrays
- functions and arrow functions
- `async` / `await`
- Promises
- `import` / `export` modules
- optional chaining `?.`

### Practice examples
- [ ] Return an object from a function
- [ ] Write an async function with `await`
- [ ] Use `.map()` and `.filter()` on arrays
- [ ] Use destructuring assignment
- [ ] Use optional chaining

### Note to create
- `JavaScript for STG`

---

## 5. WebExtension basics

### Read or review
- MDN `manifest.json`
- MDN `background.js`
- `browser.runtime.sendMessage`
- `browser.runtime.onMessageExternal`
- extension permissions

### Reference note
- [ ] Create `WebExtension Quick Reference`
- [ ] Create a minimal manifest checklist:
  - extension id
  - name/description
  - action
  - permissions
  - background script

### Testing
- [ ] Install, reload, and debug the extension in Firefox
- [ ] Open the extension console and inspect logs

---

## 6. Git discipline

### Core skills
- `git status`
- `git add` / `git commit`
- `git branch`
- `git checkout branch-name`
- `git checkout -- .`
- `git reset --hard HEAD`
- `git diff`
- `git log`
- `git stash`

### Good habits
- [ ] Commit often
- [ ] Use branches for plugin work
- [ ] Keep `main` or `master` as safe
- [ ] Use small, focused commits

### Practice rollback
- [ ] `git checkout -- <file>`
- [ ] `git reset --hard HEAD`
- [ ] `git reflog` if needed

### Notes to create
- `Git: save points`
- `Git: if broken`

---

## 7. Real plugin development

### Build tasks
- [ ] Decide the exact plugin feature
- [ ] Map it to supported STG actions
- [ ] Create a new plugin folder
- [ ] Keep code small and simple
- [ ] Test frequently
- [ ] Document each test case in Obsidian

---

## 8. Debugging and polish

### Tasks
- [ ] Open Firefox debugging for the extension
- [ ] Use `console.log()` messages for state tracking
- [ ] Capture full stack traces on errors
- [ ] Roll back to last working commit if needed
- [ ] Write a short `How it works` note

---

## Weekly schedule

### Week 1
- [ ] Setup notes and Git
- [ ] Read the example plugin and STG host code
- [ ] Build and test proof-of-concept

### Week 2
- [ ] Learn JS basics for the plugin
- [ ] Learn essential WebExtension APIs
- [ ] Finish minimal plugin prototype

### Week 3
- [ ] Build the real STG plugin
- [ ] Test and fix issues
- [ ] Polish and document

### Week 4
- [ ] Final cleanup
- [ ] Write a short project summary
- [ ] Create a backup branch
- [ ] Prepare for deployment

---

## Recommended Udemy courses

### 1. The Complete JavaScript Course 2024: From Zero to Expert! — Jonas Schmedtmann
- Why: best practical course for modern JavaScript and browser code.
- Do:
  - Section 1: Fundamentals
  - Section 2: JavaScript in the Browser
  - Section 3: Asynchronous JavaScript
  - Section 4: Modern JavaScript Modules
  - Section 5: ES6 syntax, `const` / `let`, arrow functions, promises
- Skip:
  - React / Vue sections
  - backend/API sections not needed
  - build tooling / bundler deep details unless they mention modules
  - animation or CSS DOM specifics

### 2. Git Complete: The definitive, step-by-step guide to Git
- Why: Git confidence is your safety net.
- Do:
  - Git basics: `init`, `clone`, `status`, `add`, `commit`
  - Branching and merging
  - `checkout`, `reset`, `revert`
  - `stash`
  - GitHub / remote workflows
- Skip:
  - Git internals and plumbing deeply
  - hooks and advanced submodules
  - Git LFS unless you need large files
  - CI integration details

### 3. Browser Extension Development / Build Firefox Add-ons with WebExtensions
- Why: direct extension knowledge for STG.
- Do:
  - manifest structure
  - background scripts
  - messaging (`runtime.sendMessage`, `onMessageExternal`)
  - permissions
  - install/load testing
  - debugging extension console
- Skip:
  - Chrome-only APIs not supported by Firefox
  - UI-heavy popup design if you only need a background action
  - native messaging unless your plugin uses it
  - advanced packaging specifics

### 4. JavaScript: Understanding the Weird Parts or Modern JavaScript Bootcamp
- Why: cleans up JS mental traps.
- Do:
  - scoping
  - closures
  - `this`
  - async basics
- Skip:
  - outdated syntax
  - DOM-heavy UI sections if you only need background code

### 5. Optional: Practical Web Application Security or Debugging JavaScript
- Why: useful for faster debugging and less fear.
- Do:
  - developer tools debugging
  - console/stack trace reading
  - source maps and breakpoints
- Skip:
  - security topics unrelated to plugin development
  - full web application architecture

---

## Final recommendation
- Focus on the exact STG plugin example, not general development.
- Learn enough JS to understand the code you need.
- Learn enough Git to never lose work.
- Learn enough WebExtension APIs to install and test.
- Commit often and keep the goal narrow.

---

## Implementation checklist
- [ ] Create the plugin plan note in Obsidian
- [ ] Use this file as a working checklist
- [ ] Keep your tasks small and clear
- [ ] Review progress weekly
- [ ] Keep one branch safe and one branch for work
