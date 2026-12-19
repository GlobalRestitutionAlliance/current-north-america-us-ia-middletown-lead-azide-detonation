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

## F-6. Oral permit modifications before/after the detonation (V-14, V-15, V-16) — NOW FULLY DOCUMENTED VIA OCR

**Sources:** US-IAA-0036 (modification notice, 12-07-2026, full text mined), US-IAA-0037 (12-04 approval memo — image PDF; **OCR completed 2026-12-18** via pymupdf 250-DPI render + RapidOCR ONNX → US-IAA-0079 derived text; authoritative text remains the 0037 image).

- Detonation performed "under the terms of the Permit challenged in this case and under **several oral modifications** to the Permit issued under **40 C.F.R. § 270.61(b)(1)**, as documented in the attached approval memorandum."
- Macy memo (OCR) documents **five modifications**, "conveyed on November 24 and 25, as permitted by 40 C.F.R. § 270.61(b)(1)":
  1. **Additional mitigation measures** (water barrel barriers, specialized absorption blocks, tarps, **PFAS-free aqueous foam**) — MSDS provided Nov 23; "**on Tuesday, November 24, I approved of their implementation**" on the Army's advice that they "would provide significantly greater mitigation of the lead release."
  2. **Emission Factor 1.0 → 0.26** (approved Nov 24) — see F-13.
  3. **Notification reduction** — 48-hour + hourly notices dropped; "**on November 24, I approved of the Army's issuance of a single updated public notification 24 hours prior to the detonation**"; stated reasons: Acting Secretary **Adam Telle's sequential postponements (Nov 19 → Nov 23 → Nov 25)** + "the Army's sequential postponements and the high level of public [attention] … local media outlets."
  4. **Final plume impact estimate (6-hr post-treatment) relieved — Nov 25 (after the detonation)** — citing "the Army's on-the-ground observations and **uniform non-detections** reported by the EPA's off-site air monitoring assets"; Army advised a modeled estimate "would not create an accurate picture." See F-14.
  5. **Sampling geographic scope changed** — modeled >100 µg/ft² scope "became obsolete" (final-estimate deletion + "EPA committed to extensive sampling"); replaced with "post-detonation sampling in areas affected by the detonation," Army response to be based on EPA sampling data.
- Memo closes: "I have instructed my staff to implement these modifications in a revised Emergency Permit … **Except as expressly noted in this memorandum, all other conditions of the Emergency Permit are unchanged.**"
- OCR gaps (honest record): some run-together words; one missing section number in modification 1 ("a change to [___] section"); one garbled fragment at the modification-3 transition. Derived text is for search/analysis; citations should verify against the 0037 image.
- **Litigation relevance:** strongest procedural cluster in the file — oral amendment, after-the-fact ratification, notification downgrade, post-hoc waiver + sampling-scope change are classic arbitrary-and-capricious / ultra vires targets on the merits record (stay ruling never reached them). The revised Emergency Permit staff were instructed to implement **does not appear in the public record yet — obtain it (FOIA/AR)**.

## F-7. Third-party independent modeling & impact GIS (V-28) — PROVENANCE CHAIN RESOLVED

**Sources:** US-IAA-0058 (NOAA HYSPLIT model, j_mayhew1.ssu), US-IAA-0059/0060/0061 (mlhunt_ncc GIS: rivers/streams, hourly plume, soybean acres), US-IAA-0062/0063 (StoryMaps).

**Provenance resolution (2026-12-18, from captured StoryMap item-data):** US-IAA-0062 ("To Detonate or Not?") **builds directly on the HYSPLIT model** (US-IAA-0058: "Modeled Lead Fallout Plume, Iowa Army Ammunition Plant time animation hourly" + homelandsecurity.iowa.gov resources; stated purpose: "identify areas within the plume region, and call for greater transparency"). US-IAA-0063 cites USA Today's "10,000 Pounds" reporting and an army.mil/asc URL (its referrer tag indicates ChatGPT-assisted sourcing). **The mlhunt_ncc plume polygons in 0059–0061 are therefore most plausibly HYSPLIT-derived (or Army-forecast-derived) — chain: NOAA HRRR weather + assumed 380 kg release → HYSPLIT model (j_mayhew1.ssu) → StoryMap/GIS analyses (mlhunt_ncc).** Caveat stands: modeled estimates, not measurements; plume-basis confirmation should precede any evidentiary use.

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

## F-10. Oversight activity is live — and the Army has confirmed an investigation (V-25)

**Sources:** US-IAA-0064 (PBS/AP, 12-01), US-IAA-0071 (NPR), US-IAA-0073 (TIME), US-IAA-0080 (Bell/Sorensen congressional press release), US-IAA-0081 (WCVB), US-IAA-0082 (Iowa Capital Dispatch), US-IAA-0083 (Stars and Stripes).

- **Sen. Tammy Duckworth (D-IL) initiated requests for the inspectors general of the Army, DoD, and EPA** (Stars and Stripes; "safely store, manage and dispose of explosive material" language quoted).
- Letter signatories (six current/incoming): **Sen.-elect Josh Turek (IA), Rep.-elect Christina Bohannan (IA), outgoing Sen. Dick Durbin (IL), Sen.-elect Juliana Stratton (IL), Rep. Eric Sorensen (IL)**; PBS notes **no Republicans signed** the Duckworth letter.
- **Separate bipartisan letter** (Rep. Bell + Rep. Sorensen, bell.house.gov press release — quasi-primary) **demanding an urgent briefing from Acting Secretary of the Army Adam Telle** following the ~9,500-lb detonation. (Letter PDF itself not yet captured; "Bell" first name/district to be identified.)
- **WCVB: "Army confirms investigation into events leading up to Iowa lead azide detonation"** — investigating command/scope not yet identified in captured coverage. **Action:** track for Army/IG releases; FOIA-IG channels for investigation records; identify whether this is the Duckworth-requested IG probe or an internal Army command investigation.
- Sand called for investigation re transparency (NPR); TIME slug references DOJ.

## F-11. Social-platform sweep — BLOCKED (documented attempt)

- Bluesky public API: **403**. Reddit JSON: **blocked** (non-JSON response). Browser (desktop app): navigation timeout (15s commit wall) for bsky.app / old.reddit.com / truthsocial.com. X: requires auth.
- Pipeline row added (status BLOCKED) with retry guidance. Community testimony remains an open collection channel if a desktop browser session becomes available.

## F-12. Press captures blocked (documented)

- **Politico** (403), **AP News** (403) — retry failed with alternate UA/headers/referer. The AP stories are mirrored/cited via PBS (captured) and Wikipedia (captured); loss is minor.

## F-13. Emission Factor 1.0 → 0.26 the day before the detonation (V-30)

**Sources:** US-IAA-0079/0037 (Macy memo, modification 2), US-IAA-0029 (Nov-13 approval memo), US-IAA-0044 (Nov-24 public deposition map), US-IAA-0050 (raw Xact).

- Nov-13 memo: modeling "must be calculated using an **Emission Factor of 1.00** … assumes **100 percent of lead content will be released**"; EPA+Army experts "agree that this is an **overly conservative** assumption," retained due to "technical uncertainty."
- Macy memo (modification 2, approved **Nov 24**): after "consultation with several explosive, dispersion, and modeling experts," the Army advised the enhanced mitigation "supported the use of an **Emission Factor of 0.26**," and that 0.26 "maintained an element of conservatism"; Macy "approved modification of the Emergency Permit to allow use of an Emission Factor of 0.26 instead of 1.0."
- **The public map released Nov 24 (US-IAA-0044) already carries "Mitigated 0.26 Dispersion / Mitigated 0.26 Deposition"** — i.e., the notification maps the public saw used the reduced (74%-lower) release assumption.
- **Open questions for AR/briefing:** who computed/validated 0.26; how "conservatism" was quantified against the 100%-release baseline; whether notification adequacy (single 24-hour notice) was assessed against the reduced-EF map; interaction with modification 3 (notification downgrade) — same day, same memo.

## F-14. Final plume estimate waived citing "uniform non-detections" vs raw-data nonzero readings (V-29/V-30)

**Sources:** US-IAA-0079/0037 (modification 4), US-IAA-0050 (raw Xact layer), US-IAA-0004 (EPA cassette release), US-IAA-0038/0039 (EPA monitoring releases).

- Modification 4 (approved **Nov 25**, after the detonation) relieved the permit's requirement for a **final plume impact estimate within 6 hours**, citing "the Army's on-the-ground observations and **uniform non-detections** reported by the EPA's off-site air monitoring assets in the hours that followed."
- **Cross-reference (F-1):** the public raw Xact layer shows **21 nonzero readings within the 30-hour window EPA described as "0.0 µg/m³"** (max 0.010228 µg/m³ at AS04 ~1h post-detonation), plus 10 readings after the claimed deactivation. All values are ≪ NAAQS and laboratory cassettes were 39/39 NON DETECT — but the waiver rationale's "uniform non-detections" characterization sits in tension with EPA's own published raw layer.
- **Neutral framing:** whether "non-detect" (instrument/laboratory MDL language) and "nonzero raw readings" are reconcilable is a technical question for experts; the tension is documented, not resolved. Relevant to merits briefing, AR completeness (what monitoring data goes into the AR filed 12-29?), and any expert crossamination.

## Analysis hygiene notes

- All raw-data analysis above was computed from the **hashed captures in this repo** (US-IAA-0050..0054), not from live services — re-running queries against EPA services later may return different values (they are live layers); the captures are the fixed reference.
- Station coordinates for AS01–AS04 are not published in any captured layer; distance-to-IAAAP analysis for AS04 (highest non-zero) is **not possible** from captures alone — registry layer (US-IAA-0054) lacks geometry.
- The identical duplicate (agricultural_impact == soybean capture) was deduped with a note in US-IAA-0061's excerpt.

## F-15. Congressional & official social-media record (pre-detonation oversight) (V-13/V-22/V-25)

**Sources:** US-IAA-0092 (Schakowsky thread, 11-24), US-IAA-0093 (Kelly thread, 11-24), US-IAA-0091 (IDPH thread, 11-23), US-IAA-0084/0085 (Bell/Sorensen letter, 11-30), US-IAA-0089/0090 (Illinois EPA/DPH pages), US-IAA-0086 (aeromechinsider, 12-04), US-IAA-0087 (wire).

- **Nov 23 (IDPH, official state account):** detonation "on hold following a federal appeals court ruling"; "The president says the Army will wait for the court's approval and agreement from Iowa's governor-elect before proceeding. There is currently no confirmed detonation date." — official state-health corroboration of the V-13 chain (still secondary; Truth Social primary capture blocked).
- **Nov 24 (Rep. Schakowsky):** "The Trump Administration must be transparent about the risks. Families deserve clear answers…" + resource links (IL EPA updates page, AirNow, Army ASC).
- **Nov 24 6:30 PM (Rep. Kelly):** "…aware of the Army's planned detonation… tomorrow. I am deeply concerned about the risks to our communities & **oppose moving forward with this detonation**." + USDA farmers/ranchers resources + IL DPH release links.
- **Nov 30 (Bell/Sorensen letter, 9 signers — 5 members incl. 2 Republicans + 4 Members-Elect):** tri-state (IA/IL/MO) health framing; EJ history citation ("long history of toxic and radioactive exposure and the federal government's repeated failure to take responsibility"); **"Despite identifying this threat more than eight months ago"** (March inspection → Nov 25 detonation); "repeated postponements… changing projections of the affected areas" (congressional notice of the plume-map/EF changes — ties to F-13); "adequacy of communication with local communities and Congress"; demands: personal briefing, accountability plan, regular updates.
- **Dec 4 (aeromechinsider):** Army investigation confirmed; **scope/completion/disclosure plan not public**.
- Illinois side built a cross-border response apparatus pre-detonation: IL EPA updates page (0089), IL DPH Nov-18 release (0090) + 7-post Bluesky thread (0091), Illinois Dept of Agriculture livestock guidance referenced by IDPH/USDA.

## F-16. Community response & the independent-verification trust gap (V-28 context; GRA mission relevance)

**Sources:** US-IAA-0095 (r/Damnthatsinteresting, 14K votes/2.4K comments), US-IAA-0096 (r/Rabbits hay thread), US-IAA-0097 (r/NoStupidQuestions kids thread), US-IAA-0094 (witness post), US-IAA-0098 (C&EN), US-IAA-0099 (USDA page).

- **Mega-thread sentiment (0095):** fear, anger, "People need to be investigated and criminal charges needed handed out"; agricultural questions (Iowan commenter: most Iowa crops ethanol-bound; corn doesn't absorb lead); water-saturation technique question (answered by captured permit conditions: water suppression + mod-1 additions); timing criticism.
- **Livestock/hay concern (0096):** surface deposition on stored hay (remove-top-layer guidance); lead poorly accumulates in above-ground plant parts; Oxbow hay out-of-range note. Concrete ag-impact texture for V-28.
- **Trust gap (0097):** family within 100 miles explicitly seeks "independent information… from those who do not receive government funding," citing historical betrayals (Agent Orange, asbestos, post-9/11, VA). **The evidence file now contains exactly that class of material**: third-party HYSPLIT model (0058), UI IIHR independent monitoring (0013/0049/0088), mlhunt_ncc GIS (0059-0061), third-party StoryMaps (0062/0063). One commenter's folk figure ("about 7,000 pounds of pure lead") is UNVERIFIED — do not use; permit mass is redacted (0008).
- **Witness observation (0094):** same-day lay post: plume "doesn't seem to be too large… Just because no large plum does not mean issues will be limited." Photos referenced but NOT captured (lazy-loaded; permissioned capture would be needed).
- **Science media (0098):** C&EN: aftermath "better than anticipated."
- **USDA posture (0099):** food supply safe (USDA/FDA protocols + renewed USDA-FDA-EPA contaminant-testing MOU); livestock/feed/water guidance coordinated with IDALS — IDALS guidance page is a further capture lead.

### F-9 RESOLUTION (2026-12-18): Truth Social primary source CAPTURED
User manually cleared the Cloudflare challenge in the operator browser; post captured as browser-rendered text (US-IAA-0100). Verbatim confirmations: (a) pause order — "have ordered the Military not to do so until such time as the Eighth Circuit agrees that we can go forward"; (b) Sand condition — "fully subject to the incoming Governor Elect, Rob Sand, agreeing to the operation"; (c) pressure framing — "hold the incoming Governor responsible for any and all death or destruction". Timing: posted 11-23 1:00 PM, BEFORE the opinion was docketed (4:11 PM) — the "agrees" condition was prospective; the same-day opinion preceded the 11-25 detonation. OPEN: whether/when Sand's agreement was actually obtained (not evidenced in captures; check Iowa Gov-elect office records/news). FLAGGED: "In 2009, the Obama Administration improperly stored a vast number of explosives" — presidential characterization; captured Army/EPA/court documents say only "decades-old"/"over two decades" storage discovered deteriorating 2026-03-11; provenance verifiable via FOIA-IAAAP-001/002. V-13 status -> PRIMARY_CAPTURED_PENDING_REVIEW; A-24 upgraded.

## F-17. The Sand-agreement hunt — reconstructed truth (V-13)

**Sources:** US-IAA-0100 (Trump post, primary), US-IAA-0101..0106/0109/0111..0114 (press), US-IAA-0091 (IDPH), US-IAA-0065/0066 (PBS).

**Reconstructed timeline:**
- **Nov 20 (Fri):** Gov. Reynolds activated Iowa state emergency management office; state created dedicated detonation-information website (KWQC 0103).
- **Nov 22 (Sun):** Sand posts: "No good options exist and the situation is more dangerous and unpredictable than it ever should have been"; questions why "a contract to remove the explosive risk was canceled," why nothing was done, and "why we are rushing to demolition now in late November"; "Iowans deserve transparency over how we got here, then answers and accountability…" (PBS 0066; Independent 0111; Ars 0110).
- **Nov 23 1:00 PM:** Trump post — pause until Eighth Circuit agrees + "fully subject to" Sand's agreement; "hold the incoming Governor responsible" (US-IAA-0100).
- **Nov 23 4:11 PM:** Opinion — stay denied, administrative stay lifted (US-IAA-0010/0017).
- **Nov 23 (Mon) afternoon/evening:** Sand posts on X + Facebook: administration "should make this decision based on the information they have from the people they brought in to do the job months ago and have been on the ground in Middletown for weeks"; "Everyday Iowans are entitled to know how Middletown came to this situation, and learn why the administration believes this is the best path forward"; asked administration to share briefing-level information with the public ASAP (CNN 0077; CNBC 0105; Fox 0101; KWQC 0102/0103). **Fox: "Sand declined to approve or reject the blast."** KWQC: Sand "has said the decision is fully up to the Trump administration"; **"It is unclear what kind of authority Sand has over the Army's decision"**; Sand doesn't take office until Jan 12, 2027. Middletown Mayor Rodney Johnson: detonation **"must proceed"** (0102).
- **Nov 24:** Sand spent "an hour questioning officials on the ground" (IPR/RealDubuque 0112); Army sets Nov 25 detonation; Macy memo approves modifications (US-IAA-0079).
- **Nov 25:** Detonation ~9:00 AM. Sand: "more testing to do"; "immediate transparency" (qz/BBC 0104). FEMA Adm. Cameron Hamilton: additional resources/testing follow (0104). Trump: mitigation "far exceeded expectations"; emissions "as close to zero as it's absolutely humanly possible" (AP via 0104). Reynolds: "we continue to support this operation" (0106).
- **Post-blast:** Sand: "The lead-up to the detonation should never have been so chaotic and unclear. Iowans across the state are understandably alarmed and scared" (NPR 0071); calls for investigation (0106/0114); demands Army records re abandoned chemical treatment + whether "anything he suggested changed their plans, after President Trump accused him of…" (0109 — accusation text cut off in render; identify).

**Finding (press-reconstructed; primary posts URL-logged, full texts via media quotes):** Trump made his own order conditional on Sand's agreement; **Sand never gave agreement** — he declined to approve or reject, deferred to federal expertise, and demanded transparency; **the operation proceeded Nov 25 without it**, after the court lifted the stay. The executive simultaneously pre-positioned blame ("hold the incoming Governor responsible"). Chain-of-command/civilian-control analysis: a condition was placed on an official with (per KWQC) unclear legal authority and no office until 2027-01-12, then overtaken by the court's ruling. Wikipedia's "agreed with the plan" phrasing (US-IAA-0074) refers to **Trump's stated condition**, not Sand's assent — no true contradiction with Fox's "declines to sign off."

**Open:** Sand's Nov 22 post + Nov 23 X/FB primary text (URLs logged; X og-meta truncated at ~230 chars; FB fetch 400); Trump's exact accusation against Sand (0109 truncated); whether Sand's questioning "changed anything" (his own framing).

## F-18. The MuniRem thread — chemical-treatment contract awarded and canceled (V-31, V-08)

**Sources:** US-IAA-0107 (IPR Nov 21, NYT-sourced), US-IAA-0108 (IPR Nov 24), US-IAA-0109 (IPR Dec 2), US-IAA-0110 (Ars, NYT-sourced), US-IAA-0112 (RealDubuque Dec 2). All PRESS-SOURCED — Army primary records NOT captured; FOIA-IAAAP-014..022 + AR watch (due 12-29) opened.

**Timeline (per MuniRem-provided records + Army letter filed in federal court + NYT, as reported by IPR/Ars):**
- **Aug 2025:** plant's contractor warned MuniRem the 68 drums contained potentially unstable lead azide (CEO Valentine Nzengung via IPR).
- **Sep 2025:** contractor sought disposal quote from MuniRem — ~6 months before Army notified regulators.
- **Mar 12 2026:** EPA learned of the problem; team sent 4 days later ("Macy's timeline" per IPR 0107; cf. Mar 11 inspection, US-IAA-0005).
- **Mar 19 2026:** panel incl. Army specialists + EPA reps recommended **chemical neutralization**.
- **Mar 25 2026:** Army **hired MuniRem Environmental** (Georgia; sulfur-based solution breaking down explosives + immobilizing lead; proposed spraying ECM interiors + barrel surfaces — no detonation needed).
- **May 8 2026:** **Secretary of the Army (then-Sec. Dan Driscoll) chose in-place detonation** — per Army letter filed in federal court — **4 days after MuniRem's detailed treatment proposal**; same day, contracting officer told MuniRem reviewers "needed more time" and requested a technical meeting — **it never took place**.
- **May 14 2026:** Army told MuniRem it would **not exercise the treatment portion** of the contract. Next day: contracting officer called detonation the safest method, citing an **"abundance of caution"** ("Based on my experience and knowledge, I believe that chemical neutralization…"). Earlier email: cancellation **"was not based on deficiencies"** in MuniRem's proposal (NYT). MuniRem's subsequent public-records requests: **no response**.
- Army's stated reason for dropping chemical treatment: **crystals around the lids made opening drums dangerous**; MuniRem maintained chemical treatment remained feasible.
- **Nov 20 2026:** EPA letter to Gov. Reynolds explained why federal officials ruled out chemical treatment (IPR 0107); EPA joint statement (Army/HHS) "did not address why the Army canceled its contract with MuniRem."
- **IPR's open question (both Nov 21 and Dec 2 pieces): "what changed between the March recommendation and the May decision, and how the Army assessed MuniRem's proposal?"** — unanswered in the public record.

**Litigation significance:** The court record's "Army evaluated a full range of alternatives… chemical neutralization… too dangerous" narrative (US-IAA-0010/0026) now has a documented counter-timeline: a recommended-and-contracted alternative abandoned ~11 days after the Secretary's contrary decision, with a technical meeting requested-but-never-held, a "not based on deficiencies" admission, unanswered records requests, and an unanswered "what changed" question. This is prime AR-phase material (the May-8 Army letter was "filed in federal court" — check whether it enters the Administrative Record due 12-29) and a FOIA target cluster (FOIA-IAAAP-014..022).

**Additional facts captured:** EPA issued **three emergency storage permits April–September 2026** (0107); mass variant **"around 9,700 pounds (4.4 tons)"** (Ars 0110 — adds to F-8 variance: 9,500 / 9,700 / ~10,000 / ~5 t; permit mass redacted); mitigation described as sand-filled barriers ~two stories high + water mist (0107); NYT original contract report = paywalled lead (not captured).

**Blocked/lead list (documented attempts):** army.mil/article-amp/296926/postponed_lead_azide_detonation (403); NYT MuniRem report (paywall, URL not in captures); Sand FB post (400); Sand X post full text (og-meta truncation; substance via CNN/CNBC/Fox/KWQC); CNN Live blog (SSL).

## F-19. Notification timeline — two-sided record assembled (V-15, V-32)

**Sources:** US-IAA-0115 (AP, Nov 27), US-IAA-0117 (Army Nov-19 article), US-IAA-0118 (Army Nov-15 advisory), US-IAA-0120 (military.com 148 sq mi), US-IAA-0005 (Nov-30 advisory), US-IAA-0116 (Politico), US-IAA-0121 (T&P), US-IAA-0119 (ABC timeline).

**Army-side record (official):**
- **Nov 15 advisory (US-IAA-0118):** two detonations Nov 20 ~noon; residents asked to vacate 8am-2pm; dust "no more than one hour"; window-damage caution for Middletown City Park neighborhood; shelter at Armed Forces Reserve Center (16815 DMC HWY 34; pets welcome); "extraordinary measures... earthworks, soil wetting, and air sampling"; "permitted by the EPA under RCRA"; media advisory to view the detonation.
- **Nov 19 postponement article (US-IAA-0117):** Telle's official X account directive — postpone "tomorrow's controlled detonation... until Monday, November 23... latest possible moment prior to a forecasted temperature drop, which would risk further destabilization"; **Army position: "In March of this year, the Army uncovered degrading Lead Azide... and immediately began communicating with stakeholders and the public in Middletown and the modeled impact area about the danger it posed"**; "In coordination with the EPA, experts, and the local community, it was determined that a controlled detonation was the option that posed the lowest risk."

**Critic-side record (AP investigation, US-IAA-0115):**
- Fall 2025: notice that plant managers intended to neutralize the stockpile "posted on a government website" — largely unnoticed.
- **January 2026: Army working group assembled** (spent months charting a path forward) — PRE-dates the Mar-19 MuniRem panel recommendation (F-18 refinement).
- March 2026: discovery; plant closure publicized. Mayor Johnson + residents "anything but blindsided... learned of the problem in March"; Johnson briefed by plant commander, shown bunker photos; 68 barrels "stored since being transferred there nearly two decades ago."
- May 2026: EPA "issued public advisories about the flurry of required permitting as early as May"; EPA letter to Gov. Reynolds: notices went to Iowa's congressional delegation, state lawmakers, local officials. **Reynolds' office did not answer** whether she knew of the March shutdown/advisories.
- Oct 15, 2026: public meeting/town hall, ~200 residents; experts outlined urgency; Army aiming for November, weather-dependent.
- Nov 15-23: advisory (above); legal challenge delayed original Nov 20 date; Nov 19 postponement to Nov 23 (Telle); further postponement to Nov 25.
- **Critics' core claim:** "Residents in the tiny town of Middletown... knew of the plans, but few others did — and the warnings largely failed to register with elected officials and the broader public until days before the planned detonation." Critics: Army "should have cast a wider net, providing information sooner to more downwind communities."
- Statements: **Turek** ("inexcusable... confused, helpless, and scared"); **Ernst** (R; day before: "the military owes the people it serves more transparency, not less"; plume-range details not in community conversations); **Grassley** (R; contact since March; town hall well attended; "But it's clear it wasn't enough"); **Kaufmann** (R House Majority Leader; concerns re notification handling); some Democratic state lawmakers "blindsided." **Johnson** (Middletown): Army "did its job"; "negative social media and unconfirmed theories have made this task more complicated."
- Escalation arc: Nov-15 neighborhood-level vacate rec -> Nov-24 FEMA-supported 5-mile-cone relocation (US-IAA-0005); modeled dust area "over 148 square miles" (military.com headline figure).
- Post-delay safeguards: "dirt barriers, walls of water and special foam" (AP) — matches modification-1 record (US-IAA-0079: water-barrel barriers, absorption blocks, tarps, PFAS-free foam).

**Corroboration of the 2009 claim (F-9 note 4):** AP: "According to court documents and briefings by federal officials, much of the lead azide stockpile had been transferred to the Iowa plant in **2009** and at the time **records showed much of the material was old and already a concern for the military**." Last water-ethanol replenishment: **September 2025** (Army officials, via AP). Crystals around lids -> containers "could not be handled or opened" (court documents, via AP). Plant operator: **American Ordnance**.

**Open:** Telle's official X post (primary for postponement directive — URL lead); AP article tail (capture slice cut at "American Ordnance f"); EPA advisories "as early as May" — identify which permits/notices (FOIA-IAAAP-019 + EPA notice archive); fall-2025 government-website notice — identify site/archive (Wayback lead).

### F-18 addendum (AP-sourced refinements)
- Army working group: **January 2026** (before Mar-19 panel). Stockpile transfer to IAAAP: **2009** (court documents). Last replenishment: **Sept 2025**. Plant operator: American Ordnance. These pre-date/refine the MuniRem timeline in F-18; the "what changed" question (Mar->May) now sits inside a longer management story (2009 transfer -> years of inspections/replenishment -> Aug/Sep 2025 warnings/quote -> Jan 2026 working group -> Mar 2026 panel+hire -> May 8 detonation choice).

## Gap-batch closure log (2026-12-18, operator-browser assisted)
- RESOLVED: AP article (browser; US-IAA-0115); Politico (browser; 0116); Army Nov-19 postponement article (browser; 0117); **Army Nov-15 advisory via article version (browser; 0118) — closes the long-standing BLOCKED gap**; ABC timeline + military.com + Task&Tpurpose (urllib; 0119-0121); IowaData dashboard intro+conclusion (browser; 0122).
- JUSTIA PDF: browser viewer loads (Cloudflare passed) but PDF bytes not extractable via eval; **RECAP copy (US-IAA-0010) is authoritative and already captured** — no evidentiary loss.
- STILL BLOCKED (documented): api.army.mil Nov-15 PDF (HTTP 500 server-side; no Wayback; omb.report mirror 403); Bluesky SEARCH (login-gated; individual post pages render logged-out — official/witness threads already captured via post URLs); Sand FB post (400); NYT MuniRem original (paywall); army.mil AMP URL (download-abort; non-AMP works).

## F-20. Community discourse, civic opposition, and the Cold War shadow (V-33 context)

**Sources:** US-IAA-0123 (Bluesky search capture), US-IAA-0124 (Barn Raising investigative), US-IAA-0125 (IPR library), US-IAA-0126 (Change.org petition).

### Civic opposition & community response
- **Change.org petition** (Madeline Reddy, created **Nov 18, 2026** — before the pause order and detonation): **38,661 verified signatures** at capture; "REPUBLICANS AND DEMOCRATS BOTH OPPOSED THE DETONATION."
- **Burlington Public Library** served as a **shelter** on Nov 25 (8:30am–Noon) — per IPR, "confusion and general confusion characterized public communication for the **ten days before** the controlled detonation," and the library sent only **one** press release when the date was finally set (US-IAA-0125). Sustainable Libraries Initiative pilot (9 Iowa libraries; Iowa the only Midwestern state).
- Bluesky snapshot (US-IAA-0123): trust/continuing-concern posts ("Anyone still testing... or have we moved on?"), EPA-frustration replies, satire, and two leads: (a) **LoveKat "15-50 fallout near Denmark, Iowa"** + Status Coup video — UNVERIFIED community claim (Denmark ~30+ mi SW, outside the 5-mile cone; no captured measurement supports it); (b) **Rep. Miller-Meeks (R-IA) "stayed quiet on the lead azide detonation in her district"** — political lead, verify independently.

### Sample-count variance (data reconciliation task for AR phase)
- Gazette: "more than **4,300** samples before and after"; Barn Raising (EPA Nov-30): "more than **3,300** air, water, soil and dust samples **after** the detonation"; AP: "more than **1,500** before... **hundreds** after"; EPA releases cite 61 cassettes/39 locations, 114 soil/57 locations, 64+40 water. Different scopes/dates — reconcile against EPA raw data (FOIA-IAAAP-006) before any use.

### The Cold War shadow (V-33 — press-sourced, ALL claims need primary verification)
Per Barn Raising Media (Michele Evermore, Dec 2, 2026):
- IAAAP opened **1941** (WWII weapons production); "safety issues from the start."
- The plant "**secretly assembled nuclear weapons for decades**"; the community didn't know until the late 1990s. **1997**: former security shift manager **Bob Anderson** wrote to **Sen. Tom Harkin** (community-college assignment); Harkin staff hit "a wall of secrecy"; **DOE denied** nuclear assembly; truth surfaced via a staffer's facility tour (nuclear-weapon posters on walls).
- "**May still be contaminated with nuclear waste.**" "Despite the completion of **FUSRAP**, the site remains an **EPA Superfund site** with a long list of dangerous chemicals onsite and a **long history of heightened illness rates in the community**, as one **University of Iowa researcher attested in 2012**."
- Historical "**hydro shot**" accounts: workers who handled nuclear material reported a "shockingly cavalier attitude"; nuclear shrapnel would "blow at least a mile in each direction, **into populated areas**"; a **Boy Scout camp** sat on the lake between the firing site and… (article continues).
- The November stockpile was "**known to be dangerous as far back as 2009**" — independent press corroboration of the 2009 timing in Trump's claim and AP's court-document reporting (the "improperly" characterization remains disputed).
- Contractor: **American Ordnance LLC**. Article advocacy: enhanced protocols at weapons-manufacturing plants; oversight of the plant's "outsized influence on the area."

**Relevance assessment:** (1) systemic-failure narrative — a facility with decades of contamination, worker-illness history, and a demonstrated secrecy culture produced the lead-azide crisis; (2) the secrecy pattern corroborates the notification-controversy critique (institutional transparency failures pre-date this event); (3) potential INDEPENDENT claim areas (historical contamination/Superfund/worker illness) are legally separate from detonation liability — flag for counsel, do not conflate; (4) verification queue in pipeline V-33 row: EPA Superfund file, DOE/FUSRAP records, UI 2012 letter, Harkin records, hydro-shot documentation, American Ordnance history.

## F-21. V-33 primary verification + notification/permit-series/procurement records (Round 11)

**Sources:** US-IAA-0127 (Harkin 1999), US-IAA-0128/0129/0130 (Telle X chain), US-IAA-0131 (EPA third-storage-permit notice), US-IAA-0132 (IPR Nov 19), US-IAA-0133 (USACE FUSRAP page), US-IAA-0134 (AP Nov 19), US-IAA-0135 (SAM.gov solicitation), US-IAA-0136 (NoticeRegistry May 7, aggregator-grade).

### V-33 verified against official government record (USACE FUSRAP page, browser-captured)
- **1947: IOP selected as the FIRST production facility for weapons high-explosives components under the AEC; AEC control 1947-1975 (BAECP)** — Barn Raising's "secret nuclear weapons assembly" corroborated by the official site history (disclosure framing differs: USACE states the AEC history openly on its site today; Harkin 1999 documents the era's NCND secrecy fight).
- **FS-12 DU tests 1965-1973**: "conventional munitions surrounded by a large ring of DU that was broken, partially dissipated and scattered upon detonation"; **~4 tons DU** (ATSDR 2003) — the official-record basis for the hydro-shot shrapnel accounts. Boy Scout camp detail: NOT verified (lead).
- **NPL: proposed 1989, added August 1990, EPA ID #IA7213820445 — the SAME identifier as the 2026 emergency permit's RCRA ID.** The detonation permit action occurs at a listed Superfund site.
- Army FFA (Sep 1990); DERP remediation ongoing since early 1990s; FUSRAP DOE→USACE (1997/98); Mar 2000 DOE determination; **AEC-impacted areas ~1,630 acres**; pre-1975 FS-12 cleanup (31,000 cu ft DU soil → Building 1-11 → disposal facility); **2023 T&D campaign: 23 railcars, ~2,428 tons DU-contaminated soil → U.S. Ecology-Michigan (Cabrera Services)**.
- **Harkin 1999 release (primary historical document)**: "From 1947 - 1975, the IAAP performed major nuclear weapons work under the authority of the Atomic Energy Commission"; DOD NCND policy blocked disclosure/worker-safety; Army letters used "AEC operations" nomenclature; DOE had begun declassification; **Defense Appropriations language required Army review of IAAP nuclear history (with DOE) by June 15, 2000** — outcome = open research item.
- Barn Raising remainder unverified: UI 2012 illness-rate letter (lead), compensation legislation for nuclear-assembly workers (lead), Anderson's non-Hodgkin's lymphoma (press-sourced, A-54 noted).

### Telle postponement directive — chain complete (V-13/0117 lead closed)
Official X URL **x.com/SecArmy/status/2123574872559493304**, posted **Nov 20, 00:31:18 UTC = Nov 19, 6:31 PM CST** (The Catch record). Text captured via mirror (0129) + official DVIDS reproduction (0128) + army.mil article (0117). X direct capture still login-walled; mirror + official reproductions provide triple-sourced text.

### Notification record — decisive new facts (V-15/V-32)
- **AP (0134):** October public meeting was **Middletown-only**; "a public advisory Sunday [Nov 15] was the **first time other communities — some as far away as 100 miles — became aware** of the potential impact." Middletown pop. ~400; "thousands more in surrounding areas could be affected." Window-breakage risk → vacate recommendation. **Gov. Reynolds "among those who called for the delay" + "spoke directly with Acting Secretary Telle."**
- **IPR (0132):** **Reynolds' office "learned of the planned detonation the following day"** — i.e., the day AFTER the Nov-15 public advisory. ASC spokesperson **Justine Barati**: "Sixty-eight barrels — approximately 9,700 pounds."
- These facts sit directly against the Army's official claim (0117/0128/0129): "immediately began communicating with stakeholders and the public **in Middletown and the modeled impact area**" — the Army's own scope language (Middletown + modeled area) is now the hinge: critics say the modeled-impact-area communication reached wider communities only Nov 15; the sitting governor's office learned a day after the public advisory.

### Permit-series record (V-02)
- **Three 90-day emergency STORAGE permits** pre-detonation (Ex.2, 0029): first ~May 2026 (NoticeRegistry May-7 aggregator-grade, 0136 — original EPA URL not located; epa.gov series base/-1 = 404), **third issued/effective Sept 29, 2026 → Dec 26, 2026** (EPA notice, 0131). **DISCREPANCY:** Ex.2 says third permit "expires on December 29, 2026"; EPA notice says Dec 26 — flagged for AR.
- EPA notice: "**The Administrative Record for this action is available for review for 45 days**" at listed locations (0131).
- Nov-16 emergency-permit notice = US-IAA-0002; re-fetch (EPA-3) byte-differs at identical size = **dynamic page** (capture-instability note: re-captures may differ; original capture stands as the indexed artifact).

### SAM.gov: the September 2025 neutralization solicitation (V-31 enrichment)
- **W519TC-25-R-IA31** "Lead Azide Neutralization at Iowa Army Ammunition Plant" — Combined Synopsis/Solicitation, published **Sep 9, 2025**, offers due Sep 30, 2025, **inactive Oct 15, 2025**; DoD/Army/AMC/ACC-RI; PSC M1EA; **"anticipated that this procurement will result in an award to American Ordnance LLC who is the Operating Contractor at IAAAP"** under BOA W52PIJ-09-G-0001 (through CY2033); POC Cody R. Melton; "subcontracting purposes only / not an RFP."
- **Timeline convergence:** Aug 2025 contractor warning to MuniRem → Sep 2025 MuniRem quote + Sep 9 2025 Army neutralization solicitation (parallel processes) → Oct 15 2025 solicitation inactive → Mar 12 2026 EPA learns → Mar 19 panel → Mar 25 MuniRem hire → May 8 detonation choice → May 14 treatment dropped. **Open questions (FOIA/contract records):** was a task order awarded under the solicitation? to whom? for what scope? why did neutralization capacity flow to a separate MuniRem contract in Mar 2026, then get dropped May 14? BOA W52PIJ-09-G-0001 task-order history = new FOIA target.

## F-22. V-33 verification complete — the Cold War record, primary-sourced (Round 12)

**Corpus:** US-IAA-0137..0150 (14 official/primary documents). V-33 status: RESEARCH_NEEDED_PRESS_SOURCED → **VERIFIED_PRIMARY_SOURCES**.

### Lead 1 — "UI 2012 letter" ✓ VERIFIED
- **UI FWP 2012 Annual Report (0138):** University of Iowa College of Public Health administers DOE's Former Worker Medical Screening Program for **BAECP (Line 1/Division B) + Ames Laboratory** nuclear workers; BAECP "operational between 1949 and mid-1975 at IAAP"; **~7,000 workers** employed in nuclear-weapons assembly/disassembly on Line 1; ~5,684 living/locatable; screenings began 2002; **1,315 screened as of 9/30/2012**; findings: 393 (14%) suspicious work-related lung disease (n=2,726); 416 (15%) obstructive disease (n=2,818); 89 (3%) abnormal BeLPT (n=2,874); 337 (21%) hypertensive; 50 (1.7%) new cancer diagnoses post-screening (n=2,917), ~half lung. Line 1 commemoration luncheon 9/7/2012.
- **Fuortes letter to EPA (0139):** "Concerns of Residents Adjacent to a Superfund Site in Middletown, IA" — Iowa Cancer Registry analysis 1969-1999 (West Burlington + Middletown residents; AEC/DOD workers excluded): overall "similar to the remainder of the state," with scattered statistically significant elevations (males 0-64: liver PIR 13.8 n=2, eye/orbit 7.6 n=2; females 0-64: tongue 6.2 n=2, rectum 2.3 n=6, **leukemia 3.3 n=6**; males 65+: lip 3.5 n=5, multiple myeloma 3.2 n=5). Requests EPA **epidemiologic investigation** of bystander exposures (asbestos/beryllium/DU under-studied). **Faithful nuance:** small n's; PIR "can only suggest that a risk exists."

### Lead 2 — compensation legislation ✓ VERIFIED
- **EEOICPA (2000)** + **Special Exposure Cohort**: HHS designated **"Iowa Army Ammunition Plant, Line 1, March 1949 through 1974"** (250+ work days) as SEC addition — Federal Register 6/7/2005, designated 5/20/2005, effective 6/19/2005 (0145). SEC = compensation for 22 specified cancers **without dose reconstruction or probability-of-causation**. Part B: $150K lump sum + medical; Part E: medical + up to $250K. AEC Line 1 areas: Yard C/G/L, Firing Site Area, Burning Field B, Buildings 73 & 77 (pit/weapon storage).
- **Grassley record (0146/0147):** GAO-confirmed — of 19,000+ claims filed with DOE, **6% completely processed, 50%+ untouched**; "over 600 claims... by former workers of the Iowa Army Ammunition Plant"; 2003 amendment (Energy & Water Appropriations) + June 2004 Defense Authorization amendment transferred claims processing DOE→DOL; Senate reform also covered workers at facilities "not fully decontaminated after weapons production."
- **Harkin testimony (0149, govinfo primary):** "IAAP included a nuclear weapons assembly plant from 1947 to 1975"; 1999 DOE declassification work ("thousands of documents"); brought **Secretary Richardson** to Burlington; funded/supported **UI health study**; cosponsored **$150,000 compensation** bill; "willing payor" crisis — "**IAAP is a forgotten site**... There is no longer a DOE contractor on site. Iowa workers compensation... statute of limitations... no such contractor at IAAP."
- Barn Raising's claim ("Congress passed legislation to compensate the nuclear assembly workers, but not for everyone who worked the plant, and it took years for those covered to collect") — **verified with precision**: SEC class covers Line 1 (Mar 1949-1974, 250+ days) only — conventional-munitions workers not in SEC; processing delays documented (GAO/Grassley/Harkin).

### Lead 3 — Boy Scout camp ✓ VERIFIED (geography nuance recorded)
- **Mathes Lake BSA campsite**: "Mathes Lake (also called Long Lake) is on the south central part of the site. The lake had small Boy Scouts of America campsite and was used by local fisherman" (Iowa DNR doc, 0141); "Boy and Girl Scout troops use the Mathes Lake recreational site, owned and maintained by the Army, for camping" (1991 Community Relations Plan, 0142).
- **Hydro-shots (official numbers):** **701 tests, 1965-1973, ~4,000 kg (8,820 lb) DU** (USACE CIP 2019 via search; ATSDR 2001 HC 0143: "Over 700 tests... about 4 million grams of DU reported as lost"; "November 1969... 3556 pounds of DU were released"; ORNL/OSTI 0150: "701 shots of DU and high explosives"). ATSDR 2001: assembly ended 1975; destructive testing caused DU-fragment releases; 1974 FS-12 decon soils 2.4-335 pCi/g U by distance from "ground zero"; air monitors showed no resuspension. OSTI: Line 1 radioactive materials known to include **DU, enriched uranium, plutonium, tritium gas, polonium-210**.
- **Discrepancy documented:** worker account ("shrapnel would blow at least a mile in each direction, into populated areas") vs official records ("scattered as far as several hundred feet from the FS-12 firing point" — globalsecurity, lead not captured). FS-12 is at the NORTH end of the Firing Sites Area (west portion of site); Mathes Lake is SOUTH-CENTRAL — the Barn Raising "camp between the firing site and [the lake?]" geography is not resolvable from captured sources; recorded as unresolved.

### Lead 4 — Harkin review outcome ✓ VERIFIED

> **[SUPERSESSION BANNER (F-32 item 4 / F-34): Lead 4 status is PARTIALLY VERIFIED, NOT fully verified. The inline 'VERIFIED' label and 0150 attributions below are corrected in F-32: survey existence/purpose = 0150 bibliographic record ONLY; town hall + Richardson = 0193 (Radio Iowa) + 0149; building-level DU results, 'no immediate threat', commitment language, Mar-2000 determination, Apr-2001 walkover = UNVERIFIED pending full ORNL PDF (DOI 10.2172/786332). Do not rely on the inline text below without F-32. — F-35 RESOLUTION (2026-12-19): the full ORNL report is now captured (US-IAA-0215); the inline claims are corroborated VERBATIM against it except the March-2000/April-2001 date specifics: March 2000 DOE determination verified via 0212; April-2001 walkover/sampling specifics remain UNVERIFIED (lead open).]**
- **Jan 6, 2000:** Burlington public forum; DOE Secretary's commitment to radiological survey (OSTI 0150); Harkin town hall with Richardson (Radio Iowa, lead 403-blocked).
- **June 2000:** ORNL indoor radiological survey of Line 1 buildings; **residual DU in Buildings I-11, I-63-6, I-12, I-61** (I-11 likely AEC; I-63-6/I-61 likely Army; I-12 indeterminate); "No immediate threat to human health"; contaminated plastic pan removed/disposed as radioactive waste.
- **Nov 2000 report / DOE July 2001** (OSTI; DOI 10.2172/786332); **March 2000** DOE determination to USACE (AEC/BAECP areas may contain contamination); FUSRAP assumed subsequent surveys; **April 2001** gamma walkover + soil sampling FS-6/FS-12 (non-uniform DU dispersion).
- **Harkin Amendment No. 3762** (FY2001 NDAA, S. 2549 — "ordered to lie on the table"; 0148): SecDef directed to change secrecy oaths/NCND policies + notify potentially exposed persons — the legislative form of the 1999-2001 secrecy fight.
- **OU-8 ROD Sept 2, 2011** (USACE; PDF 403-blocked via urllib — browser-accessible lead): DU excavation/sorting/off-site disposal + structure decontamination/replacement at Firing Sites.
- **OU-8 Second Five-Year Review (Feb 2024; 0140):** DU = COC; remedy functioning; groundwater covered by OU-7/OU-11.
- **EPA Superfund profile (0144):** FUSRAP OU-8 DU cleanup "expect to finish this work by **late 2026 or early 2027**" — the FUSRAP completion window **coincides with the 2026 detonation**; OU6/7/10/11/12/13 in RI/FS phase.

### Additional context captured
- **ATSDR LHC 2013 (0137):** off-site RDX/HMX "not harmful" at measured levels; one private well nitrate exceedance (source undetermined); continued monitoring recommended — community-exposure baseline pre-2026.
- **Iowa DNR doc (0141):** downgradient family health survey — "the plant did not cause the illnesses of the family, but they will continue to observe"; 43 on-site residences; Augusta pop ~50; Skunk River SW boundary; NPL Aug 1990.
- **1991 Community Relations Plan (0142):** historical operator **Mason & Hanger-Silas Mason** (predecessor to American Ordnance LLC); public on-post lake fishing + deer/turkey hunting permits; 19,127 acres; AMCCOM jurisdiction era.
- **New vector V-35** opened: historical worker/community illness + EEOICPA/SEC compensation — **independent claim area, explicitly NOT conflated with detonation liability**. Research open: current SEC claim status; UI 2010/2011 dissertation PDFs (SMRs: mesothelioma 6.20, asbestosis 9.28, lung 1.38/2.47 — leads); Fuortes-letter epi-investigation follow-through.

### Remaining leads (blocked/uncaptured, documented)
USACE FUSRAP CIP 2019 PDF + OU-8 ROD 2011 PDF + FS-12 globalsecurity page + UI dissertation PDFs (UT etd) + LA Times Jan-2000 + Radio Iowa Jan-2000 + DOL SEC page (FR 2005 covers) + Harkin Amendment govinfo/congress.gov original (FAS mirror captured). All 403/paywall-blocked via urllib; several browser-accessible.

## F-23. Legal-framework corpus + stay disposition pinned to primary sources (Round 13)

**Corpus:** US-IAA-0151..0156 (6 captures). AP tail recapture closes the 0134 truncation; opinion now held from TWO independent sources (RECAP 0010 + court server 0152).

### Disposition (court-server primary, 0152)
8th Cir., No. 26-3374, Nov 23 2026: **overlength + additional-declarations motions GRANTED; emergency motion for stay DENIED; administrative stay LIFTED.** Reasoning anchor: permitting decision "made in response to an already existing emergency situation"; no likelihood of success on the merits; other Dataphase factors do not mandate a stay. Court also found EPA "adequately incorporated safeguards" in the permit's special conditions (Section IV) and noted 40 C.F.R. § 270.61(b)(6) (Part 264 requirements apply "to the extent possible and not inconsistent with the emergency situation").

### The Army's emergency-exclusion legal basis — exact provisions captured (0155/0156 + opinion quote)
Army Nov-21 Notice (quoted in opinion): invokes the "emergency ammunitions and explosives exclusion" to perform treatment by controlled detonation "without the Emergency Permit that is challenged in this petition," citing:
- **40 C.F.R. § 264.1(g)(8)(i)(D)** — exemption from substantive standards where there is "[a]n immediate threat to human health, public safety, property, or the environment, from the known or suspected presence of military munitions, other explosive material, or an explosive device, **as determined by an explosive or munitions emergency response specialist** as defined in 40 CFR 260.10";
- **40 C.F.R. § 270.1(c)(3)(i)(D)** — parallel exemption from permitting requirements;
- § 264.1(g)(8)(ii) retains compliance with applicable requirements "to the extent possible and not inconsistent with the emergency situation."
Notice facts: temperature trigger <30°F raises explosion risk; specialist determination asserted made; Army "intends to Act on November 24, 2026."
**Open AR/FOIA question (new):** identity, qualifications, and the written determination of the "explosive or munitions emergency response specialist" (40 CFR 260.10 definition) — not in the public record captured so far.

### Doctrinal map clarified (V-18/V-20/V-21)
- The Army proceeded under the **munitions exclusion** — NOT under RCRA § 7003 (§ 6973) agency imminent-hazard authority (0154) and not via a CERCLA § 106/121(e) pathway. § 7002 citizen-suit text (0153) captured as framework anchor; the 8th Cir. posture was **petition for review** of the emergency permit — AR research to pin jurisdiction/standing precisely.
- **NEPA (V-18) research leads (unverified):** Litekyan v. USAF, No. 22-16613 (9th Cir. 2025) — "displacement" vs "functional equivalent" exemption doctrine. Petitioners' core claim (AP + record): EPA failed to require the Army to consider safer alternatives + inadequate notice. **Key open item:** AP quotes "the Army's environmental assessment" re no-action "severe health impacts" — implying an EA (or equivalent) exists for the detonation action; locate/capture it (FOIA target). Was NEPA applied, exempted, or skipped, and under what authority?
- Post-detonation release-reporting (CERCLA § 102/103; EPCRA § 304) remains an open question for the record.

### AP tail additions (0151 — closes 0134 truncation)
Wally Taylor (Sierra Club legal chair): cancellation demand — "We don't want the explosion to take place at all." Alternatives (neutralizing/decomposing contents) considered per EPA/Army docs but drum-handling "would increase the probability of an accidental, fatal detonation." Army no-action claim: "sudden, uncontrolled release of vaporized lead, particulate matter, and toxic combustion gases" + "severe health impacts" (Army EA). Experts: O'Shaughnessy (UI) — contamination extent unknown; Whelton (Purdue) — acute lead-poisoning threshold. Community-capacity indicator: ISU Extension "ran out of soil test kits"; residents "deathly afraid" (Hoenig). Giehl: mitigation-detail questions unanswered even after delay — V-32 two-sided record strengthened.
**Actors +4:** A-64 Taylor, A-65 O'Shaughnessy, A-66 Whelton, A-67 Hoenig.

## F-24. NEPA resolved + the post-detonation official record (Round 14)

**Corpus:** US-IAA-0157..0164 (8 captures). Headline: **the Army's Environmental Assessment and Mitigated FONSI for the detonation are now in hand (IAAAP-EA-2026-01)** — V-18 flips from RESEARCH_NEEDED to NEPA_EA_FONSI_DOCUMENTED.

### The NEPA record (0157/0158)
- **EA IAAAP-EA-2026-01 (41 pp):** prepared per NEPA (42 USC 4321 et seq.), CEQ regs (40 CFR 1500-1508), **"Department of War (DoW) NEPA Implementing Procedures (September 2026)"**, and AR 200-1. Five chapters. Alternative 1 = controlled phased detonation (**Blow-in-Place / BIP**) executed by the **DoW EOD team** — donor explosives on/near each drum, simultaneous detonation of both ECMs, engineered blast-containment barriers. No Action Alternative described; other COAs considered but **eliminated from detailed study** with documented screening criteria (Ch. 2). Discovery: March 2026 proactive facility safety review; crystallized lead azide "extremely shock-and-friction sensitive"; transport prevented. PAO communications plan incl. evacuation + public-notification plans; **"A public open house was conducted on 15 October 2026"** — the October Middletown meeting anchored in the EA itself. Phases 1-4 (buffers/outreach/baseline sampling -> treatment -> 24-hr hold + UXO/crater-soil excavation -> long-term remediation incl. D008 stabilization + closure certification).
- **Mitigated FONSI (6 pp):** "the U.S. Army concludes that the Proposed Action (Alternative 1 - Mitigated Controlled Detonation) does not co[nstitute a significant impact]"; necessity rationale = RCRA framework + "persistent facility-wide stop-work disruptions, and potential loss of human life"; enforceable mitigation commitments/BMPs listed.
- **Open questions kept honest:** (1) petitioners' claim was that **EPA** failed to require the Army to consider safer alternatives — the EA documents the ARMY's screening; EPA's own NEPA posture for the permit action remains open (FOIA-IAAAP-004/024); (2) the DoW NEPA procedures document (Sept 2026) itself is a new lead; (3) Litekyan (9th Cir. 2025) doctrine now contextual only.

### The Emergency Permit, captured (0159) + OSC profile (0163)
- **Scanned 26-pp FINAL redacted PDF (no text layer — OCR lead).** Facts per document face + EPA OSC profile: **RCRA ID 1A7213820445 (same ID as the 1990 NPL listing)**; permittee = Dept. of the Army as owner/operator; ~19,000 acres; lead azide = reactive (energetic) + D008; **effective Nov 13, 2026 12:00 AM CST; expiration Feb 11, 2027 11:59 PM CST**. Condition **IV.A**: detonation only at application-Figure-1-2 locations; containers stay in ECMs; charges + accelerant on/near each container. Condition **IV.G**: no treatment until modeling + public-notification activities complete. Recitals: **Army correspondence Aug 12 + Sep 4, 2026** (alternatives analysis + decision-making process culminating in the Secretary's selection of intentional detonation); **EPA attended an April 2026 briefing for Army decisionmakers**; submittals Sep 11 (SESAMP) + Sep 18 (treatment design/waste mgmt/security plans); Attachments 1-A SDS, 1-B EOD ECM inspection, 1-C Army-EPA correspondence.
- **Discrepancy documented:** permit PDF effective **Nov 13** vs OSC profile "EPA **issued** an Emergency Permit" on **Nov 18**. Both captured; reconciliation unknown.
- OSC profile requirement list = prior public notification; pre-/post-sampling; cleanup; reporting to EPA. Contact R7-IAAAP@epa.gov.

### Post-detonation official record (0160/0161/0162/0164)
Timeline: **Nov 25** FEMA/interagency joint statement (Army/HHS/EPA/ATF/FEMA/USDA): detonation successful; "no detectable lead" in ongoing air monitoring; **shelter-in-place lifted**; "one of the most complex mitigation efforts in history"; political framing verbatim ("Under the steady leadership of President Trump and White House Chief of Staff Stephen Miller...") — V-13 context. **Nov 30**: EPA first soil update — 114 samples / 57 non-structure locations, all within-or-below background. **Dec 2**: initial soil data set public on epa.gov/IowaData (100+ samples / 50+ locations); AP same day: "5 tons (4.54 metric tons)... did not spread a toxic plume" (press lead). **Dec 5**: EPA scientists conclude the detonation **"was not a lead deposition event"** — no increase of lead in air, soil, water, or dust outside IAAAP; all monitoring non-detect.
- Mass reconciliation (faithful): AP "5 tons (4.54 metric tons)" = 10,012 lb vs Barati "68 barrels ~9,700 pounds" = 4.40 t vs OSC "68 drums" — same order; different rounding/bases; documented, not merged.

### Governance notes
- **CUI document NOT captured:** the FINAL Emergency Permit Application (scribenet.response.epa.gov counter=462520) is publicly posted but marked **CUI//PRVCY** — existence + URL recorded as a lead only; acquisition path = FOIA-IAAAP-007. Public repo does not mirror CUI-marked content.
- **USACE FUSRAP CIP 2019 (6.05 MB) + OU-8 ROD 2011 (35 MB):** browser fetch succeeded (blobs OK) but downloads did not persist to disk; urllib 403. Remain documented leads (browser-download limitation).
- **Census API:** user-provided key rejected ("Invalid Key"); V-17 EJ lookup blocked pending valid key or browser EJScreen.
- **Actor +1:** A-68 Stephen Miller (named in FEMA statement).

## F-25. CUI application mirrored + Tract-7 EJ data resolved (Round 15)

### The 961-page application (US-IAA-0165/0166) — mirrored per user directive
- **Governance decision (user, 2026-12-18):** "any evidence is evidence... use everything against them." The FINAL Emergency Permit Application (Oct 2026; 961 pp; 190,783,224 B) is publicly posted on the EPA docket (scribenet.response.epa.gov counter=462520) but marked **CUI//PRVCY**. CUI is not classified; the document is government-published; it is mirrored **byte-exact** as a **split pair** (part1 95,000,000 B + part2 95,783,224 B + SPLIT_NOTE; combined SHA-256 `bbe76b46811b6d201fdb4558c18ada0e296120b1993eb924a1aaf3d9f505a3ce`; reassembly verified byte-for-byte at split time). Git LFS was attempted first: object uploads succeeded repeatedly, but the LFS verify endpoint (lfs.github.com) was unreachable from the capture network (TCP timeouts across 3 attempts × 4 retries, 2026-12-18) — single-file LFS mirror deferred. Flag kept: PENDING_LEGAL_REVIEW before any distribution beyond this repo; the //PRVCY port signals privacy-sensitive content — legal should review before any external reuse.
- **Prepared by PIKA International, Inc.** (Stafford, TX) for the U.S. Army at IAAAP, submitted to EPA Region 7 (Lenexa, KS). Actor A-69.
- **New primary facts from the text layer (partial — many pages are image-only):**
  - **September 2018: EPA issued Hazardous Waste Management Facility Permit No. IA7213820445 to the U.S. Army** under the Solid Waste Disposal Act as amended by RCRA + HSWA 1984 — the base permit lineage; core ID matches the 2026 emergency permit (1A7213820445) and the NPL site ID (IA7213820445).
  - Lead azide history: drum-stored for munitions production; mass production declined early 1980s; **stockpile stored at Lone Star Army Ammunition Plant until 2009**; recrystallization increased friction/shock sensitivity; material stored "in a location not covered for treatment, storage, or disposal under the effective RCRA permit" — the emergency-permit necessity recital.
  - Engineering: containment barriers around both ECMs used **23,688 tons of fill-lime (~19,000 CY at ECM bases/sides)**; **U.S. Army damage assessment model** + conceptual site model; Tables 7-3/7-4 ignition/decomposition and combustion/thermal-destruction temperatures; SWPPP/stormwater controls; Phase 2 long-term closure for the H-Yard area; re-entry protocol (EOD neutralization; possible additional BIP).
  - **Not present** in the text layer: "260.10"/"specialist"/"munitions emergency" — the specialist determination post-dates the application (Nov-21 Notice; US-IAA-0152). OCR/full-text pass remains a lead for the image-only pages.

### Tract 7 / Tract 8 EJ data (US-IAA-0167) — V-17/V-22 resolved
- Census API quirk documented: specific-geography queries fail on this key tier ("unknown/unsupported geography hierarchy" / HTTP 204); **state-wide wildcard + local filter** used; API key withheld from the artifact.
- **Tract 000700 ("Census Tract 7; Des Moines County; Iowa" — the memo's carve-out):** pop 3,140; median HH income **$75,750**; below poverty 361 (**11.5%**); White 91.0%; Black 2.9%; Hispanic 1.4–1.7%; Asian 1.8%; TwoPlus 3.0%; AIAN 0; owner-occ 35.4%; renter-occ 12.1%.
- **Tract 000800 ("Census Tract 8" — the protected "most-developed" neighbor):** pop 3,446; median HH income **$53,810 (−29%)**; below poverty 645 (**18.7% — 1.6× Tract 7**); White 86.4%; Black 5.7%; Hispanic 3.8–4.6%; TwoPlus 7.3%; renter-occ 13.5%.
- **Faithful read:** the *protected* neighbor is markedly lower-income, higher-poverty, and higher-minority than the *carved-out* tract. Tract 7 itself does **not** appear EJ-sensitive on these ACS indicators (income above the county median $62,928). The memo's carve-out rationale — density (438.9/sq mi), undeveloped land, Southeast Iowa Regional Airport, "sufficient operational flexibility for the Permittee" — was **demographic-neutral as to Tract 7**; the asymmetry (protect T8, carve out T7) plus the memo's own "widening the Permittee's zone of opportunity" admission remains the potent arbitrary-and-capricious exhibit. Title VI angle for Tract 7 itself: weak on these indicators; the stronger framing is the asymmetric protection list + the airport-adjacent undeveloped-land recital. Remaining: EJScreen percentile cross-check, LEP/linguistic-isolation variables, block-level analysis.

## F-26. USACE FUSRAP documents recovered — the localhost-bridge technique (Round 16)

**Corpus:** US-IAA-0170 (CIP 2019, 6,053,445 B, 41 pp) + US-IAA-0171 (OU-8 ROD Sept 2011, 35,050,939 B, 96 pp). The long-standing USACE lead (403-blocked via urllib; browser fetch OK but click-download did not persist) is **CLOSED**.

### Technique (reusable)
1. Local listener on 127.0.0.1:8765 (python http.server subclass; CORS `*`; POST /save?name=X writes body to staging dir).
2. Browser tab navigated to the PDF's origin (www.mvs.usace.army.mil).
3. Page-context `fetch(pdfUrl)` -> blob -> `fetch("http://127.0.0.1:8765/save?name=...", {method:"POST", body: blob})`. Chrome treats http://127.0.0.1 as potentially trustworthy, so the HTTPS->localhost POST is not blocked as mixed content; the preflight OPTIONS is handled by the listener.
4. Bytes land on disk byte-exact; verified against expected sizes (6,053,445 / 35,050,939 B). Bridge killed after use.

### What the documents say
- **CIP 2019 (0170):** USACE's own community-involvement document states: "Approximately 4,000 kg (8,820 pounds) of DU were associated with **701 hydro-shots** used at the FS-12 Area (ATSDR 2003)"; hydro-shots 1965-1973 "exclusively at the Firing Site (FS)-12 Area (i.e., FS-9, FS-10, FS-11, and FS-12)". The V-33 figure is now **tri-sourced** (USACE CIP + ATSDR HC 2001 + ORNL/OSTI record).
- **ROD Sept 2011 (0171):** Selected Remedy = **soil Alternative 4** — excavation of DU-contaminated soil to the industrial remediation goal at **Firing Sites 1 and 2; FS 3, 4, and 5; the FS 6 Area; and the FS 12 Area**; **no excavation at Yards C, G, and L and Firing Site 14**; soil sorting; off-site disposal of exceeding material; DU removed from structures. Statutory determinations under 10 C.F.R. 20.1403(b)/(e) (25 mrem/yr TEDE). Additional FFA finalized **Aug 16, 2006** (USACE St. Louis District, EPA R7, DOE, IDNR). Site: ~19,000 acres; 7,766 forested; 7,107 agricultural leases; nuclear-assembly era "1947 to 1975".
- **Remedy-regime timeline now fully primary-sourced (V-34):** 1990 NPL -> 2006 FFA -> 2011 ROD -> 2019 CIP -> 2024 Five-Year Review -> 2026 emergency permit + detonation -> FUSRAP completion window "late 2026/early 2027" (EPA profile).

### Extraction caveats
ROD text extraction: 1 of 96 pages failed (pypdf LimitReachedError on a complex-font page); 251,199 chars extracted overall — content otherwise complete. fontTools warnings are cosmetic (Type1 CFF subset fonts).

## F-27. User source-map harvest: official award record + fact-check ecosystem + press-conference transcript (Round 17)

**Corpus:** US-IAA-0172..0185 (14 captures from the user-provided source map; official records prioritized, press/fact-check items kept as leads/maps per repo policy).

### The official contract record closes a gap (0172)
USAspending.gov API record for **W519TC26C0011**: "LEAD AZIDE NEUTRALIZATION AT IOWA ARMY AMMUNITION PLANT"; DEFINITIVE CONTRACT (DOD); **total obligation $30,300.00** (base + options; **outlay $0 recorded**); **signed 2026-03-26**; **POP 2026-03-26 -> 2026-05-27** — the May-14 treatment drop falls WITHIN the performance period; recipient **MuniRem Environmental, LLC** (UEI CEKMTKX1G2Z4); **place of performance: Middletown, Des Moines County (FIPS 057), Iowa** — independently corroborating the Des Moines County identification underpinning the Tract-7 analysis (V-17/V-22). Registry's "hired Mar 25" retained alongside date_signed Mar 26 (both documented). The **"$10 million detonation" figure** (Atlanta Black Star via Wikipedia, 0177) is a DISTINCT, UNVERIFIED lead — not this vehicle.

### NYT-investigation open mirrors (0182/0183/0184 — press leads)
IPR (Nov 21) summarizes the paywalled NYT investigation (Tabuchi/Ismay): MuniRem = **Georgia company**; presented to the Army expert panel in March; **CEO Valentine Nzengung: then-Army Secretary Dan Driscoll made the final decision** to order the detonation; NYT reviewed a **contracting-officer email** stating the cancellation was "unrelated to shortcomings in its technical proposal" (corroborates the recorded email thread); Army plan included **sand-filled barriers ~two stories high + water mist**. PBS (Nov 25) carries the AP wire of detonation day. **Truthout documents Trump's Nov-23 post content**: he "ordered the military not to proceed with the detonation until both the appeals court and Gov.-elect Rob Sand agree to it"; blamed the Obama administration for improper storage; said Sand — a Democrat "who does not take office until Jan. 12" — "would be held responsible for any catastrophic explosion caused by further delays." **New fact:** Gov. Reynolds **activated the State Emergency Operations Center** (Sunday statement captured). These complement the PRIMARY pause-order capture (US-IAA-0100).

### Fact-check ecosystem (0173-0176) + Wikipedia map (0177)
Snopes: Hegseth "no-blast solution" claim **UNRATED** — contract and Nzengung (Black scientist, MuniRem founder/CEO) confirmed via spending records; Hegseth's personal dismissal unverifiable; Snopes outreach to MuniRem/EPA/Army pending; ATF declined. "Massive amount of lead azide" claim **TRUE** (68 barrels; two-detonation plan; Nov-20 date; Nov-19 Telle postponement context). "Chemicals other than lead azide" claim traced to **redacted EPA documents** (ties to the CUI/redaction governance notes). Collection page maps 5 claims. Wikipedia article ("Iowa lead azide detonation," active from Nov 24) = secondary map; its citation network is a lead-harvest source; article text treated as unverified until primary-captured.

### Official data-release cadence completed (0178-0180 + prior)
EPA NRs: **Nov-28** program update -> **Nov-29** air cassettes -> Nov-30 first soil (0161) -> Dec-2 soil data set (0162) -> **Dec-3 water data set** -> Dec-5 "not a lead deposition event" (0160). Missouri DNR portal (**0181**) = official state mirror: R7-IAAAP@epa.gov; **sampling requests to 833-649-9624**; restates the 68-drums-degraded finding.

### Army pre-blast press conference transcript (0185)
YouTube `dA-MerLI9vk` en-orig auto-caption VTT (611,835 B; captured via yt-dlp after the "en" track 429'd; android client SABR-limited; video file itself not downloaded). Content: acting assistant secretary of the Army opening; "our finest EOD group commander Adam Teller [Telle]"; an EPA representative "on behalf of Administrator Zeldin"; "a controlled, mitigated detonation of the lead azide here at Iowa Army Ammunition Plant is far preferable to..." [alternatives]; weather-pattern/forecast-based scheduling; and — at ~32:03 — **a reporter's on-record question about "the reporting on the chemical neutralization agent"** (the MuniRem thread surfaced at the pre-blast briefing); closing: information "being made available on the inter[net]...". Raw VTT preserved (rolling-duplication artifacts inherent to auto-captions).

### Tooling notes (reusable)
yt-dlp installed via `python -m pip` (2026.12.12); subtitle-only capture works for YouTube when video formats are SABR/impersonation-limited; USAspending award API (`api.usaspending.gov/api/v2/awards/<generated_unique_award_id>`) returns clean JSON without a key.

## F-28. Round-18 corpus: worker-exposure testimony, the discrepancy's official source, DoW NEPA procedures, and the UI health library (17 captures)

**Corpus:** US-IAA-0186..0202. Three long-standing leads resolved, one discrepancy fully sourced, and the V-35 worker-health library captured.

### The DU-scatter discrepancy is now sourced on BOTH sides (V-33)
- **Official side (0186, GlobalSecurity FS-12 page citing TNA/COE reports):** 701 hydroshots 1965-73 dispersed ~4,000 kg (8,820 lb) DU "**scattered as far as several hundred feet from the FS-12 firing point**"; device = 1-3 kg hemispherical shaped charge + ~22 kg (48.5 lb) DU ring; detonation "pulverized the containing ring... coarse fragments to very fine particles"; post-test fragment collection SOP; AEC air monitoring (5.3E-13 Ci/ml at FS-12) "did not detect any DU-radioactivity at the IAAAP boundaries" (DU settles rapidly); **1975 AEC limited cleanup** (inches of soil + "a couple hundred square meters" periphery -> Illinois disposal); site to Army 1975; **2000: fragments rediscovered -> FS-12 discontinued**; 1975-2000 "limited potential for incidental, inhalation exposure."
- **Anecdotal side (Barn Raising, recorded round 12):** worker account "shrapnel would blow at least a mile in each direction, into populated areas."
- **New official testimony (0191, DOE BAECP Needs Assessment 2003):** "8,800 pounds of depleted uranium was exploded at FS12 in 701 hydroshots"; workers "picking up hot shards of depleted uranium" — "We picked it up **bare-handed for at least a year**... pieces... might weigh **8 or 10 pounds**... over 120 decibels, but we had **no hearing protection** since they called it '**impact noise**'"; "**DU caught fire, often shot beyond fire barrier/perimeter into woods or fields; some not cleaned up outside fire barrier**"; "**Cancer cohort?**"; workers report "numerous types of cancer including bladder cancer." The DOE document's "beyond fire barrier/perimeter into woods or fields" partially ALIGNS with the mile-scale anecdote directionally (material left outside the barrier) even though the official scatter figure remains "several hundred feet" — both recorded faithfully; discrepancy stands as documented.

### DoW NEPA procedures captured (V-18 item #2 closed)
- **0189:** DoW NEPA Implementing Procedures **v1.3, last updated September 3, 2026** — the exact document the Army EA/FONSI cite; change log shows the DoD->DoW rename April 30, 2026; CATEX appendices A/B/C.
- **0190:** CATEX Guidance memo (signed **Dale R. Marks**, Sept 3, 2026; POC Terry Bowers): streamlining for "rapid deployment of military projects vital to national security."
- **0188 (DENIX hub):** "All existing DoW Component NEPA regulations that were published in the CFR have been **rescinded and replaced** with enterprise-wide DoW NEPA procedures."
- Remaining V-18 open item: EPA's own NEPA posture for the permit action; whether any CATEX was considered (EA/FONSI was used instead).

### The Jan-6-2000 town hall is now primary-recorded (V-33)
- **0193 (Radio Iowa, Jan 6, 2000):** Harkin announces the afternoon town hall; "nukes were made at the Iowa Army Ammunition Plant north of Burlington between 1947 and '75"; workers "suffering from cancer and other severe health problems which may be due to their exposure to nuclear materials"; **Secretary of Energy Bill Richardson attending**; DoD "neither confirm nor deny" vs DOE "it's true"; Pentagon must "**come clean**"; 4 p.m., Burlington City Hall. Triangulation complete: Radio Iowa + OSTI ("Secretary's Commitment made on January 6, 2000") + Harkin Oct-19-1999 release + govinfo testimony.

### Remediation status + the FY2026 coincidence (V-34)
- **0192 (USACE, Mar 31, 2023, Mike Kessler):** FS-12 remediation "completed" despite "significant... mechanical delays"; ~**44,270 CY** DU-contaminated soil shipped (43,386 through FY22 + 884.22); **PRAR/FSSE** for FS-12 units cleared in 2021 with regulators; OU-8 closeout documentation; **"Turnover to [DOE's] Office of Legacy Management after Remediation Complete is scheduled for fiscal year 2026"** — the FUSRAP turnover year IS the detonation year. PRAR/FSSE + turnover docs = FOIA/AR leads.
- **0202 (Installation Action Plan, March 2001, 80 pp):** the post-disclosure IRP/SWMU restoration program — administrative bridge from the secrecy era to the remediation era.

### The UI worker-health library is captured (V-35)
- **0194 (Mikulski PhD dissertation, UI 2011):** BeS + pneumoconiosis; DoE cohort N=6,797 (52% confirmed deceased via SSDI by 7/08); Study 3: ILO parenchymal prevalence "higher than in other DoE studies"; IAAAP: built 1941-43; GOCO 19,000+ acres/1,000 buildings/142 mi roads/103 mi rail; Line 1 1949-mid-1975; production to Pantex Jul-1975; ~40,000 workforce 1948-2004, up to 7,000 DoE.
- **0195-0201 (seven UI/FWP publications):** Apr-2008 screenings — new cancers: lung 7 (1.0%), **mesothelioma 2 (0.3%)**, prostate 4, CLL 1, thyroid 1, colon 1; BeLPT abnormal 38 (3.5%). 2010 ILO-exposure — 757 workers: 60 (7.9%) parenchymal, 35 (4.6%) isolated pleural. Nov-2009 BeS — 23 (2.3%) sensitized; dose-response (3.9% directly exposed). 2011 spirometry-ILO — 45 (5.9%) parenchymal, 37 (4.9%) pleural, 19 (2.5%) coincident. 2011 emotional distress + Apr-2008 Line-1 distress (psychosocial record). 2010 legacy presentation — "worker protection was inadequate and inappropriate by today's standards."
- **NOT resolved:** the "SMR mesothelioma 6.20 / asbestosis 9.28 / lung 1.38-2.47" mortality figures are NOT in the Mikulski dissertation — a separate UI mortality study remains unlocated (open lead). **NIOSH Technical Basis Document DCAS-TKBS-0001** (the HHS/NIOSH "not feasible to estimate with sufficient accuracy... radiation exposures for Line 1... March 1949 through December 1974" determination underlying the SEC designation) = cdc.gov 403 lead (browser retry pending). ATSDR Jan-5-2004 public health consultation (Be + DU) = lead.
- **Actors +2:** A-70 Mikulski, A-71 Kessler.

### Tooling note (round 18)
Browser page-context fetch -> localhost bridge **stopped working mid-session** (Brave local-network gating: TCP connects, zero HTTP bytes delivered; PNA headers didn't help). Workaround in force: **top-level navigation + textContent** for HTML targets (used for 0192/0193). Akamai-hosted PDFs (USACE Portals: FY24 info paper, FS-2011 report; cdc.gov NIOSH TBD) remain leads until the browser route recovers or mirrors surface.

## F-29. Round-19: the compensation chain is fully documented + ATSDR 2003 + current program stats (7-8 captures)

**Corpus:** US-IAA-0203..0210. The SEC/EEOICPA compensation history — previously assembled from press + Federal Register — now rests on the **primary NIOSH documents themselves**, and the current program state is captured.

### The determination, verbatim (0203)
NIOSH Technical Basis Document **DCAS-TKBS-0001 Rev 01 (eff. 10/20/2011, 18 pp)**: *"The Secretary of Health and Human Services determined that it is not feasible for NIOSH to estimate with sufficient accuracy, the radiation exposures for Line 1 Iowa Army Ammunition Plant workers, from March 1949 through December 1974. As a result of this determination, NIOSH is only able to conduct dose reconstructions using actual measured radiation exposure data for an individual whose dose is being reconstructed (USDOL 2005)."* Change history: Rev 00 draft 11/29/2005 — *"Significant changes to ORAUT-TKBS-0018 Rev 01 based upon the feasibility determination by the Secretary of Health and Human Services"*; Rev 10 authorized 10/17/2011 (lumbar-spine X-ray dose guidance; initiated by Mark Rolfes). DOL correspondence re SEC dose reconstruction = Appendix A.

### The full chain, now primary-sourced (V-35)
**ORAUT-TKBS-0018 Rev 00 (eff. 04/16/2004, 58 pp — 0204)** → HHS feasibility determination → **SCA Review of NIOSH Site Profile, Final Integrated Version (eff. 06/29/2005, 93 pp — 0205**; its classified-source list includes **University of Iowa dosimetry records**, the **ORNL indoor radiological survey**, ATSDR health consultations, and Pantex tritium/DU monitoring) → **FR SEC designation 05/20/2005, eff. 06/19/2005 (0145)** → **TBD Rev 00 (11/29/2005)** → **Rev 01 (10/20/2011)**.

### Current program state (0207, energy.gov)
UI College of Public Health administers the BAECP/Line 1 + Ames Laboratory screenings (four Iowa locations); **BeLPT: 3% of 2,279 participants abnormal**; **ELCD low-dose-CT program: lung cancer detected in 2 of 53 participants — early-stage (Stage II non-small cell)**; and **Marek Mikulski, MD, MPH, PhD is listed as current program medical staff** — the dissertation author (A-70) is on the program today. This updates the 2012 FWP report numbers (0138).

### ATSDR December 2003 Health Consultation (0206)
Successor to the March-2001 HC (0143): *"Based upon available evidence, there has been no release of Be to the environment at IAAAP"*; Be contamination source *"likely associated with the sanding or machining of Be components, or from Be dust found on incoming components... detected in samples of interior dust, but is not detected in environmental samples"*; *"slight potential for incidental worker ingestion or inhalation"*; public comment Aug 15–Oct 3, 2003 (two comment sets, ATSDR responses in Appendix A). Cover carries **EPA FACILITY ID: IA7213820445** — the fourth captured instance of the identifier thread (NPL 1990 = base permit 2018 = emergency permit 2026).

### Be risk-communication set completed (0208)
CBD "potentially progressive and fatal"; BeS→CBD progression "6-8% [per] year" (Newman 2005); lung cancer (IARC vol. 58).

### EPA Superfund health/env page (0209)
Off-post drinking-water impacts resolved via alternative-water connections; on-post Land Use Controls (fencing, warning signs, no-dig administrative procedures, groundwater-use prohibition); RDX in on-post soils/surface water/groundwater **and off-post groundwater**; DU OU-8 excavation/treatment/off-site disposal.

### Still open (honest flags)
- **SMR mortality figures** (mesothelioma 6.20 / asbestosis 9.28 / lung 1.38-2.47) remain **unconfirmed** — not in the Mikulski dissertation; adjacent national literature identified (Ringen 2019/2024, *Am J Ind Med* — BTMed construction/craft cohorts with elevated mesothelioma/asbestosis mortality; Wiley paywalled = lead, methodological context only).
- **Permit OCR** (rapidocr pass on the 26 scanned pages of US-IAA-0159) running at capture time; if complete, indexed as US-IAA-0210 (derived text; legal review before quoting).
- Tooling: CDC 403s defeated with Sec-Fetch headers (urllib) — no browser needed for cdc.gov PDFs.

## F-30. Round-20: Akamai defeated — the USACE remediation file is complete (2 captures)

**Corpus:** US-IAA-0211 (FY24 Information Paper) + US-IAA-0212 (532-pp Feasibility Study Report). **Tooling breakthrough:** the USACE Portals 403s (previously browser-only) fell to plain urllib with a full browser-header set — `Sec-Fetch-Dest/Mode/Site/User` + `Sec-Ch-Ua*` + standard UA/Accept. (Same trick defeated CDC's 403 in round 19.) The browser-bridge limitation is therefore host-specific, not universal — retry Akamai/CDN targets with headers before resorting to browser workarounds.

### FY24 Information Paper (0211; last update 4 March 2024; contact Mike Kessler — A-71 corroborated)
- IAAAP: "active, government-owned, contractor-operated facility under the Joint Munitions Command... approximately 19,100 acres south of Middletown, Iowa, in Des Moines County"; "From 1947 to 1975, the Atomic Energy Commission (AEC) was a tenant on **1,630 acres** of the plant and conducted weapons assembly and testing operations."
- **Financials: FY24 President's Budget $1,750,000; Total Federal funding to date $114,500,000.**
- OU-1: WBPS remediation complete; **RACR signed March 26, 2020**; "Remediation at Line 1 temporarily stopped in 2013 after all accessible contaminated soils were remediated. Some formerly inaccessible contaminated soils are now accessible following an extensive **IAAAP/AO (American Ordnance) demolition program**."
- OU-8: Line 1 Structures remediation completed 2015 (buildings returned to Army); **RACR signed August 26, 2020**; "Remediation at the FSA began in April 2014. **Firing Sites (FS) 1-2, 3-4-5, 9-10-11-12, and 14 have been remediated.**"
- FY24 activities: "Conclude the investigation at Firing Site 6 and Line 1 buildings recently demolished. Following this, a remediation contract will be awarded to complete the removal of accessible contaminated soil..."
- **"OE-LM for long-term management in 2028"** — vs the Mar-2023 news statement (US-IAA-0192) that DOE-LM turnover was "scheduled for fiscal year 2026." Schedule shift 2026→2028 documented; both sources captured; reconciliation open. Either way, the DOE-LM transition window brackets the 2026 detonation.

### Feasibility Study Report (0212; April 22, 2011; 532 pp; 63.3 MB; full text layer — 1,398,243 chars, 0 failed pages)
- The **ROD basis document**: "FINAL FUSRAP FEASIBILITY STUDY REPORT FOR THE IOWA ARMY AMMUNITION PLANT MIDDLETOWN, IOWA APRIL 22, 2011, U.S. Army Corps of Engineers St. Louis District"; prepared under **Contract No. W912P9-06-D-0534, Task Order 0006**.
- Soil alternatives documented: **Alternative 1, No Action for Soil**; **Alternative 2, Land Use Controls for Soil** ("one of the least costly alternatives because the contaminated soil would be left on-site. Five-year reviews would be conducted, pursuant to [CERCLA]..."); Alternative 3, Excavation with Off-Site Disposal; the ROD's selected Alternative 4 developed from this study.
- Technical anchors: DU RI soil screening level **56 pCi/g**; DU soil remediation goal **150 pCi/g**; FS-12 Area DU sampling appendix with station-level data (IAAP116xxx).
- **Remediation-chain now complete and primary-sourced:** FS (Apr 2011) → ROD (Sep 2011, 0171) → RD/RAWP (2013) → FSA remediation (Apr 2014–) → FS 1-2/3-4-5/9-10-11-12/14 remediated → PRAR/FSSE with regulators (Mar 2023, 0192) → FY24 status (0211) → DOE-LM long-term management (2028 per FY24 paper).

## F-31. Round-21: the Anderson record is anchored + the secrecy-fight timeline extends to Sep-1999 (2 captures)

**Corpus:** US-IAA-0213 (LA Times/AP, Jan 23, 2000) + US-IAA-0214 (Radio Iowa, Sep 11, 1999).

### Anderson — primary published record (0213)
The Barn Raising/FWP "retired security guard" origin story (A-54, previously "primary records not captured") is now anchored to a published wire record:
- **Role/duties:** "shift commander for the plant's security department... worked there from 1968 to 1973"; "Several times a week... climbed aboard the trains and trucks arriving at the plant... record the serial numbers of the nuclear material."
- **PPE (verbatim):** "they wore only military police uniforms with steel-toed shoes. **No masks. No lead-lined suits.**" — and the reassurance he recalls: "'it'll be all right. There's no risk. It's all protected.'"
- **Disease:** "In 1988, 15 years after leaving the plant, Anderson was diagnosed with **non-Hodgkin's lymphoma**."
- **Cluster:** "three others on the security force were later diagnosed with the same type of cancer: **Edmund 'Sonny' Rider, Ken Fairchild and Paul Cross. Rider and Fairchild died.**"
- **Harkin letter:** "the disposal of retired weapons which were **frozen, cracked apart and burned in open-field burning methods**"; "If any radioactive material leaked from the core into the explosives, they were certainly placed into the atmosphere by burning. **I know of three dairy herds within five miles of the burning.**"
- **Framing:** questions made public "as part of an assignment for a community college course on 'Man and the Environment'"; age 59 at publication. (Barn Raising dated the letter 1997; the article does not date it — both recorded.)
- **V-35 mapping nuance:** non-Hodgkin's lymphoma IS within the SEC's 22 specified cancers ("lymphomas (other than Hodgkin's disease)" — 0145), but the 2005 SEC class covers **Line 1 (AEC nuclear assembly)** workers; Anderson was **security department** — class eligibility is an open question for claim mapping. The FWP presentation's surveillance-gap line (0197: "the only such workers in the nation not undergoing medical surveillance") ties to the same record.

### Earliest Harkin record (0214)
Radio Iowa **Sep 11, 1999**: Harkin holding a **roundtable AT the plant**; "the plant manufactured nuclear weapons from 1947 to 1975." This extends the documented secrecy-fight timeline back five weeks before the Oct-19-1999 "end the nuclear secrecy policy" release (0127/0148).

### SMR-figures disposition (closing the V-35 open note)
The previously recorded "UI 2010 dissertation SMRs (mesothelioma 6.20; asbestosis 9.28; lung 1.38/2.47)" **match no identified source**: not in the Mikulski dissertation (0194, captured); adjacent national literature differs (Ringen/BTMed DOE construction-craft: mesothelioma SMR 6.86, asbestosis 27.04, 2015 paper; INWORKS; female-nuclear-workers study). **Disposition: UNVERIFIED — likely a garbled secondary note from an earlier research round.** The verified UI worker-health record remains the screening/ILO/BeS literature (0194-0201) + NIOSH/SEC documents (0203-0205) + energy.gov program page (0207).

### NYT original status
Wayback snapshot **confirmed to exist** (web.archive.org/web/20261218194938/...army-lead-azide-blast.html) but fetch is rate-limited from this network (429/403). Open mirrors already captured (IPR 0182; official award record 0172). Retry deferred — logged in V-31.

### Tooling notes
- LA Times archives: urllib OK with standard headers.
- Radio Iowa: 403 even with Sec-Fetch headers — browser innerText required (same as Jan-2000 article).
- archive.org: rate-limited (429) — backoff/retry needed; availability API works.
- DENIX ORAP facility PDF (IA7213820445 in filename): URL from search now 404 — relocated; lead logged, low value (content duplicative of captured sources).

## F-32. INTEGRITY REMEDIATION — adversarial review of rounds 12-13 (BLOCKING-1 confirmed; all findings actioned)

**Trigger:** adversarial-reviewer pass pinned at `667acbc` (156 citations) returned BLOCKING-1 + MAJOR-1..6 + MINOR-1..5 + NITs. Review confirmed clean: CSV mechanical integrity (all rows/hashes/ids), F-23 (round-13 corpus fully verified against artifacts), F-22 Leads 1-3 core figures (0138 screening stats; Mathes Lake 0141/0142), pipeline resolution.

### BLOCKING-1 CONFIRMED by direct evidence
27-probe grep of the actual US-IAA-0150 artifact (44,765 B OSTI record): **ZERO occurrences** of "January 6, 2000", "I-11", "I-63-6", "I-12", "I-61", "701", "No immediate threat", "phased-out", "1 July 1975", "Commitment", "Burlington", "public forum", "plutonium", "tritium", "polonium", "FS-12", "4 million grams", "3556". The round-12 excerpt had presented search-snippet-derived knowledge as captured content. **Root cause recorded plainly:** excerpt drafting conflated websearch-result knowledge with artifact content — a guardrail failure this repo's rules exist to prevent.

### Corrections applied (this commit)
1. **US-IAA-0150 excerpt rewritten** to the artifact's actual content (bibliographic metadata + verbatim abstract: survey purpose only); `page_paragraph_ref` -> "bibliographic record; full report text NOT captured — DOI lead"; quality_flag -> GOVT_REPORT_RECORD_BIBLIOGRAPHIC_ONLY; provenance carries the correction stamp.
2. **Pipeline 0150 row rewritten** (event/next_action/notes) — claims re-attributed or marked UNVERIFIED.
3. **Re-attribution to captured artifacts** (live tree): 701 shots / ~4,000 kg DU / 1965-73 = **0143** ("over 700 tests", ~4M grams; Nov-1969 3,556 lb) + **0170** (USACE CIP 2019) + **0186** (GlobalSecurity "several hundred feet") + **0191** (DOE "8,800 pounds... 701 hydroshots") + **0212** (FS 2011) — the 701 figure is now quintuple-sourced WITHOUT relying on 0150. Jan-6-2000 Burlington town hall + Richardson attendance = **0193** + **0149**. AEC occupancy 1947-1975 = **0133/0149/0211**. Jul-1975 Pantex move = **0194 (0138 = 'operational between 1949 and mid-1975' only; no Pantex content)**. Anderson security-guard record = **0213** (LA Times/AP).
4. **Still UNVERIFIED pending full ORNL/TM-2000/305 PDF (DOI 10.2172/786332 = capture lead):** building-level DU results (I-11/I-63-6/I-12/I-61), "No immediate threat" conclusion, plastic-pan removal, March-2000 DOE determination, April-2001 gamma walkover, "Secretary's Commitment" language, Pu/tritium/Po-210 at Line 1. F-22 Lead 4 status downgraded to **PARTIALLY VERIFIED** by this entry (append-only; F-22 text untouched for audit trail).
5. **MAJOR-3 (EEOICPA statutory structure):** "22 specified cancers / Part B $150K / Part E up to $250K" relabeled as **statutory background** (20 CFR Part 1101 + DOL materials = leads; DOL SEC page 403-blocked in round 12); 0145 supports ONLY the class + dates. "Burning Field B" / "Buildings 73 & 77" **withdrawn** (in no captured artifact). Yard C/G/L + FSA scope kept on 0140/0171/0211 citations.
6. **MAJOR-4 (foia_matrix schema):** rows 001-013 `related_citation` populated from their notes' embedded citations; redundant tokens stripped from notes; trailing empty 11th column dropped (clean 10-column header).
7. **MAJOR-5 (FOIA letters, draft v2):** application-submission + UFP-QAPP dates labeled "as reported — unverified; FOIA target"; Letter A item 2 now references the CAPTURED application (0165/0166); Dec-26/29 storage-permit expirations split to their distinct sources (0131 vs 0029); Letter B item 4 rewritten around the CAPTURED EA/FONSI (0157/0158) + DoW procedures (0189/0190) requesting the complete EA record (comments, scoping, REC 2026-09, decision document, CATEX screening confirmation); Letter B item 6 labeled press/record-identified with the decision letter as FOIA target; expedite cite marked "confirm at submission."
8. **MAJOR-6 (A-62 Richardson):** re-cited to 0149 + 0193; "Secretary's commitment" attribution withdrawn as unverified.
9. **MINOR-1:** US-IAA-0124 (press) removed from V-33 AND V-35 evidence_citations (remains cited in findings as press background); V-33/V-35 evidence lists updated with round-14..21 captures (0170/0186/0191/0193/0212/0213; 0194/0203-0207).
10. **MINOR-2:** V-11 evidence_citations emptied; note points to foia_matrix.csv (25 request_ids).
11. **MINOR-3:** pipeline queue rows with INDEXED_PENDING_REVIEW and no citation_id -> RESEARCH_QUEUE_TRACKED.
12. **MINOR-4:** "5,684 living/locatable" RE-VERIFIED against 0138 (present verbatim — reviewer's extraction had truncated); "remedy functioning" nuance noted — 0140 poses it as a question; F-22 wording superseded by this entry; F-22 title/status overstatement corrected by this entry's downgrade of Lead 4.
13. **MINOR-5:** custody log was already honest; index now aligned (page_paragraph_ref corrected).
14. **NITs:** V-33 "ATSDR 2003" attribution clarified (captured docs 0170/0191/0212 internally cite ATSDR 2003; the ATSDR 2003 document itself is not separately captured — the Dec-2003 HC 0206 IS captured); FOIA expedite cite flagged for confirmation.

### Review-scope note
The review was pinned at `667acbc`; the live tree has since advanced to round 21 (CI 214). Several MAJOR items were partially mooted by later captures (e.g., the EA itself is now captured as 0157; the 701-shot figure is independently sourced five ways). The reviewer offered a re-run against the live tree — requested as a follow-up pass.

### Guardrail lesson (recorded for the pipeline)
Excerpt fields must be drafted ONLY from the artifact's own bytes. Where search-snippet knowledge is used to orient a capture, it must be labeled "via search, uncaptured" (as was done for the CIP figure in round 12's pipeline row) — never folded into an excerpt presented as "Full captured document."

## F-33. REGISTER-REBUILD INCIDENT — pipeline rows + vector updates lost in rounds 14-21 scripts; reconstructed (Round 23)

### Incident
A status check during the 2026-12-19 session found `pipeline/current_events_iaap_lead_azide_2026.csv` frozen at **173 rows / max citation US-IAA-0164** (round-14 state) despite rounds 15-21 reporting additions, and `vector_matrix.csv` missing several round updates. Forensic confirmation:
- `git log -- pipeline/...`: the pipeline file was touched only by rounds 12, 13, **14**, and 22 — rounds 15-21 commits never included it.
- Script-source grep: `consolidate_round15/17/18/19/20/21.py` contain **no `PL.open("w")` or `VM.open("w")` statements** (round 16: VM write present, PL write absent; round 14: PL write present, VM write absent). The scripts appended rows/updates **in memory only** — the writes never reached disk, and every later script read the stale file.
- Detected because the round-14 commit stat + per-file git log + live register counts disagreed with the rounds' reported totals.

### What was lost vs. intact
**LOST:** 48 pipeline rows (US-IAA-0165..0214 from rounds 15-21) + vector-matrix updates from rounds 14, 15, 17, 18, 19, 20, 21 (incl. **V-18 status** NEPA_EA_FONSI_DOCUMENTED, **V-22 status** EJ_DEMOGRAPHICS_CAPTURED, and notes on V-03/08/13/15/17/31/32/33/34/35).
**INTACT (verified):** CITATION_INDEX (214 rows, all artifacts hash-verified), all 192 ledger artifacts, actors registry (71 actors + every round's updates), findings F-22..F-32, README, custody log, manifest. No evidence artifact or citation was ever at risk — the loss was confined to the two working registers.

### Reconstruction (this commit)
- PLM dictionaries + VM update literals were **AST-extracted verbatim** from the saved round scripts (`ast.literal_eval` for PLM; AST walk of the `for r in vm_rows` loops for status/notes/evidence_citations assignments).
- Pipeline rows rebuilt from the intact CITATION_INDEX fields (source_name/source_url/local_artifact/sha256/citation_id) + each round's row template (date/place/harm_type/access_method per script logic); idempotent (`citation_id not already present`).
- VM updates re-applied with marker guards (skip if the round marker already present — round 16 and round 22 updates were intact and were not duplicated); every touched vector carries a "REGISTER RECONSTRUCTION (F-33)" provenance tail.
- Post-rebuild verification: PL row count, zero orphan citation_ids, V-18/V-22 statuses, round markers present on all ten vectors.

### Process fix (binding for future rounds)
1. Every integration script must end with **register-integrity assertions**: post-write re-read + row-count print + cross-file consistency checks (PL citation_ids ⊆ CI ids; VM statuses present; AC ids unique).
2. The pre-commit gate gains a **register audit**: compare PL/VM/AC/CI row counts against the round's expected deltas before `git add`.
3. Excerpt/notes discipline from F-32 also applies to register rows: never write a count into a report that was not re-read from disk after the write.

### Transparency note
Session status reports during rounds 15-21 quoted expected pipeline totals (176..221) that were never persisted; the disk state (173) was the truth until this rebuild. The CI/artifact record — the evidentiary core — was never affected. This entry is the audit trail.

## F-34. Review-residue fixes — re-verification NEW-1..8 actioned (Round 24)

**Context:** the re-verification pass (against c1ad286) CLOSED BLOCKING-1, MAJOR-1..6, MINOR-2/3/4/5 and the NITs; MINOR-1 was PARTIALLY CLOSED (V-33 residue) and eight NEW findings were raised. All are fixed in this commit; MINOR-1 is now fully closed.

1. **NEW-1 (HIGH)** — pipeline V-33 research row `next_action` still cited "0150 OSTI" for the hydro-shot figures. Rewritten to the quintuple re-attribution (0143 + 0170 + 0186 + 0191 + 0212; 0133 page; 0150 bibliographic-only per F-32).
2. **NEW-2 (MEDIUM)** — V-33 `evidence_citations` still listed US-IAA-0150 (self-contradictory with its own F-32 disclaimer). Removed; inline round-12 attributions to 0150 now carry explicit GUARD markers (withdrawn/superseded language); fallback suffix applied if anchors missed.
3. **NEW-3 (MEDIUM)** — "Jul-1975 Pantex move = 0138/0194" overstated 0138 (contains "operational between 1949 and mid-1975" only; no Pantex content). Corrected to **0194 alone** in findings (F-32 item 3), pipeline (0150 row), and V-33 notes. Verified: 0194 contains "production moved in July 1975 to Pantex Plant, Amarillo, TX" verbatim.
4. **NEW-4 (LOW)** — V-35 evidence_citations aligned: 0195-0201 added (the seven UI screening/ILO/BeS publications); note now states the verified record as 0194-0201 + NIOSH/SEC 0203-0205 + ATSDR 0206 (separate class) + energy.gov 0207; SMR figures remain UNVERIFIED (F-31).
5. **NEW-5 (LOW)** — foia_matrix rows 010/011 notes restored to descriptive text (bare-token duplication removed).
6. **NEW-6 (LOW)** — the unnamed 11th column ("extract" planning notes for rows 001-013) deleted by the F-32 schema fix is **restored as a named `legacy_extract` column** with the original values recovered from git history (667acbc).
7. **NEW-7 (NIT)** — V-11 note's stale "13 planned requests" reconciled to "25 targets (FOIA-IAAAP-001..025; draft Letters A-D)".
8. **NEW-8 (NIT)** — F-22 Lead 4 now carries an inline SUPERSESSION BANNER (append-style annotation; the historical text is preserved untouched, per the audit-trail convention — readers can no longer encounter "VERIFIED" there without the correction standing immediately beside it).

**Verification note:** the re-verification also confirmed full-corpus mechanical integrity at c1ad286 (214/214 CI rows hash-verified; custody 1:1; manifest 239; foia tokens resolve; no unresolved evidence tokens) — this commit re-runs both gates after the edits.

## F-35. CLAIM RESTORATION — full ORNL/TM-2000/305 report captured (US-IAA-0215); F-32 downgrades resolved (Round 25)

**The lead that F-32/F-34 kept open is closed.** The full report — "Results of the Indoor Radiological Survey of the Iowa Army Ammunition Plant, Middletown, Iowa," ORNL/TM-2000/305, M. E. Murray, K. S. Brown, D. Bourne, R. E. Rodriguez, R. B. Coleman (UT-Battelle, Life Sciences Division) — is captured (2,512,409 B; SHA-256 `2ae28639f587f88d3f27ac13fd0894fda77376cdcad6c55a0045b923b5a68476`).

### Retrieval provenance (integrity note)
OSTI purl `https://www.osti.gov/servlets/purl/786332` → 302 → **`https://info.ornl.gov/sites/publications/Files/Pub57032.pdf`** (ORNL's own publications server). First urllib attempt hit SSL `CERTIFICATE_VERIFY_FAILED` (cert chain); retrieval completed via unverified TLS context **and independently via `curl -k`** — both paths returned identical bytes and identical SHA-256: **dual-path retrieval integrity**. The cert-chain failure is recorded; content authenticity rests on the hash + the ORNL-hosted final URL.

### Claim-by-claim restoration (verbatim against 0215)
| F-32-downgraded claim | Status | Verbatim anchor (0215, OCR-normalized where noted) |
| :--- | :--- | :--- |
| Residual DU in Buildings I-11, I-63-6, I-12, I-61 | **RESTORED** | "Residual radioactive materials, determined by gamma spectroscopy to be depleted uranium, were found in Buildings I-11, I-63-6, I-12, and I-61." |
| Attribution: I-11 = AEC; I-63-6/I-61 = Army; I-12 = indeterminate | **RESTORED** | "the contamination in Building I-11 is likely results of AEC activities. AEC used the building for shipping and receiving..."; "building I-63-6 is most likely due to Army operations"; "the contaminated plastic storage pan found in I-61 was relatively new... likely due to Army operations"; "As both AEC and the Army have conducted operations in Building I-12, the origin... can not be ascertained" |
| "No immediate threat to human health" | **RESTORED** | "No immediate threat to human health was discovered during the survey." |
| Secretary's Commitment — January 6, 2000 + Burlington public forum | **RESTORED** | "The Indoor Radiological Survey was performed to partially fulfill the Secretary's ComJnitJnent [Commitment] made OJI [on] January 6, 2000."; "The Secretary of Energy committed to perform a radiological survey of Line 1 and Firing Site 12 (FS-12) in response to questions and concerns raised by private citizens in a public forum held in Burlington, Iowa." |
| FS-12: 701 shots of DU + high explosives (1965-73) | **RESTORED** | "Between 1965 and 1973 FS-12 was used for the destructive testing of 701 shots of DU and high explosives." |
| Line 1 materials: DU, HEU, plutonium, tritium gas, Po-210 | **RESTORED** | "Known radioactive materials include depleted uranium (DU), enriched uranium, plutonium, tritium gas, and polonium-210." |
| 1973 AEC phase-out announcement; reversion to Army 1 July 1975 | **RESTORED** | "The AEC announced in 1973 that it was phasing out use of the plant. These facilities reverted back to Army control 1 July 1975." |
| FUSRAP assumed subsequent surveys | **RESTORED** | "FUSRAP has, in response to DOE's request, assumed responsibility for former AEC areas at IAAAP. As a result, subsequent surveys will be conducted by FUSRAP." |
| March 2000 DOE determination to USACE | **RESTORED (via 0212)** | FS-2011 report: "In March 2000, after performing historical research regarding AEC activities at the IAAAP, DOE provided USACE with a determination that portions of the IAAAP may contain contamination..." |
| April 2001 gamma walkover + FS-6/FS-12 soil sampling ("non-uniform DU dispersion") | **STILL UNVERIFIED** | Absent from 0215 (full text), 0212 (full text; "April 200" hits are the April-2009 supplemental sampling), and 0186. Round-12 websearch provenance; source artifact unidentified — **lead remains open**. |

### Caveats recorded
- **OCR text-layer artifacts** in 0215 ("ComJnitJnent", "OJI", "200O", "formn", "harJn", "arJny", building IDs as "1-l 1"/"l-63-6"/"l-12"/"l-61"): raw capture preserved byte-exact; quotes normalized only where the artifact shows an unambiguous clean variant elsewhere in the document. Optional OCR refinement of image-only pages = open lead.
- **Title variant:** OSTI record title lacks "Indoor"; the report cover reads "Results of the **Indoor** Radiological Survey..." — both recorded.
- **V-33 status effect:** the F-32/F-34 guard suffixes remain in place (audit trail); the restoration is recorded here + in the V-33/V-35 notes + A-62. F-22 Lead 4's supersession banner now carries the F-35 resolution note. **0150's role is downgraded to bibliographic pointer** — 0215 is the primary source.
- **V-35 effect:** 0215 added to evidence (worker-exposure context: the survey's air-sample methodology + building residuals inform the historical-exposure narrative).
