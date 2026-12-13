# AGENTS.md — school

## What this repo is

School is about coordinated runs of small models working as an
assembly line: multiple copies of the same small model, each holding
one bounded station, with deterministic checkers between stations. In
this estate these groups are called **schools** (of models, as of
fish) — coordinated movement, no central controller beyond the
protocol.

Status per `README.md`: study phase (2026-10-21). Licensed Apache-2.0
(see `LICENSE`).

## What lives here

- Studies and evaluations for school runs: benchmarks, skills, and
  tools assessed before any trial runs.
- Trial records: configurations, station maps, gate results, and the
  honest failure log.
- The first trial workload: image generation for the light-show game
  (prompt stations, variation planning, and scored selection around a
  local image model), gated by the same checker discipline as the rest
  of the estate — flowguard labels, deterministic scoring, and a
  ledgered record.

Top-level files in the evidence: `README.md`, `EVALUATION.md`,
`FRAMEWORK.md`, `STUDY-SEED.md`, `LICENSE`, `flake.nix`, `flake.lock`.

The first deliverable named in the README is an evaluation of
candidate benchmarks, skills, and tools for school runs, assessed the
estate way — fold in, adapt, build from scratch, or skip, with
reasons. That evaluation is `EVALUATION.md`'s role by name; read it
and `FRAMEWORK.md` before proposing trial work.

## Conventions the evidence states

- Correctness lives in the checker net, never in a model's
  self-report.
- Protocol grounding: the estate task market and shared-attention
  design (auction rules R1-R11, MATE ladder) and the night-program
  school-scaling simulation results (per `README.md`).

## Build / run

The evidence shows no code build, test, or run entry points for this
repo. `flake.nix` is a fleet-pin dev environment only: a devShell
whose native input is git, with `checks` building that shell. Do not
invent commands, trial runners, or directory structure beyond what is
listed above.

## Memory and skills

- Repo memory, if present, belongs under `.agents/memory/`; check
  there before starting work.
- Skills slots: `.agents/skills/` for agent skills in this repo's
  layout; the evidence pack shows no repo-local skills directory, so
  look before relying on one. (Skills are among the things this repo
  *evaluates*; that is different from carrying its own skills.)
