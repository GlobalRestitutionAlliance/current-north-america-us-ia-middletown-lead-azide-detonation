# current-north-america-us-ia-middletown-lead-azide-detonation

**Track:** `Current` (Track B) — **Continent:** `north-america` — **Offending nation:** `US` — **Location:** `IA-Middletown` — **Event:** Lead azide controlled detonation, Iowa Army Ammunition Plant (IAAAP), Nov 2026

This repository is the **foundation repo for the GRA current-events track** — the structural twin of `latam-us-cu-cuba-master-litigation` (historical-track foundation), adapted for contemporary administrative/environmental/military litigation. Naming contract v1: see `GlobalRestitutionAlliance/ops-meta-repo-registry`.

## Event (as documented by captured primary sources)

On **2026-11-25 (~9:00 a.m. CST)** the U.S. Army conducted a controlled, mitigated in-place detonation of **68 drums (~5 tons) of degraded lead azide** at IAAAP, Middletown, Iowa, after the material recrystallized and became shock/friction-sensitive (found 2026-03-11). EPA Region 7 issued an **emergency RCRA permit** (RCRA ID 1A7213820445 — the same core ID as the site's 1990 NPL listing and its September-2018 base permit IA7213820445), effective 2026-11-13 and expiring 2027-02-11, authorizing detonation treatment [US-IAA-0008; US-IAA-0159; US-IAA-0163; US-IAA-0165]. The Iowa Environmental Council and Sierra Club sought Eighth Circuit review (No. 26-3374); the court **denied the emergency stay and lifted the administrative stay on 2026-11-23** [US-IAA-0010]. The Government invoked the **RCRA emergency munitions exclusion** to proceed [US-IAA-0021]. FEMA supported relocation of Middletown residents from 2026-11-24 [US-IAA-0005]. EPA and independent University of Iowa IIHR monitoring reported **no detectable lead deposition event** [US-IAA-0003; US-IAA-0013]. **Merits briefing is open**: administrative record due 2026-12-29; petitioners' brief due 2027-01-12 [US-IAA-0018].

Full sourced detail: `00_Master_Knowledge_Base/executive_summary_dossier.md` and `event_chronology.md` (every fact cited to a hashed capture).

## Status

**PENDING_LEGAL_REVIEW.** **215 artifacts** captured, SHA-256 hashed, and indexed (`03_Evidentiary_Exhibits/CITATION_INDEX.csv`, US-IAA-0001..0167): full court record (incl. the opinion captured **directly from the Eighth Circuit's own server**), agency permits/releases, the **Army's NEPA Environmental Assessment + Mitigated FONSI** (IAAAP-EA-2026-01), the **961-page FINAL Emergency Permit Application** (CUI//PRVCY-marked, government-published; mirrored **byte-exact as a split pair** — part1+part2+SPLIT_NOTE with combined SHA-256 documented — per explicit repo-owner directive 2026-12-18; legal review pending before any external reuse), **raw monitoring datasets** (epa.gov/IowaData via ArcGIS REST), **independent third-party data** (NOAA HYSPLIT plume model; community GIS analysis; StoryMaps), **congressional records**, **the exact RCRA emergency-exclusion regulations the Army invoked** (40 C.F.R. §§ 264.1(g)(8)(i)(D), 270.1(c)(3)(i)(D) from eCFR current), **U.S. Code anchors** (42 U.S.C. §§ 6972/6973), **Cold War nuclear-history verification corpus** (ATSDR, ORNL/OSTI, UI FWP, Federal Register SEC designation, Harkin/Grassley records), **Census EJ extract** (Tract 7 vs Tract 8), **post-detonation EPA data releases** (Nov 30 → Dec 2 → Dec 5 "not a lead deposition event"), the **FEMA six-agency joint statement**, and press captures (leads only). Supporting registers: pipeline 176 rows · vector matrix 35 vectors (V-01..V-35) · actors registry 69 (A-01..A-69) · FOIA matrix 25 targets + draft letter package (`02_Discovery_and_Evidentiary/FOIA_DRAFT_REQUEST_LETTERS.md` — DRAFT, not submitted). Forensic analysis: `00_Master_Knowledge_Base/data_analysis_findings.md` (**F-1..F-25**). **Nothing here is `VERIFIED`** — that requires human/legal sign-off per project guardrails. User-reported items remain labeled *user-reported/unverified* in `pipeline/`.

### Session highlights (2026-12-18 intensive; rounds 7–15)

- **NEPA resolved (V-18):** the detonation action went through an **EA + Mitigated FONSI** pathway (CEQ regs + "Department of War NEPA Implementing Procedures (Sept 2026)" + AR 200-1) — not an exemption. Blow-in-Place Alternative 1; COAs eliminated from detailed study; **"public open house conducted 15 October 2026"** recited in the EA [US-IAA-0157/0158].
- **Stay disposition pinned to a second primary source:** opinion captured from `ecf.ca8.uscourts.gov` [US-IAA-0152] — stay **denied**, administrative stay **lifted**; Army's exclusion regs and the § 260.10 "specialist determination" quoted therein [US-IAA-0155/0156] → **open FOIA question: who is the specialist**.
- **Permit lineage documented:** base RCRA permit **IA7213820445 issued Sept 2018**; 2026 emergency permit **effective Nov 13, 2026, expires Feb 11, 2027**, RCRA ID **1A7213820445 = same ID as the 1990 NPL listing**; condition IV.G bars treatment until modeling + public notification complete; issuance-date discrepancy (Nov 13 PDF vs Nov 18 OSC profile) documented [US-IAA-0159/0163/0165].
- **Cold War history verified (V-33 → VERIFIED_PRIMARY_SOURCES):** ~7,000 Line-1 nuclear-assembly workers; 701 DU hydro-shots (1965–73); Mathes Lake BSA campsite; ORNL June-2000 survey answering the Harkin-mandated review; EEOICPA/SEC compensation record [US-IAA-0137..0150]. **New V-35** opened (worker/community illness + compensation — independent claim area, explicitly not conflated).
- **Tract 7 EJ resolved (V-17/V-22):** the memo's carved-out tract (Des Moines Co. 000700: pop 3,140; median HH income $75,750; 11.5% poverty) is **wealthier and less minority than the protected neighbor** (000800: $53,810; 18.7% poverty) — the asymmetric protection list plus the memo's own "widening the Permittee's zone of opportunity" admission stands as the arbitrary-and-capricious exhibit [US-IAA-0167].
- **Post-detonation official record:** Nov 25 FEMA statement (no detectable lead; shelter-in-place lifted) → Nov 30 / Dec 2 data releases → Dec 5 EPA conclusion **"not a lead deposition event"** [US-IAA-0160..0162/0164]. Mass figures reconciled faithfully (AP "4.54 t" vs "~9,700 lb" — same order, not merged).

## Structure (Cuba-parallel, adapted for current events)

```
README.md                              this file
00_Master_Knowledge_Base/              exec summary, chronology, vector matrix, actors registry (all citation-backed)
01_Pleadings_and_Complaints/           drafted pleadings (future work product; court filings are EVIDENCE, not here)
02_Discovery_and_Evidentiary/          foia_matrix.csv (25 targets) + FOIA_DRAFT_REQUEST_LETTERS.md (DRAFT — not submitted) + workups
03_Evidentiary_Exhibits/
  CITATION_INDEX.csv                   215-row evidence index (sha256/bytes/provenance/capture method)
  Immutable_Ledger/                    hashed source artifacts (RECAP + court-server court record, NEPA EA/FONSI, emergency permit + 961-pp application [split mirror], EPA/Army/Iowa/Missouri releases, statutes/regs, Cold War history corpus, NGO/academic, Census extract)
03_Motions_and_Briefs/                 drafted briefs (future work product)
05_Strategic_Doctrines_and_Red_Team/   adversarial/strategy analysis
06_Trial_and_Appellate_Prep/           merits-prep workspace (briefing deadlines tracked)
07_Enforcement_and_Restitution/        enforcement planning (contingent)
99_Archives_and_Manifests/             archives
pipeline/                              source/capture queue (176 rows; statuses per current-events workflow)
VERIFICATION_KEYS/sha256_manifest.txt  repo-wide file hash manifest
Master_Chain_of_Custody_Log.md         custody log (captures; honest statuses - no "Verified Authenticated" claims)
GOVERNANCE.md / LICENSE.md / CONTRIBUTING.md / SECURITY.md
```

Adaptation notes vs. historical foundation: `04_International_Tribunals/` and `04_Weaponized_Pleadings/` are omitted (historical-reparation-specific; this is a domestic administrative/environmental matter). `pipeline/` is added (current-events capture queue defined in `ops-meta-repo-registry` / PIPELINE_PACK current-events workflow).

## Key document map

- **Permit (redacted public PDF):** US-IAA-0008 · **FINAL redacted PDF (scanned):** US-IAA-0159 · **as filed in court:** US-IAA-0028 · **EPA internal approval memo:** US-IAA-0029 · **961-pp application (CUI, split mirror):** US-IAA-0165/0168/0169 (.part1+.part2+SPLIT_NOTE; combined sha256 bbe76b46…) (+text layer 0166)
- **NEPA:** **Army EA IAAAP-EA-2026-01:** US-IAA-0157 · **Mitigated FONSI:** US-IAA-0158
- **Petition:** US-IAA-0015 · **Emergency stay motion (204 pp):** US-IAA-0016 · **Opinion (RECAP PDF):** US-IAA-0010 · **(court-server PDF):** US-IAA-0152 · **(text capture):** US-IAA-0001
- **Emergency-exclusion notice:** US-IAA-0021 · **Exclusion regs (eCFR current):** US-IAA-0155/0156 · **RCRA statutes:** US-IAA-0153/0154
- **Teller decl.:** US-IAA-0022/0023 · **Shirley decl.:** US-IAA-0035 · **Macy decl.:** US-IAA-0027 · **Dec-4 approval memo (OCR):** US-IAA-0079
- **Detonation date-change notice:** US-IAA-0034 · **Permit-modification notice:** US-IAA-0036 · **Trump pause-order (primary):** US-IAA-0100
- **EPA monitoring releases:** US-IAA-0003/0004/0011/0012/0038..0043 · **post-detonation releases:** US-IAA-0160/0161/0162 · **Army advisory/map:** US-IAA-0005/0044 · **FEMA joint statement:** US-IAA-0164 · **EPA OSC profile:** US-IAA-0163
- **Iowa/Missouri state:** US-IAA-0014/0045/0046/0047/0048 · **Independent:** US-IAA-0006/0007/0013/0049 · **AP full recapture:** US-IAA-0151
- **Cold War history corpus (V-33):** US-IAA-0127/0133/0135/0137..0150 · **Tract-7 EJ (V-17/V-22):** US-IAA-0167
- **Docket:** CourtListener docket 75150222 (PACER caseId 116088, 8th Cir. 26-3374) · **AR due 2026-12-29; petitioners' brief 2027-01-12; permit expires 2027-02-11**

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
- ~~Politico + AP News articles~~ — **RESOLVED 2026-12-18:** AP Nov-19 article captured in FULL via browser (US-IAA-0151, closes the truncated 0134 slice); Politico captured earlier (US-IAA-0116).
- ~~Bluesky/Reddit/X community testimony~~ — Bluesky community snapshot captured via signed-in browser (US-IAA-0123); X direct capture remains login-walled (resolved via DVIDS/mirror chain US-IAA-0128..0130).
- EPA public analytical-results services (soil/water): captured but **EMPTY** (US-IAA-0056/0057) — per-sample values not reproducible publicly; FOIA/AR path needed. Note: EPA's Dec-2 release says the IowaData soil set is public — re-query pending.
- ~~USACE FUSRAP CIP 2019 + OU-8 ROD 2011~~ — **RESOLVED 2026-12-18 (round 16):** recovered byte-exact via localhost-bridge technique (browser fetch -> POST to local listener); indexed as US-IAA-0170/0171. CIP corroborates the 701-hydro-shot / ~4,000 kg DU figures in USACE's own words; ROD supplies the OU-8 selected remedy (Alternative 4, Sept 2011).
- **Emergency Permit PDF (US-IAA-0159) is a scan with no text layer** — OCR pass is an open lead; facts currently excerpted from the document face + EPA OSC profile + the application text layer.
- **Census API:** user-provided key works for state-wide wildcard queries; specific-geography queries (`for=county:X`, `for=tract:XXXXXX`) fail on this key tier — workaround documented (US-IAA-0167 metadata). EJScreen percentile cross-check + LEP variables remain open for V-22.
- **CUI governance:** US-IAA-0165/0166 are CUI//PRVCY-marked but government-published; mirrored byte-exact per repo-owner directive with the flag kept: legal review before any distribution beyond this repo. The original May-2026 EPA notice URL remains unlocated (aggregator-only capture US-IAA-0136, WEAK).
- **US-IAA-0165 split mirror:** the 961-pp application (190,783,224 B) exceeds GitHub's 100 MB direct-push limit. Git LFS was attempted 2026-12-18 — object uploads succeeded repeatedly (~20 MB/s), but the LFS **verify** endpoint (lfs.github.com) was unreachable from the capture network (TCP timeouts, 3 attempts × 4 retries). Fallback in force: **byte-exact split pair** (`.part1` 95,000,000 B + `.part2` 95,783,224 B) + `SPLIT_NOTE.md` documenting combined SHA-256 (`bbe76b46811b6d201fdb4558c18ada0e296120b1993eb924a1aaf3d9f505a3ce`), byte ranges, part hashes, and reassembly command. Reassembly was verified byte-for-byte against the original download at split time. Single-file LFS mirror deferred until network conditions allow.
