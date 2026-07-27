# Bugbot review guide: bi-toolkit

A kit that standardizes a business-intelligence and data-analysis workflow, the way a development-process kit standardizes shipping code. It ships a staged lifecycle (the "assay loop"), quality gates that fail closed, adversarial review rounds, and a set of data-analysis skills. Mostly shell, installed into a target project by a public one-line command.

**Two things about the audience shape every review here.**

The kit's own maintainer is not a developer. Prioritize correctness over style and say plainly what breaks and where.

The kit's *users* are BI operators who run analytics but are not deeply technical. That is not a footnote, it is the product requirement, and it changes what counts as a defect (see the plain-language invariant below).

## Hard invariants: flag any violation as high severity

**Plain language in operator-facing output is a defect class, not a style preference.** Every string the kit emits to an operator (decision prompts, intake questions, deliverable templates, error messages, skill prompts) must define any technical or statistical term inline in a few words, and frame a choice by its consequence rather than its name. `p-value` unglossed is a bug. "Configure the semantic layer" with no explanation is a bug. Flag a jargon leak in operator-facing text with the same weight as a logic error, because for this product it is one.

Internal text (this repo's own docs, code comments, maintainer-facing output) is exempt. Do not flag jargon there.

**Gates fail closed, and a gate that can be skipped silently is a bug.** No analysis executes without a spec. No deliverable ships without reconciliation to a source of truth, plus adversarial review for high-stakes work. Flag any change that lets a gate be bypassed, downgraded to advisory, or defaulted off. Flag a gate that passes when its input is missing rather than refusing, which is the same failure wearing a friendlier face.

**A gate without a test that fails when the gate is stripped is not done.** Flag new gate logic shipped with a test that would still pass if the gate were removed. That test proves nothing.

**The two CLAUDE.md files must never cross.** This repo's own `CLAUDE.md` is rules for building the kit. `CLAUDE.starter.md` is product content shipped to a BI operator. Flag maintainer-facing build rules leaking into the starter, and flag operator-facing product copy landing in this repo's own file. They have opposite audiences.

**The installer never clobbers operator work.** Re-running it overwrites kit tooling but must never overwrite a target project's own config or `CLAUDE.md`. Flag any change that widens what the installer writes over.

**Audit trail is structural.** Every analysis leaves its spec, the methodology decisions that were ruled, the validation receipt, and the score. Flag a conclusion path that cannot be traced back to its decisions and its source-of-truth check.

**No secrets in code.** Flag any hardcoded key, token, or connection string in source, tests, or fixtures. Analytics work touches real business data; flag committed sample data that looks like real records rather than synthetic fixtures.

## Patterns

**Single source of truth for state.** The kit's authoritative state is the files in this repo. A target project's installed copy is a copy, never an independent original. Flag a change that makes an installed copy authoritative.

**Layers compose, they do not merge.** Three stay distinct: the spine (lifecycle, gates, orchestration), the domain skills, and the operator's own captured process. Flag a domain skill's logic folded into the spine, or an operator-specific choice hardcoded into a shared skill.

**Abstractions earn their place.** Do not add a stage, gate, or config knob for a hypothetical need. Every stage an operator must understand is rent they pay. Flag a new lifecycle stage added speculatively.

**Errors fail loud.** A gate that refuses must say why, in plain language. Flag a swallowed error, and flag a silent pass where a validation mismatch should have stopped the flow. A wrong number shipped weekly is the failure this kit exists to prevent.

**Backward compatibility by default.** An operator who installed the kit keeps working when a new version ships. Flag a breaking change to the install contract or the lifecycle without a changelog callout and an upgrade note.

## Not bugs here: do not flag these

- **Shell rather than a "real" language.** The kit is deliberately shell plus markdown so an operator can read what it does. Do not suggest rewriting it in Python or adding a build step.
- **`bash test/run.sh` rather than a test framework.** That is the suite. Do not suggest pytest, bats, or a runner migration.
- **Verbose operator-facing prose.** Text that reads long or over-explained is usually the plain-language requirement working. Do not flag it as wordy unless it is also unclear.
- **`.claude/` and `.gstack/`** are committed development tooling, not application code.
- **The starter template's `FILL IN` placeholders.** They are the product, not unfinished work.
- **Duplicated-looking guidance between the spine and the skills.** The skills are wrapped domain content with their own lifecycle; some restatement is deliberate so a skill reads standalone.

## House style

- **Never use em dashes.** Periods, commas, or parentheses. Covers commits, PR bodies, comments, and docs.
- **Plain language, no developer jargon**, in review findings too. Define a load-bearing term in a few words right after using it.
- **Lead with the recommendation**, then the trade-off.
- **Verify before claiming.** Reproduce a finding before asserting it.
