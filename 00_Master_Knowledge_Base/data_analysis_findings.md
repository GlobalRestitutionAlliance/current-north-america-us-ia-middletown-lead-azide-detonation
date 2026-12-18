# DATA ANALYSIS & INVESTIGATIVE FINDINGS — IAAAP Lead Azide (2026-12-18)

**Status:** PENDING_LEGAL_REVIEW. Investigative work product — findings are observations from captured artifacts, not legal conclusions. Every fact cites a hashed capture (`US-IAA-00XX`). Press items are LEADS ONLY per CONTRIBUTING.md. Nothing here is `VERIFIED`.

---

## F-1. Raw Xact air-monitoring data vs. "zero detection" narrative (V-29)

**Sources:** US-IAA-0050 (raw Xact layer, 415 records), US-IAA-0004 (EPA air-cassette release), US-IAA-0038/0039 (EPA monitoring releases), US-IAA-0051 (cassette results).

- The public Xact layer covers **2026-11-25 07:00 → 2026-11-27 07:21 CST** (415 records; stations AS01–AS04; units µg/m³).
- **24 readings are non-zero**: 3 pre-detonation (max 0.006259 µg/m³, AS04, 08:40 CST — 20 min before detonation) and **21 within the window EPA described as "30 consecutive hours … reported 0.0 µg/m³ readings"** (US-IAA-0004).
- The largest non-zero reading: **0.010228 µg/m³ at AS04, 11-25 10:00 CST (~1 hour post-detonation)**; next highest 0.009469 (AS04, 10:15). After the 30-hour window: **zero** non-zero readings.
- Context (both directions): every non-zero value is **≤ 1/14th of the 0.15 µg/m³ NAAQS** lead standard; laboratory cassette results were **39/39 "NON DETECT"** (US-IAA-0051); EPA's "0.0" may reflect rounding to one decimal (0.0102 → 0.0), instrument MDL behavior, or a different data subset (the public layer holds only 4 stations of the 43-station registry, US-IAA-0054).
- **Open questions (neutral):** (a) Xact MDL/reporting limits vs. published non-zero values; (b) why AS04 (most non-zero: 13 of 24) — its coordinates are NOT published in any captured layer (registry layer has no geometry); (c) whether AS01–AS04 correspond to cassette locations AS-1–AS-4 (ID-pattern suggests it; unconfirmed); (d) rounding vs. "zero detection" phrasing in releases.
- **Litigation relevance:** credibility/consistency of the monitoring narrative on the merits record; cross-examination material; not an exceedance claim.

## F-2. Xact readings continued after claimed deactivation

**Source:** US-IAA-0050 vs. US-IAA-0004.

- EPA stated Xact units "were deactivated at 3:00 pm CT on Thursday, November 26" (US-IAA-0004).
- The public layer contains **10 records after 11-26 15:00 CST**, running to **11-27 07:21 CST** (~16 h later) — all zeros.
- Open question: logging pipeline vs. instrument power state; or later backfill into the public layer. Neutral discrepancy; document in monitoring-integrity file.

## F-3. EPA public analytical-results services are EMPTY (V-29, transparency)

**Sources:** US-IAA-0056 (soil results service, 0 features), US-IAA-0057 (water results service, 0 features; service name misspelled "Prioirty"), vs. US-IAA-0011/0012/0004 (press releases citing 114 soil samples/57 locations, 64+40 water samples, 61 cassette results/39 locations).

- As of 2026-12-18, EPA's public ArcGIS **results** layers return empty FeatureCollections. The location/flag layers (US-IAA-0052: 61 locations, 57 `Below_Background=Yes`, **4 pending**: SS-D-2-03, SS-D-8-03, SS-D-1-T5, SS-D-3-T5; US-IAA-0053: 77 water locations, no result fields) carry summaries, not values.
- **Consequence:** the numeric findings EPA publicized are **not reproducible from EPA's public data services** — a transparency/records angle (FOIA-IAAAP-006; AR completeness V-12) and an AR-integrity question (what exactly will be filed 12-29?).

## F-4. Soil pending locations have diagnostic naming (V-29)

**Source:** US-IAA-0052.

- The 4 pending locations (`SS-D-2-03`, `SS-D-8-03`, `SS-D-1-T5`, `SS-D-3-T5`) follow different naming (`-D-`, `-T5`) than the 57 resolved ones — plausibly dust-wipe/trench series. If these are the highest-contact or closest-in locations, their pending status matters for the "no deposition" conclusion. **Action:** FOIA/AR request for per-sample values incl. pending locations.

## F-5. EPA internal approval-memo admissions (V-17, V-02)

**Source:** US-IAA-0029 (Ex. 2 approval memo, 11-13-2026, full text staged/mined).

- **Emission Factor 1.00**: modeling "must be calculated using an Emission Factor of 1.00 … assumes **100 percent of lead content will be released** to the ambient air"; EPA/Army experts "agree that this is an **overly conservative** assumption," retained "considering technical uncertainty regarding a quantifiable reduction" — i.e., the conservative modeling choice is explicit, and the permit concedes forecasts "are not necessarily representative of actual conditions" (permit text quoted in opinion).
- **Census Tract 7 carve-out**: the permit's directional deposition-avoidance list (high-population tracts east of the facility) **omits Census Tract 7**; memo: exclusion "narrows the geographic scope of the directional prohibition, **in effect widening the Permittee's zone of opportunity to conduct the detonation**"; rationale: lower density (438.9/sq mi), undeveloped land, **Southeast Iowa Regional Airport**; most-developed part of Tract 7 "directly east of Census Tract 8" so avoiding Tract 8 "would guard against impact to the most populat[ed areas]"; constraints framed as preserving "**sufficient operational flexibility for the Permittee**."
- **Notification mechanics**: succeeding permits noticed "by a legal notice published in the **Hawk Eye newspaper**" (local paper) + AR availability (40 C.F.R. § 270.61(b)(5), § 124.18(c)).
- **Litigation relevance (V-17):** the memo's own words ("widening the Permittee's zone of opportunity," "operational flexibility") are potent arbitrary-and-capricious exhibits — the protection list was drawn to accommodate the Army. Pair with V-22 (EJ: who lives in Tract 7?) and V-05 (military-function exception).

## F-6. Oral permit modifications before/after the detonation (V-14, V-15, V-16)

**Sources:** US-IAA-0036 (modification notice, 12-07-2026, full text mined), US-IAA-0037 (12-04 approval memo — scanned, no text layer; OCR needed).

- Detonation performed "under the terms of the Permit challenged in this case and under **several oral modifications** to the Permit issued under **40 C.F.R. § 270.61(b)(1)**, as documented in the attached approval memorandum."
- Modifications included: **reducing public notification "to a single 24-hour notice prior to the detonation"** — explicitly addressing "the Army's sequential postponements … and substantial public attention … coverage in both national and local media outlets."
- "**On November 25, EPA orally approved modifications to the Permit after the Army performed the controlled detonation**" (based on air sampling + Army observations), and "**orally approved a modification to change the geographic scope of required post-detonation soil and dust wipe sampling**" (original scope → modified scope comparison requires the 12-04 memo; US-IAA-0037 is image-only).
- **Litigation relevance:** strongest procedural cluster surfaced by this investigation — oral amendment of a permit, after-the-fact ratification, notification downgrade, and post-hoc sampling-scope change are classic arbitrary-and-capricious / ultra vires targets on the merits record (stay ruling never reached them).

## F-7. Third-party independent modeling & impact GIS (V-28)

**Sources:** US-IAA-0058 (NOAA HYSPLIT model, j_mayhew1.ssu), US-IAA-0059/0060/0061 (mlhunt_ncc GIS: rivers/streams, hourly plume, soybean acres), US-IAA-0062/0063 (StoryMaps).

- **HYSPLIT run**: independent simulation of the 11-25 detonation using real NOAA HRRR weather, **assumed release 380 kg lead**, 12 hourly air-concentration + 48 deposition layers, **plus Army forecast deposition/plume layers for comparison**. Owner's own banner: "MODELED ESTIMATE. NOT MEASURED DATA." The 380 kg assumption (~8% of the ~4.5–5 t lead-azide mass as Pb) vs. the permit's 100%-release emission factor is a direct comparison hook for merits briefing.
- **mlhunt_ncc package** (modified 12-03..12-06): 64 rivers/streams clipped by the plume; 14 hourly plume snapshots; USDA census soybean × plume tract intersections + per-tract intersection percents — agricultural/waterway damages-theory raw material. **Caveat:** plume-polygon provenance not stated in item metadata — verify before evidentiary use.
- **StoryMaps**: "To Detonate or Not? The choice was not ours." (mlhunt_ncc) and "How about a little LEAD POISONING with your breakfast?" (DemLabs) — community/academic narrative context.

## F-8. Quantity variance across sources (document, don't resolve)

- **9,500 lb**: PBS/AP headline (US-IAA-0065); MoJo Wire caption.
- **~10,000 lb**: UI IIHR page (US-IAA-0013).
- **~5 tons / "nearly five tons"**: Army/court-era reporting (US-IAA-0001/0010 recite 68 drums; press uses tons).
- **Redacted**: the permit's exact mass is redacted (US-IAA-0008: "68 drums of Lead Azide, [Redacted]").
- No captured primary source states an exact mass. Use "68 drums (mass redacted in permit; secondary sources report ~9,500–10,000 lb)" in any drafting.

## F-9. Trump pause order — primary source identified, capture blocked (V-13)

**Sources:** US-IAA-0066 (PBS direct quote), US-IAA-0065/0067/0068/0074/0077 (corroboration), US-IAA-0074 (Wikipedia cites the Truth Social post).

- **Primary source**: Truth Social post `117667060434959655` (truthsocial.com/@realDonaldTrump) — referenced by CNN (US-IAA-0077) and Wikipedia (US-IAA-0074). **Capture BLOCKED** (JS shell via urllib/webfetch/browser 15s navigation wall).
- PBS quotes the order directly: "…have ordered the military not to do so until such time as the 8th Circuit agrees that we can go [forward]…" (US-IAA-0066).
- **Status upgrade:** V-13 moved from USER-REPORTED → PRESS_CORROBORATED_PRIMARY_PENDING. The "Gov-elect Sand sign-off" condition remains user-reported only (no captured source).

## F-10. Oversight activity is live (V-25)

**Sources:** US-IAA-0064 (PBS/AP, 12-01), US-IAA-0071 (NPR), US-IAA-0073 (TIME).

- Lawmakers "called for an investigation into what they described…" (PBS/AP headline + AP copy); Sand called for investigation re transparency (NPR). TIME slug references DOJ. **Action:** identify sponsor letters (Congress), file/track EPA OIG + DoD IG complaints, monitor for announced investigations.

## F-11. Social-platform sweep — BLOCKED (documented attempt)

- Bluesky public API: **403**. Reddit JSON: **blocked** (non-JSON response). Browser (desktop app): navigation timeout (15s commit wall) for bsky.app / old.reddit.com / truthsocial.com. X: requires auth.
- Pipeline row added (status BLOCKED) with retry guidance. Community testimony remains an open collection channel if a desktop browser session becomes available.

## F-12. Press captures blocked (documented)

- **Politico** (403), **AP News** (403) — retry failed with alternate UA/headers/referer. The AP stories are mirrored/cited via PBS (captured) and Wikipedia (captured); loss is minor.

## Analysis hygiene notes

- All raw-data analysis above was computed from the **hashed captures in this repo** (US-IAA-0050..0054), not from live services — re-running queries against EPA services later may return different values (they are live layers); the captures are the fixed reference.
- Station coordinates for AS01–AS04 are not published in any captured layer; distance-to-IAAAP analysis for AS04 (highest non-zero) is **not possible** from captures alone — registry layer (US-IAA-0054) lacks geometry.
- The identical duplicate (agricultural_impact == soybean capture) was deduped with a note in US-IAA-0061's excerpt.
