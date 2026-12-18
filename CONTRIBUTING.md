# CONTRIBUTION PROTOCOL — Current-Events Foundation Repo

## Who May Participate
- Environmental/administrative/impact-litigation counsel
- Journalists and transparency researchers
- Data engineers and OSINT/capture specialists
- Affected-community representatives (Middletown, IA and surrounding area)
- Public-health and environmental-justice scholars

## Contribution Rules
1. **GRA account commits:** repository history is maintained under the `GlobalRestitutionAlliance` account; contributors submit via pull request or supply artifacts for GRA-side capture/index.
2. **Primary-source standard:** all factual/evidentiary submissions MUST include the primary source URL, capture date, and capture method. Government dockets (RECAP/PACER), agency releases, and official registers preferred; secondary press may be indexed only as leads, never as primary evidence.
3. **Capture discipline:** save the artifact, compute SHA-256 + byte size, add a `US-IAA-00XX` row to `03_Evidentiary_Exhibits/CITATION_INDEX.csv` with `PENDING_LEGAL_REVIEW` + `NO_VERIFIED_WITHOUT_LOCAL_HASHED_ARTIFACT`, then update `pipeline/` and manifests.
4. **Hash integrity:** `VERIFICATION_KEYS/sha256_manifest.txt` and `Master_Chain_of_Custody_Log.md` must be refreshed with any evidence change.
5. **No anonymous direct pushes; no history rewrites** without explicit governance sign-off.
6. **Track isolation:** current-events material only — historical/reparations content belongs in Track A repositories.

## Submitting a Capture
1. Open an issue or PR describing: source URL, publication date, capture method, why it matters (vector ID from `00_Master_Knowledge_Base/vector_matrix.csv` if applicable).
2. Attach or link the artifact; GRA-side operator hashes, indexes, and pushes.
3. Blocked sources (bot protection, paywalls) get a `BLOCKED` pipeline row with the block reason and a workaround note — never a fabricated substitute.

## Statuses
`NOT_STARTED` | `MISSING_NEEDS_SOURCE_URL` | `BLOCKED` | `CAPTURED_PENDING_REVIEW` | `INDEXED_PENDING_REVIEW` | `AUTHENTICATED_PENDING_REVIEW` | `VERIFIED` (human/legal sign-off only)
