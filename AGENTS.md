# AGENTS.md: bi-toolkit

CLAUDE.md is the canonical full version Claude Code reads; this file mirrors the public-safe subset cross-tool agents need. Where the two differ, CLAUDE.md wins.

## What this is

bi-toolkit is a Claude Code kit that standardizes a BI (business intelligence) / data-analysis workflow, the way a dev-process kit standardizes shipping code. It gives a BI team a repeatable operating spine (a staged lifecycle called the "assay loop," fail-closed quality gates, adversarial review rounds, and sub-agents for the legwork) wrapped around a set of data-analysis skills. Its users are BI operators who run analytics but are not deeply technical, so plain-language output is a core requirement, not a nicety. It installs into a fresh project folder via a public one-line install command.

This repo is itself built using the dev-process-kit's `/arc` decision-first build loop: a software project whose product is a workflow kit for other people to install.

## Commands

- **Install into a target project:** `curl -fsSL https://raw.githubusercontent.com/dep0we/bi-toolkit/main/bootstrap.sh | bash` (run in a fresh folder), or `./install.sh /path/to/analysis-project` from a local checkout. The installer is safe to re-run; it overwrites kit tooling but never an operator's own config or `CLAUDE.md`.
- **Test:** `bash test/run.sh` runs the full suite. New gate logic, install behavior, or workflow scripts ship with tests.
- **Everyday loop when using the installed kit:** `/assay intake`, `/assay frame`, `/assay spec`, etc. See the kit's own `/assay help`.

## Key conventions

- **Configure, don't build infrastructure into product logic.** The kit's authoritative state is the files in this repo (lifecycle definitions, skills, workflow scripts, gate scripts). What an operator installs is a copy pulled from here, never an independent original.
- **Two CLAUDE.md files, two audiences, never cross them.** `CLAUDE.md` (this repo's own working agreement) is for developers/AI building the kit. `CLAUDE.starter.md` is the template shipped to BI operators and filled in at their intake. Product copy for operators belongs there and in the skills, not in `CLAUDE.md`.
- **Plain language is a hard requirement, not a style preference.** Every operator-facing string the kit emits (decision prompts, intake questions, deliverable templates, error messages) must define technical or statistical terms inline in a short parenthetical and frame choices by consequence, not jargon. Treat a jargon leak as a defect.
- **Don't add a stage, gate, or config knob for a hypothetical future need.** Add it the second time a real workflow actually needs it.
- **Adversarial review in rounds, not one pass.** Two rounds minimum, more for riskier changes; each round re-reviews the previous round's fixes. "Done" means a clean round, not a round count.
- **Every PR adds its own CHANGELOG bullets** as part of the diff; release notes are taken from it verbatim.

## Durable memory

The global AGENTS.md (`~/.codex/AGENTS.md`) defines the cross-project memory system. This project's memory slug under `system/memory/` is `bi-toolkit`.

## Git workflow

Feature branch, then PR, then self-review, then merge. `main` is protected: never push to it directly. `/ship` runs the full pipeline (test, changelog, version bump, commit, push, PR).
