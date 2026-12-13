# CLAUDE.md — school

Read `AGENTS.md` first: it is the primary instruction file for this
repo. Do not assume another instruction file was auto-loaded. If
anything here conflicts with `AGENTS.md`, surface the conflict instead
of silently weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills discovery: Claude Code skills, if added for this repo, live
  under `.claude/skills/`. The evidence pack shows no such directory
  today, so do not assume repo-local skills exist.
- Memory: repo memory belongs under `.agents/memory/` (see
  `AGENTS.md`); the repo's substantive records are `EVALUATION.md`,
  `FRAMEWORK.md`, and `STUDY-SEED.md` at the root.
- No verification command is named in the evidence beyond the flake
  devShell check in `flake.nix`. Do not present a model's self-report
  as verification — per `AGENTS.md`, correctness lives in the checker
  net.
