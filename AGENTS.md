# Slotwise

This project is worked on from several Claude accounts and from Codex. Git history and
HANDOFF.md are the shared memory between them.

- At the start of a session: read HANDOFF.md, run `git log --oneline -15` and `git status`, and
  tell the user in a few lines what changed since the last entry (including uncommitted edits).
- While working: commit at sensible checkpoints with clear messages.
- Before stopping or when the user wraps up: add an entry at the top of HANDOFF.md (done / in
  progress / next / notes, with the tool and account) and commit it.
- Save every generated image/video into this folder; anything left only in a chat is lost.
- Never commit secrets or personal data (see .gitignore). Don't push or add remotes unless asked.
