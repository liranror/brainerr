# _private

Credentials and anything that must never reach a transcript. Everything in this folder except this README is gitignored.

Two fences keep it out of the model's context:
- `.claude/settings.json` denies the `Read` tool on `_private/`, `credentials.md` and `.env`.
- `scripts/guard-secret-reads.py` (PreToolUse hook) blocks Bash commands that would print those paths.

Sourcing a file into a process stays allowed (`set -a; . <file>; set +a`), so scripts can use the values without the model ever seeing them.

Write pattern: stage the secret in `~/Downloads/`, then one `mv` into this folder.
