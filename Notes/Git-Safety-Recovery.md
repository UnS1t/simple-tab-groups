- # Git Safety and Recovery

**Documentation:** See [Documentation Checklist](Documentation-Links.md) for the full required docs and links.

- Work in feature branches: `git checkout -b feature/plugin`.
- Commit frequently with clear messages.
- Use `git stash` for local WIP.
- Recovery tips:
  - `git reflog` to find lost commits.
  - `git cherry-pick` to recover changes.
  - Use `git reset --hard` only when sure.
- Create backup branches before risky rebases: `git branch backup-<date>`.
