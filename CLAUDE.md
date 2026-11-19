# Claude Code instructions

@AGENTS.md

<!--
Maintainers: AGENTS.md is the single source of truth, shared with Codex and other agents.
Keep this file limited to the import above plus Claude Code-specific notes.
When a CLAUDE.md exists, Claude Code reads AGENTS.md only through that import: never remove it.
The fallback note below names the AGENTS.md heading "Authority of this file"; rename both together.
-->

## Claude Code–specific notes

- `AGENTS.md`, imported above, is authoritative. If anything here seems to conflict with it, follow `AGENTS.md`
  and report the conflict. Shared rules belong in `AGENTS.md`, not here, in Claude memory or in `CLAUDE.local.md`.
- Start Claude Code from the repository root. From a subdirectory such as `example/`, Claude Code treats the
  import above as external. Interactive sessions ask once for approval; non-interactive (`-p`) runs skip it.
  If the `## Authority of this file` section of `AGENTS.md` is not in your context, read the repository-root
  `AGENTS.md` before doing anything else.
- Run long commands such as `node scripts/native-ci/lane.cjs …` with the Bash tool's `run_in_background`. Do not
  block the session on them.
- A subagent spawned from your own session counts as part of your self-audit, not as the independent review
  phase.
