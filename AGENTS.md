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

## Design principles

Stop and write down why before violating one. Often the rule holds and the
change needs rework. Sometimes it genuinely needs to flex, which is fine if you
say so out loud. Silently breaking one is not.

1. **Single source of truth for state.** The kit's authoritative state is the
   files in this repository. An installed copy in a target project is a copy,
   never an independent original.
2. **Abstractions earn their place.** Do not add a stage, gate, or config knob
   for a hypothetical need. Every stage an operator must understand is rent
   they pay.
3. **Layers compose, they do not merge.** The spine, the domain skills, and the
   operator's captured process stay distinct. Do not fold a domain skill into
   the spine or hardcode an operator choice into a shared skill.
4. **Cost and safety are first-class.** Gates are checked before the action,
   never bolted on after, never defaulted to off.
5. **Errors fail loud, not silent.** Never swallow a failure and return a
   plausible-looking default.
6. **Backward compatibility by default.** New behavior is opt-in. A breaking
   change is a deliberate, versioned event.
7. **Documentation matches reality.** If a doc and the code disagree, fix one.
8. **Plain language is the product, not a nicety.** The users are not deeply
   technical. Jargon in a user-facing surface is a defect, not a style choice.
9. **The two CLAUDE.md files never cross.** This repo's rules are for building
   the kit. The starter the kit ships is product content. Keep them apart.

## Working methods

- **Decision-first.** Surface every material decision before building.
- **Never merge, tag, or publish unattended.** Those belong to the maintainer.
- **Adversarial review in rounds, not one pass.** Each round re-reviews the
  previous round's fixes.
- **Verify before claiming.** Reproduce a finding before accepting it, whoever
  raised it.
- **A gate without a test that fails when the gate is stripped is not done.**

## Durable memory

The global AGENTS.md (`~/.codex/AGENTS.md`) defines the cross-project memory system. This project's memory slug under `system/memory/` is `bi-toolkit`.

## Git workflow

Feature branch, then PR, then self-review, then merge. `main` is protected: never push to it directly. `/ship` runs the full pipeline (test, changelog, version bump, commit, push, PR).

---

## House style

Standing preferences for anyone working in this repo, human or agent. They live here
because a cloud or remote agent only ever sees this folder: it does not inherit
personal settings from any local machine.

- **Never use em dashes.** Use periods, commas, or parentheses, or restructure the
  sentence. This covers commits, PR bodies, comments, docs, and anything else
  written here.
- **Plain language, no developer jargon.** Define a load-bearing technical term in
  four to eight words right after using it, in the same sentence. Frame a choice by
  what happens if you pick each option, not by what the pattern is called. Never tell
  the maintainer to go read code or a log; read it and summarize in plain English.
- **Lead with the recommendation**, then the trade-off. No preamble, no restating the
  question, no summary of what you just did.
- **State the stakes before changing anything:** which files change, what could break,
  and whether it is reversible. If nothing has changed yet, say so first.
- **Feature branch, then PR, then merge. Never push to `main` directly**, even solo.
  "Commit this" or "ship this" means the PR workflow.
- **Verify before claiming.** Check the source before asserting that something is
  running, configured, or fixed. Type-checking is not evidence that a feature works.
- **No AI-signature vocabulary:** delve, realm, myriad, plethora, leverage, utilize,
  robust, seamless, foster, harness, elevate, underscore, tapestry, testament. Use the
  plain word. No faux-insight openers, no formulaic transitions, no summary
  scaffolding, no hedging.
