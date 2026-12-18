# SPLIT-MIRROR NOTE — US-IAA-0165 (FINAL Emergency Permit Application, CUI//PRVCY)

**Why split:** the combined artifact (190,783,224 bytes) exceeds GitHub's 100 MB direct-push limit. A Git LFS mirror was attempted 2026-12-18: LFS object uploads succeeded (191 MB @ ~20 MB/s, repeatedly), but the LFS **verify** endpoint (lfs.github.com) was unreachable from the capture network (TCP connect timeouts across 3 attempts x 4 retries, IPs 140.82.112.6/113.5/114.5/114.6). The single-file LFS mirror can be restored when network conditions allow; the split mirror below is byte-exact and independently verifiable.

**Combined artifact:** `US-IAA-0165_epa_final_emergency_permit_application_cui.pdf`
- Bytes: 190,783,224
- SHA-256: `bbe76b46811b6d201fdb4558c18ada0e296120b1993eb924a1aaf3d9f505a3ce`
- Source URL: https://scribenet.response.epa.gov/site/download.ashx?counter=462520
- Governance: CUI//PRVCY-marked, government-published (EPA docket); mirrored byte-exact per repo-owner directive 2026-12-18; PENDING_LEGAL_REVIEW before any distribution beyond this repo.

**Split parts (as mirrored):**
| Part | Bytes | Byte range | SHA-256 |
| :--- | ---: | :--- | :--- |
| `.part1` | 95,000,000 | 0 – 94,999,999 | `5f838b7299a5941d217efb7f39818b6544de6cb187879c187e2cf8d0d42a935e` |
| `.part2` | 95,783,224 | 95,000,000 – 190,783,223 | `59fb09c001d197d8cc98cf98777eacd71ffdf4d7ae53c7ee6253e9e5dbcb522d` |

**Reassembly (byte-exact):**
```
cmd /c copy /b US-IAA-0165_epa_final_emergency_permit_application_cui.pdf.part1+US-IAA-0165_epa_final_emergency_permit_application_cui.pdf.part2 US-IAA-0165_epa_final_emergency_permit_application_cui.pdf
```
Then verify SHA-256 equals `bbe76b46811b6d201fdb4558c18ada0e296120b1993eb924a1aaf3d9f505a3ce`.

**Integrity check performed at split time (2026-12-18):** part1+part2 concatenation byte-compared against the original download; combined SHA-256 matched.
