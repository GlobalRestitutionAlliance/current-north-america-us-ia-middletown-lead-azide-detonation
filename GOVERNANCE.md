# GOVERNANCE — Current-Events Foundation Repo

## Track Isolation
This repository belongs to the **current-events track (Track B)** of the Global Restitution Alliance. It is structurally parallel to — but strictly separate from — the historical/reparations track (Track A). No historical-track content, naming, or docket conventions are imported here, and vice versa. Naming contract v1 (`<track>-<continent>-<offending-nation>-<location>-<event>`, lowercase hyphenated) is defined in `GlobalRestitutionAlliance/ops-meta-repo-registry`.

## Custodial Roles (adapted from GRA Maintainer Council)
- **Evidence Custodian:** `03_Evidentiary_Exhibits/` — captures, CITATION_INDEX, Immutable_Ledger, hash integrity.
- **Knowledge Custodian:** `00_Master_Knowledge_Base/` — dossier/chronology/vector/actors; every fact citation-backed.
- **Procedural Counsel:** `01_Pleadings_and_Complaints/`, `03_Motions_and_Briefs/`, `06_Trial_and_Appellate_Prep/` — drafted work product and docket tracking.
- **Discovery Custodian:** `02_Discovery_and_Evidentiary/` — FOIA/records matrix execution.
- **Strategy/Red-Team:** `05_Strategic_Doctrines_and_Red_Team/`.
- **Pipeline Operator:** `pipeline/` — capture queue, statuses, source hunting.

## Verification Protocol (non-negotiable)
1. Every factual assertion in this repo must cite a locally hashed capture (`US-IAA-00XX`) or be explicitly labeled *user-reported/unverified*.
2. Capture statuses: `NOT_STARTED` → `MISSING_NEEDS_SOURCE_URL` / `BLOCKED` → `CAPTURED_PENDING_REVIEW` → `INDEXED_PENDING_REVIEW` → `AUTHENTICATED_PENDING_REVIEW` → `VERIFIED`.
3. `VERIFIED` requires **(a)** a local hashed source artifact **and (b)** human/legal sign-off. Automated capture alone never yields `VERIFIED`.
4. No fabricated citations, docket IDs, record-group IDs, amounts, or authenticated-evidence claims — ever.
5. Docket monitoring: track CourtListener docket 75150222 (8th Cir. 26-3374) for AR filing (due 2026-12-29) and briefing (petitioners' brief due 2027-01-12); re-capture new filings as new `US-IAA-00XX` rows.

## Auth Discipline
- Pushes use the `GlobalRestitutionAlliance` account only; GRA-only authorship (author AND committer) is enforced and verified post-push.
- Persistent `GH_TOKEN`/`GITHUB_TOKEN` user-level env overrides are prohibited (they previously caused account mixing).
- Repository history is single-lineage GRA content; contaminated identities were purged org-wide (see ops ledger).
