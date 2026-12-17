# current-north-america-us-ia-middletown-lead-azide-detonation

**Track:** `Current` · **Continent:** `north-america` · **Offending nation:** `US` · **Location:** `IA_Middletown` · **Event:** Lead azide detonation, Iowa Army Ammunition Plant (IAAAP)

## Status
**USER-REPORTED / UNVERIFIED.** No source artifacts captured yet. No legal conclusions drawn. Nothing in this repo is `VERIFIED`. Every claim below is a working hypothesis pending primary documents.

## Event (as reported — unverified)
Controlled detonation of roughly 5 tons (68 drums) of degraded lead azide at the Iowa Army Ammunition Plant (IAAAP), Middletown, Iowa, reported executed 2026-11-25 through U.S. Army military/civilian chain of command, with reported EPA emergency permit (2026-11-13) and reported Eighth Circuit clearance of an emergency stay (2026-11-23) after suit by the Iowa Environmental Council and Sierra Club. **These details require primary-source confirmation before any use.**

## Guardrails (project-wide)
- No fabricated citations, docket IDs, record-group IDs, amounts, or authenticated-evidence claims.
- No `VERIFIED` without a local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Auth discipline:** this repo is pushed with the `GlobalRestitutionAlliance` account only.

## Naming contract (v1)
`<track>-<continent>-<offending-nation>-<location>-<event>` — see `GlobalRestitutionAlliance/ops-meta-repo-registry`.

## Structure
```
README.md                          this file
pipeline/                          source/capture queue (CSV)
  current_events_iaap_lead_azide_2026.csv
evidence/                          captured artifacts + citation index
  CITATION_INDEX.csv               header only until captures exist
  Immutable_Ledger/                saved source artifacts (empty until captured)
```

## Pipeline status
See `pipeline/current_events_iaap_lead_azide_2026.csv`. Current rows are `NOT_STARTED` / `MISSING_NEEDS_SOURCE_URL` / `BLOCKED`. Target endpoints: Federal Register / EPA permit, RECAP/PACER dockets (8th Cir. + district), Army/DoD/USACE releases, Iowa DNR, health/environmental monitoring.

## Workflow
1. Capture public record (permit, dockets, releases) → save to `evidence/Immutable_Ledger/`.
2. SHA-256 + append row to `evidence/CITATION_INDEX.csv` (`PENDING_LEGAL_REVIEW`).
3. FOIA matrix per agency/record class.
4. Human/legal review gate before any `VERIFIED` or filing.
