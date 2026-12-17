# DECISION-RECORDS-SIMPLE-MODEL-EVERY-REPO-20261217

**Date:** 2026-12-17 · **Decided by:** the operator, first-party, in Claude Code session `2dee4067-43bf-441e-89e5-5d3e701dec18` · In force from the operator's merge of this PR.

## Decision

This repository adopts the simple decision-record model that the operator ratified in `elevana-studio` as HO-DECISION-RECORDS-SIMPLE-MODEL-20261206:

1. A record on `main` is in force and carries no status field. Status lines in existing records are historical. A proposal lives in an open PR or in conversation.
2. A dead record moves to `.hestai/decisions/archive/`. No separate supersede record is needed.
3. Records are plain markdown, edited in normal PRs, existing `.oct.md` records included; an edited `.oct.md` record must still parse. A new file is named with its token in lowercase; the token stays uppercase in the first heading.
4. `submit_governance` may draft a record but is not required.

## Replaces

- HO-RECORDS-YAML-DEFAULT-20261031, archived in this PR.
- In any other record or ADR here, a clause that requires a record to be compiled, written in OCTAVE or quoted YAML, carry a status, be indexed in `MANIFEST.md`, or be amended only through a tool. The rest of those documents stands. The main ones, not a full list:
  - ADR-RFC-ARCH-004 sections 1.1, 1.2 and 1.4, as requirements on new records. They still describe the format the tools read and write.
  - EPIC4-RECORDS-YAML-BATCH-MERGE-AUTHORITY-20261025, the clause that prose mode writes YAML, as a requirement.
  - HO-GOVERNANCE-AMEND-IN-PLACE-20260926, the clause that a tool later takes over amendments from the reviewed PR. Amending in place by PR stands.

## What does not change

- The code. `submit_governance` still writes quoted YAML and updates `MANIFEST.md`, and the readers still read OCTAVE and quoted YAML. Records written that way stay valid.
- What gets a record: product, architecture, security-model and North Star decisions.

## Known gap

Measured 2026-12-17 against `elevana-studio`:

- `lookup_decision` returns `TOKEN_NOT_FOUND` for a plain-markdown record on `main` (HO-DECISION-RECORDS-SIMPLE-MODEL-20261206).
- It returns an archived record as `RATIFIED`, with only the path showing `archive/` (HO-DECISION-RECORD-SHAPE-AND-AMENDMENT-DISCIPLINE-20260909).

Until the readers change, search `.hestai/decisions/` first, then use the lookup tools, and check the path of anything they return. This record is itself invisible to `lookup_decision`.

## Operator's words

Claude Code session `2dee4067-43bf-441e-89e5-5d3e701dec18`, 2026-12-17.

Asked: "Does the 2026-12-06 record ruling apply to every repo? It's filed only in `elevana-studio`. I assumed yes, except where a repo has its own format ruling, as `hestai-context-mcp` does."

> "1. Yes to every repo" (transcript line 408, 05:20:44Z)

Then told that no exceptions were kept for individual repos, and that HO-RECORDS-YAML-DEFAULT-20261031 "is still in force in `hestai-context-mcp` and says the opposite", and asked whether to open the PRs for the ruling.

> "Yes, proceed with those fixes and PRs" (transcript line 452, 05:26:00Z)
