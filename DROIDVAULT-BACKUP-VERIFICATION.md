# DROIDVAULT — BACKUP VERIFICATION REPORT (SANITIZED)

**Audit Timestamp:** `2026-12-20T17:16:00+05:30` (IST)  
**Destination Root:** `<BACKUP_ROOT>` (Laptop volume: `217.21 GiB` used, `82.79 GiB` free)  
**Integrity Standard:** Size comparison + full SHA-256 comparison (raw digests omitted from public report; stored solely in local private scratch).

---

## 1. Requested Backup Targets Status

| Target # | Anonymized ID | Discovery Status | Files (Backup) | Photos | Videos | Copied (Session) | Skipped (Identical) | Size | SHA-256 Result | Phone Status (`17:15 IST`) |
|---:|---|---|---:|---:|---:|---:|---:|---:|---|---|
| 1 | `DIR_001` | Found | 234 | 234 | 0 | **234** | 0 | `1.902 GiB` | `234 / 234` OK | Deleted (Cleanup #1) |
| 2 | `DIR_002` | Found (resolved truncated label) | 512 | 441 | 71 | 0 | 512 | `2.357 GiB` | `512 / 512` OK | `503` `.trashed-*` left (`2.24 GiB`) |
| 3 | `DIR_003` | Found | 525 | 495 | 30 | 0 | 525 | `1.419 GiB` | `525 / 525` OK | Deleted (Cleanup #1) |
| 4 | `DIR_004` | Found | 20 | 17 | 3 | 0 | 20 | `57.34 MiB` | `20 / 20` OK | Deleted (Cleanup #1) |
| 5 | `DIR_005` | Found | 43 | 43 | 0 | 0 | 43 | `169.03 MiB` | `43 / 43` OK | Deleted (Cleanup #1) |
| 6 | `DIR_006` | Found | 49 | 45 | 4 | 0 | 49 | `91.15 MiB` | `49 / 49` OK | Deleted (Cleanup #1) |
| 7 | `DIR_007` | Found | 124 | 103 | 21 | 0 | 124 | `415.33 MiB` | `124 / 124` OK | Deleted (Cleanup #1) |
| 8 | `DIR_008` | Found | 54 | 49 | 5 | 0 | 54 | `236.07 MiB` | `54 / 54` OK | Deleted (Cleanup #1) |
| 9 | `DIR_009` | Found | 198 | 144 | 54 | 0 | 198 | `578.54 MiB` | `198 / 198` OK | Deleted (Cleanup #1) |
| 10a | `DIR_010` | Found (variant A) | 2 | 2 | 0 | **2** | 0 | `5.28 MiB` | `2 / 2` OK | Deleted (Cleanup #1) |
| 10b | `DIR_011` | Found (variant B) | 44 | 44 | 0 | 0 | 44 | `107.03 MiB` | `44 / 44` OK | Deleted (Cleanup #1) |
| 10c | `DIR_012` | Found (variant C) | 4 | 4 | 0 | 0 | 4 | `12.44 MiB` | `4 / 4` OK | Deleted (Cleanup #1) |
| 11a | `DIR_013` | Found (primary camera dir) | 2,191 | 1,950 | 241 | **2** | 2,189 | `9.213 GiB` | `2,191 / 2,191` OK | Emptied (Cleanup #1) |
| 11b | `DIR_014` | Found (secondary camera dir) | 212 | 190 | 22 | **212** | 0 | `948.72 MiB` | `212 / 212` OK | **Still on phone** |
| 12 | `DIR_015` | Found (candidate match; EXIF confirmed) | 20 | 20 | 0 | 0 | 20 | `87.25 MiB` | `20 / 20` OK | Deleted (Cleanup #1) |
| 13 | `DIR_016` | **NOT FOUND** | 0 | 0 | 0 | 0 | 0 | `0` | N/A | Unresolved |
| 14 | `DIR_017` | **NOT FOUND** | 0 | 0 | 0 | 0 | 0 | `0` | N/A | Unresolved |
| Fav | Gallery Favorites (`DIR_018` empty) | **BLOCKED (non-root ADB)** | 0 | 0 | 0 | 0 | 0 | `0` | N/A | Manual export needed |
| | **APPROVED SUBTOTAL** | **15 dirs located** | **4,232** | **3,781** | **451** | **450** | **3,782** | **`17.536 GiB`** | **`4,232 / 4,232` OK** | |

---

## 2. Additional Pre-Delete Verified Backup Targets (`15:22–15:23 IST`)

| Anonymized ID | Photos | Videos | Other | Total Files | Size | SHA-256 Result | Phone Status (`17:15 IST`) |
|---|---:|---:|---:|---:|---:|---|---|
| `DIR_019` | 200 | 32 | 0 | 232 | `1,441.0 MiB` | `232 / 232` OK | Deleted (Cleanup #1) |
| `DIR_020` | 416 | 33 | 1 | 450 | `1,958.7 MiB` | `450 / 450` OK | Deleted (Cleanup #1) |
| `DIR_021` *(root only)* | 528 | 13 | 896 | 1,437 | `2,265.3 MiB` | `1,437 / 1,437` OK | **528 photos deleted**; `909` non-images kept |
| **SUBTOTAL** | **1,144** | **78** | **897** | **2,119** | **`5.532 GiB`** | **`2,119 / 2,119` OK** | |

---

## 3. Session Transfer & Integrity Summary
- **Newly copied by session (`ACT-006`):** `450` files (`428` photos, `22` videos, `0` documents, `0` other, **`3,044,963,437` bytes / `2.836 GiB`**).
- **Skipped identical (`ACT-007`):** `3,782` files (`15,783,800,283` bytes / `14.700 GiB`).
- **Failed transfers:** **`0`**.
- **Overwrites:** **`0`**.
- **Total unique SHA-256 verified files across session:** **`6,351` files** (`4,232 + 2,119`), **`0` mismatches**.
- **Single-copy risk warning:** `5,230` deleted-from-phone files (`4,727` removed + `503` in OS trash on phone) now rely on `<BACKUP_ROOT>` as their primary copy. Create a **second backup copy** on an external drive or cloud storage.

## 4. Duplicate & Unverified Backup Findings
- **Verified duplicates inside `DIR_001`:** `14` exact SHA-256 duplicate groups (`15` redundant files, **`126.3 MiB`**). Retained intact (no deletions in `<BACKUP_ROOT>`).
- **Pre-session `<BACKUP_ROOT>` contents NOT SHA-256 verified:** Total `<BACKUP_ROOT>` holds **`142,349` files (`48.982 GiB`)**, meaning `~135,998` pre-session files (notably the `DIR_047` mirror with `120,496` files vs `235,660+` live phone files, `DIR_022`, `DIR_023`, `DIR_058`–`DIR_063`, `DIR_039`) have **not** been checksum-verified.
