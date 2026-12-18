# current-north-america-us-ia-middletown-lead-azide-detonation

**Track:** `Current` (Track B) — **Continent:** `north-america` — **Offending nation:** `US` — **Location:** `IA-Middletown` — **Event:** Lead azide controlled detonation, Iowa Army Ammunition Plant (IAAAP), Nov 2026

This repository is the **foundation repo for the GRA current-events track** — the structural twin of `latam-us-cu-cuba-master-litigation` (historical-track foundation), adapted for contemporary administrative/environmental/military litigation. Naming contract v1: see `GlobalRestitutionAlliance/ops-meta-repo-registry`.

## Event (as documented by captured primary sources)

On **2026-11-25 (~9:00 a.m. CST)** the U.S. Army conducted a controlled, mitigated in-place detonation of **68 drums (~5 tons) of degraded lead azide** at IAAAP, Middletown, Iowa, after the material recrystallized and became shock/friction-sensitive (found 2026-03-11). EPA Region 7 issued an **emergency RCRA permit** (IA7213820445) on 2026-11-13 authorizing detonation treatment [US-IAA-0008]. The Iowa Environmental Council and Sierra Club sought Eighth Circuit review (No. 26-3374); the court **denied the emergency stay and lifted the administrative stay on 2026-11-23** [US-IAA-0010]. The Government invoked the **RCRA emergency munitions exclusion** to proceed [US-IAA-0021]. FEMA supported relocation of Middletown residents from 2026-11-24 [US-IAA-0005]. EPA and independent University of Iowa IIHR monitoring reported **no detectable lead deposition event** [US-IAA-0003; US-IAA-0013]. **Merits briefing is open**: administrative record due 2026-12-29; petitioners' brief due 2027-01-12 [US-IAA-0018].

Full sourced detail: `00_Master_Knowledge_Base/executive_summary_dossier.md` and `event_chronology.md` (every fact cited to a hashed capture).

## Status

**PENDING_LEGAL_REVIEW.** 114 artifacts captured, SHA-256 hashed, and indexed (`03_Evidentiary_Exhibits/CITATION_INDEX.csv`, US-IAA-0001..0114): full court record, agency permits/releases, **raw monitoring datasets** (epa.gov/IowaData via ArcGIS REST), **independent third-party data** (NOAA HYSPLIT plume model; community GIS ag/waterway-impact analysis; StoryMaps), **congressional records** (Bell/Sorensen 9-signer letter + oversight press), **official social threads** (IDPH/Schakowsky/Kelly via browser capture), **cross-border state pages** (IL EPA/DPH, USDA, Iowa/Missouri), **community testimony** (Reddit threads), and press captures (leads only). Forensic analysis: `00_Master_Knowledge_Base/data_analysis_findings.md` (F-1..F-16). **Nothing here is `VERIFIED`** — that requires human/legal sign-off per project guardrails. User-reported items remain labeled *user-reported/unverified* in `pipeline/`.

## Structure (Cuba-parallel, adapted for current events)

```
README.md                              this file
00_Master_Knowledge_Base/              exec summary, chronology, vector matrix, actors registry (all citation-backed)
01_Pleadings_and_Complaints/           drafted pleadings (future work product; court filings are EVIDENCE, not here)
02_Discovery_and_Evidentiary/          foia_matrix.csv (13 planned requests) + workups
03_Evidentiary_Exhibits/
  CITATION_INDEX.csv                   49-row evidence index (sha256/bytes/provenance/capture method)
  Immutable_Ledger/                    hashed source artifacts (RECAP court record, EPA/Army/Iowa/Missouri releases, NGO/academic)
03_Motions_and_Briefs/                 drafted briefs (future work product)
05_Strategic_Doctrines_and_Red_Team/   adversarial/strategy analysis
06_Trial_and_Appellate_Prep/           merits-prep workspace (briefing deadlines tracked)
07_Enforcement_and_Restitution/        enforcement planning (contingent)
99_Archives_and_Manifests/             archives
pipeline/                              source/capture queue (55 rows; statuses per current-events workflow)
VERIFICATION_KEYS/sha256_manifest.txt  repo-wide file hash manifest
Master_Chain_of_Custody_Log.md         custody log (captures; honest statuses - no "Verified Authenticated" claims)
GOVERNANCE.md / LICENSE.md / CONTRIBUTING.md / SECURITY.md
```

Adaptation notes vs. historical foundation: `04_International_Tribunals/` and `04_Weaponized_Pleadings/` are omitted (historical-reparation-specific; this is a domestic administrative/environmental matter). `pipeline/` is added (current-events capture queue defined in `ops-meta-repo-registry` / PIPELINE_PACK current-events workflow).

## Key document map

- **Permit (redacted public PDF):** US-IAA-0008 · **as filed in court:** US-IAA-0028 · **EPA internal approval memo:** US-IAA-0029
- **Petition:** US-IAA-0015 · **Emergency stay motion (204 pp):** US-IAA-0016 · **Opinion (PDF):** US-IAA-0010 · **(text capture):** US-IAA-0001
- **Emergency-exclusion notice:** US-IAA-0021 · **Teller decl.:** US-IAA-0022/0023 · **Shirley decl.:** US-IAA-0035 · **Macy decl.:** US-IAA-0027
- **Detonation date-change notice:** US-IAA-0034 · **Permit-modification notice:** US-IAA-0036 · **Dec-4 approval memo:** US-IAA-0037
- **EPA monitoring releases:** US-IAA-0003/0004/0011/0012/0038..0043 · **Army advisory/map:** US-IAA-0005/0044
- **Iowa/Missouri state:** US-IAA-0014/0045/0046/0047/0048 · **Independent:** US-IAA-0006/0007/0013/0049
- **Docket:** CourtListener docket 75150222 (PACER caseId 116088, 8th Cir. 26-3374)

## Guardrails (project-wide)

- No fabricated citations, docket IDs, record-group IDs, amounts, or authenticated-evidence claims.
- No `VERIFIED` without a local hashed source artifact + human/legal sign-off.
- Captures default to `PUBLIC_CAPTURE_UNAUTHENTICATED` / `PENDING_LEGAL_REVIEW`.
- **Auth discipline:** pushed with the `GlobalRestitutionAlliance` account only; GRA-only authorship enforced.
- Current-events track is separate from the historical track — no conflation.

## Known capture gaps (tracked in `pipeline/`)

- Federal Register notice: **confirmed absent** via FR API (0 relevant docs, 2026-12-18) — negative finding recorded.
- Army original Nov-15 advisory PDF: **BLOCKED** (api.army.mil bot protection; content quoted in opinion).
- ~~Raw monitoring datasets (epa.gov/IowaData)~~ — **RESOLVED 2026-12-18:** raw layers captured via ArcGIS FeatureServer REST (US-IAA-0050..0055: Xact 415 records, air cassettes 39 locations, soil 61, water 77, stations 43 + viewer config). Water layer notes "remaining data pending" — re-query later.
- Justia opinion PDF: Cloudflare-blocked; captured via CourtListener (US-IAA-0001 text + US-IAA-0010 RECAP PDF).
- Truth Social pause-order post (ID 117667060434959655): BLOCKED (JS shell; browser navigation timeout) — press corroboration captured instead (US-IAA-0065..0068/0074/0077).
- Politico + AP News articles: BLOCKED (403; alternate-UA retries failed) — AP content mirrored via PBS captures.
- Bluesky/Reddit/X community testimony: BLOCKED (API 403/blocked; browser 15s navigation wall) — pipeline row tracks retry.
- EPA public analytical-results services (soil/water): captured but **EMPTY** (US-IAA-0056/0057) — per-sample values not reproducible publicly; FOIA/AR path needed.
