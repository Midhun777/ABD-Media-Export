# DROIDVAULT — ANDROID STORAGE REPORT (SANITIZED)

**Audit Timestamp:** `2026-12-20T17:16:00+05:30` (IST)  
**Device:** `<ANDROID_DEVICE>` (Android 12, API 31, multi-app user `999` has system packages only, RAM expansion disabled)

---

## 1. Storage Accounting: Baseline vs Current vs Recovered

| Metric | KiB | GiB | % of `/data` | Notes |
|---|---:|---:|---:|---|
| Total `/data` Capacity | `113,185,424` | `107.94` | `100%` | Nominal 128 GB flash |
| Baseline Used (`15:02 IST`) | `103,838,788` | `99.03` | `94%` | `df` reserves ~`2.2 GiB` metadata |
| Baseline Free (`15:02 IST`) | `7,038,748` | `6.71` | `6%` | Write speed degraded to `9.35 MiB/s` |
| Current Used (`17:15 IST`) | `70,670,368` | **`67.40`** | **`64%`** | Live read-only check |
| Current Free (`17:15 IST`) | `40,223,552` | **`38.36`** | **`36%`** | Net **`+31.65 GiB`** recovered |

### Verified Cleanup Operations (Phone Only — `<BACKUP_ROOT>` Untouched)
- **Cleanup #1 (`15:27–15:30 IST`):** `4,727` SHA-256-verified files removed across 17 scopes (`503` trashed leftovers in `DIR_002` skipped) → **`+19.19 GiB` freed** (`20,122,056` KiB).
- **Cleanup #2 (`16:45–16:49 IST`):** `FILE_WA_DB_001`–`003` (`8.08 GiB`) + `DIR_048` cleared (`~2.12 GiB`) → **`+10.18 GiB` freed** (`10,674,040` KiB).
- **Cleanup #3 (`17:05 IST`):** `19` Browser A + `8` Browser B hidden partials + `117` `DIR_050` archive blobs → **`+2.27 GiB` freed** (`2,375,704` KiB).
- **Laptop backup copied (`13:36–13:38 IST`):** Freed **`0 GiB`** on phone; consumed **`+2.836 GiB`** on laptop.

---

## 2. 19-Category Baseline Storage Breakdown (`15:02 IST`, Before Cleanups)

*(Note: `dumpsys diskstats` overlaps external app media inside `App Data Size` and reports `Downloads Size = 0`. Both real `du`/file sizes and system values are noted honestly.)*

| # | Category | Baseline Observed Size | Current Status (`17:15 IST`) |
|---|---|---:|---|
| 1 | Applications (APKs + compiled code) | `11.01 GiB` (`24` user / `308` sys) | Unchanged *(Photo Editor already uninstalled prior)* |
| 2 | Application Cache (`diskstats`) | `2.57 GiB` | Unchanged (internal caches not cleared via ADB) |
| 3 | Application Data (`diskstats`, combined) | `60.87 GiB` | Reduced by Cleanups #2 & #3 |
| 4 | Photos (baseline total) | `~23.8 GiB` (`53,000+` files) | Reduced by `4,735` verified photos removed |
| 5 | Videos (baseline total) | `~16.3 GiB` (`~2,926` files) | Reduced by `494` verified videos removed + `DIR_048` |
| 6 | Camera Recordings (`DIR_013` + `DIR_014`) | `10.14 GiB` (`2,403` files) | `DIR_013` emptied (`0` files); `DIR_014` kept (`948.7 MiB`) |
| 7 | Messaging Media & DBs (`DIR_047` + `DIR_048`) | `~33.4 GiB` *(incl. corrected `3.99 GiB` stickers)* | `DIR_047`: **`~24.06 GiB`**; `DIR_048`: **`0.53 MiB`** (`36` scaffold files) |
| 8 | Secondary Messaging Client (`DIR_049`) | `~0.1 MiB` (app = `349.2 MiB`) | Unchanged |
| 9 | Downloads (`DIR_021` incl. `DIR_020`) | `4.20 GiB` (`2,098` files) | `DIR_020` removed; `DIR_021` root keeps `909` non-images (`~896 MiB`) |
| 10 | Documents & PDFs | `~3.56 GiB` (`~2,348` files) | `DIR_048` docs removed; `DIR_047` (`2.43 GiB`) & `DIR_021` PDFs kept |
| 11 | APK / Installer Packages | `162.5 MiB` (`116` files in `DIR_055`) | Live `DIR_055` = `163.4 MiB` (not cleaned) |
| 12 | ZIP / RAR / Archives | `37.2 MiB` (`65` files) | Unchanged |
| 13 | Screen Recordings (`DIR_023`) | `300.7 MiB` (`3` files; largest `FILE_SCR_REC_001` `217.8 MiB`) | Unchanged |
| 14 | Screenshots (images) | `674.5 MiB` (`1,102` files) | Unchanged |
| 15 | Music & Audio (incl. Voice Notes) | `~5.2 GiB` (`~128,400` files) | `DIR_048` voice notes removed; `DIR_047` `4.08 GiB` kept |
| 16 | Thumbnails (`DIR_040` + `DIR_041` + sticker thumbs) | `610.7 MiB` | Live: `DIR_040` `418.3 MiB`, `DIR_041` `40.1 MiB`, `DIR_047` thumbs `19.6 MiB` |
| 17 | Temp / Cache / Trash | `~3.4+ GiB` real | `DIR_050` (`1.78 GiB`) & Browser partials (`~500 MiB`) **cleared**; others remain |
| 18 | Read-Only OS Partitions | `~5.5 GiB` + `389 MiB` `/cache` | Separate from `/data` (not cleanable) |
| 19 | Internal `/data/data` + Metadata | `~31.7 GiB` (residual gap) | Root-restricted; uninspectable via non-root ADB |

---

## 3. Baseline Top 20 Largest Folders (Allocated Disk Space on `/sdcard/`)

| Rank | Folder ID | Baseline Size | Files | Current State (`17:15 IST`) |
|---:|---|---:|---:|---|
| 1 | `DIR_047/Databases` | `11.43 GiB` | 4 | **`3.35 GiB`** (`FILE_WA_DB_004` kept) |
| 2 | `DIR_013` | `9.23 GiB` | 2,191 | **Cleared** (`0` files) |
| 3 | `DIR_047/Media/Video` | `4.97 GiB` | 1,625 | Still on phone |
| 4 | `DIR_047/Media/VoiceNotes` | `4.08 GiB` | 112,121 | Still on phone |
| 5 | `DIR_047/Media/Stickers` | `3.99 GiB` | 58,584 | Still on phone *(du-verified)* |
| 6 | `DIR_022` | `3.08 GiB` | 1,017 | Still on phone (in `<BACKUP_ROOT>`, unverified) |
| 7 | `DIR_047/Media/Images` | `2.53 GiB` | 14,086 | Still on phone |
| 8 | `DIR_047/Media/Documents` | `2.43 GiB` | 1,227 | Still on phone |
| 9 | `DIR_002` | `2.36 GiB` | 512 | **`2.24 GiB`** (`503` `.trashed-*` left) |
| 10 | `DIR_020` | `1.91 GiB` | 450 | **Removed** |
| 11 | `DIR_001` | `1.90 GiB` | 234 | **Removed** |
| 12 | `DIR_050` | `1.78 GiB` | 117 | **Cleared** (`0` files) |
| 13 | `DIR_047/Media/.Links` | `1.69 GiB` | 40,872 | Still on phone |
| 14 | `DIR_003` | `1.42 GiB` | 525 | **Removed** |
| 15 | `DIR_019` | `1.41 GiB` | 232 | **Removed** |
| 16 | `DIR_023` | `958.9 MiB` | 1,080 | Still on phone (in `<BACKUP_ROOT>`, unverified) |
| 17 | `DIR_014` | `948.7 MiB` | 212 | Still on phone (SHA-256 verified in `<BACKUP_ROOT>`) |
| 18 | `DIR_048/Databases` | `916.8 MiB` | 7 | **Cleared** |
| 19 | `DIR_051` | `892.2 MiB` | 200+ | Still on phone (rebuildable cache) |
| 20 | `DIR_024` | `602.3 MiB` | 114 | Still on phone (**NOT** in `<BACKUP_ROOT>`) |

---

## 4. Baseline Top 30 Largest Files (Excl. `DIR_057` Private Vault)

| Rank | File Token | Folder ID | Apparent Size (Real if Sparse) | Type | Status |
|---:|---|---|---:|---|---|
| 1 | `FILE_WA_DB_004` | `DIR_047/Databases` | `3,434.1 MiB` | `.crypt14` | **Kept** |
| 2 | `FILE_WA_DB_001` | `DIR_047/Databases` | `3,067.2 MiB` | `.crypt14` | **Deleted** |
| 3 | `FILE_WA_DB_003` | `DIR_047/Databases` | `2,602.4 MiB` | `.crypt14` | **Deleted** |
| 4 | `FILE_WA_DB_002` | `DIR_047/Databases` | `2,601.2 MiB` | `.crypt14` | **Deleted** |
| 5 | `FILE_BR_TMP_001` | `DIR_052` | `1,445.6 MiB` (`172 KiB` real) | temp | **Deleted** |
| 6 | `FILE_BR_TMP_002` | `DIR_053` | `1,152.8 MiB` (`30 MiB` real) | temp | **Deleted** |
| 7 | `FILE_BR_TMP_003` | `DIR_052` | `820.1 MiB` (`19 MiB` real) | temp | **Deleted** |
| 8 | `GALLERY_CACHE_01` | `DIR_051` | `354.3 MiB` | cache | On phone |
| 9 | `GALLERY_CACHE_02` | `DIR_051` | `239.5 MiB` | cache | On phone |
| 10 | `FILE_SCR_REC_001` | `DIR_023` | `217.8 MiB` | `.mp4` | On phone |
| 11 | `GALLERY_CACHE_03` | `DIR_051` | `199.1 MiB` | cache | On phone |
| 12–17 | `FILE_W4B_DB_001`–`005`, `007` | `DIR_048/Databases` | `151.9–153.3 MiB` each | `.crypt14` | **Deleted** |
| 18 | `FILE_BR_TMP_004` | `DIR_052` | `131.7 MiB` | temp | **Deleted** |
| 19 | `FILE_VID_001` | `DIR_019` | `130.9 MiB` | `.mp4` | **Deleted** (verified copy in `<BACKUP_ROOT>`) |
| 20 | `FILE_VID_002` | `DIR_013` | `130.6 MiB` | `.mp4` | **Deleted** (verified copy in `<BACKUP_ROOT>`) |
| 21 | `FILE_SNT_TMP_001` | `DIR_043` | `129.4 MiB` | `.tmp` | On phone |
| 22 | `FILE_BR_TMP_005` | `DIR_052` | `124.0 MiB` | temp | **Deleted** |
| 23 | `FILE_VID_003` | `DIR_013` | `114.5 MiB` | `.mp4` | **Deleted** (verified copy in `<BACKUP_ROOT>`) |
| 24 | `FILE_BR_TMP_006` | `DIR_052` | `89.9 MiB` (`11 MiB` real) | temp | **Deleted** |
| 25 | `FILE_VID_004` | `DIR_021` | `83.7 MiB` | `.mp4` | On phone (verified copy in `<BACKUP_ROOT>`) |
| 26 | `FILE_VID_005` | `DIR_013` | `82.6 MiB` | `.mp4` | **Deleted** (verified copy in `<BACKUP_ROOT>`) |
| 27 | `FILE_DOC_001` | `DIR_021` | `75.4 MiB` | `.pdf` | On phone (verified copy in `<BACKUP_ROOT>`) |
| 28 | `GALLERY_CACHE_04` | `DIR_051` | `74.8 MiB` | cache | On phone |
| 29 | `FILE_VID_006` | `DIR_013` | `69.5 MiB` | `.mp4` | **Deleted** (verified copy in `<BACKUP_ROOT>`) |
| 30 | `FILE_VID_007` | `DIR_013` | `66.4 MiB` | `.mp4` | **Deleted** (verified copy in `<BACKUP_ROOT>`) |

---

## 5. Top Applications by Storage (`dumpsys diskstats` Baseline, Anonymized)

| Rank | App Category / Role | App (MiB) | Data (MiB) | Cache (MiB) | Total (MiB) | Live Audit Notes |
|---:|---|---:|---:|---:|---:|---|
| 1 | Primary Messaging App (`DIR_047`) | 249.3 | 41,057.9 | 117.8 | **41,425.1** | `8.08 GiB` DBs cleaned; `24.06 GiB` left on `/sdcard` |
| 2 | Business Messaging App (`DIR_048`) | 119.1 | 2,363.6 | 38.1 | **2,520.8** | `~2.12 GiB` cleared from `/sdcard` |
| 3 | System Gallery (`DIR_051`) | 36.3 | 1,107.4 | 900.6 | **2,044.3** | `892 MiB` cache still rebuildable |
| 4 | App Store (`DIR_050`) | 125.4 | 1,886.7 | 7.6 | **2,019.6** | `1.78 GiB` `DIR_050` cleared |
| 5 | Speech / TTS Service | 114.7 | 1,518.3 | 0.1 | **1,633.1** | Offline voice packs |
| 6 | Core Mobile Services | 356.0 | 998.4 | 8.6 | **1,363.1** | Do not clear |
| 7 | Browser B (`DIR_053`) | 261.3 | 560.5 | 371.2 | **1,193.0** | `79 MiB` partials cleared; internal cache left |
| 8 | Browser A (`DIR_052`) | 269.4 | 745.5 | 159.3 | **1,174.1** | `421 MiB` partials cleared; internal cache left |
| 9 | Photo Editor App *(uninstalled)* | 148.3 | 931.2 | 0.0 | **1,079.5** | Stale entry; confirmed absent live |
| 10 | Search / Assistant App | 402.2 | 513.2 | 29.4 | **944.8** | System app |
| 11 | OEM System Browser | 534.4 | 354.0 | 0.0 | **888.5** | Updated system app (pending decision) |
| 12 | Cloud Drive App | 70.1 | 717.8 | 1.0 | **788.9** | Offline cache (pending decision) |
| 13 | Social Media App A | 176.4 | 504.9 | 97.7 | **779.0** | Cache clearable |
| 14 | Private Vault (`<APP_VAULT>` / `DIR_057`) | 51.2 | 692.0 | 12.7 | **755.9** | **Protected — DO NOT DELETE** |
| 15 | Social Video Editor App | 159.4 | 478.9 | 60.0 | **698.3** | Cache clearable |
| 16 | Third-Party Video Client | 276.5 | 214.5 | 200.0 | **691.0** | Cache clearable |
| 17 | Cloud Photos App | 223.6 | 391.4 | 62.4 | **677.4** | Cache clearable |
| 18 | Keyboard App | 166.0 | 461.4 | 16.2 | **643.5** | Language/prediction data |
| 19 | Third-Party Patch Manager | 5.1 | 596.5 | 0.3 | **601.9** | Likely cached patched APK builds |
| 20 | Official Video App | 216.5 | 332.1 | 6.9 | **555.5** | Redundant if using alt client |

*(Exact per-package names for all 350 entries remain solely in local private scratch.)*

---

## 6. Primary Messaging Year-by-Year Breakdown (`DIR_047`, Current Live `~24.06 GiB`)

| Subfolder | Total | Files | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Video | `4.97 GiB` | 1,625 | `2.6 MiB` | `1.0 MiB` | `910.2 MiB` | `1.39 GiB` | `2.68 GiB` |
| Voice Notes | `4.08 GiB` | 112,121 | `390.2 MiB` | `668.0 MiB` | `1.27 GiB` | `442.5 MiB` | `1.35 GiB` |
| Stickers | `3.99 GiB` | 58,584 | *(flat dir; filename-dated `STK-YYYY*`)* | — | — | — | — |
| DB Backup (`FILE_WA_DB_004`) | `3.35 GiB` | 1 | — | — | — | — | `3.35 GiB` |
| Images | `2.53 GiB` | 14,086 | `60.0 MiB` | `180.5 MiB` | `315.8 MiB` | `757.6 MiB` | `1.25 GiB` |
| Documents | `2.43 GiB` | 1,227 | — | `2.9 MiB` | `196.8 MiB` | `471.4 MiB` | `1.77 GiB` |
| `.Links` | `1.69 GiB` | 40,872 | — | — | — | — | — |
| Sticker Backups + Excluded | `499 MiB` | 3,972 | — | — | `147.3 MiB` | `39.0 MiB` | `312.2 MiB` |
| `.Shared` + `.StickerThumbs` | `241 MiB` | 2,123 | — | — | — | — | `241 MiB` |
| Audio | `204 MiB` | 1,100 | `7.1 MiB` | `52.0 MiB` | `48.5 MiB` | `22.8 MiB` | `73.4 MiB` |

---

## 7. Remaining Recoverable Storage Opportunities (Live, Not Cleaned)

| Tier | Items | Est. Real Savings |
|---|---|---:|
| **Low-Risk Leftovers & Caches** | `DIR_002` trashed leftovers (`2.24 GiB`) + `DIR_051` (`892 MiB`) + `DIR_040`/`DIR_041` (`458 MiB`) + `DIR_054` (`321 MiB`) + `DIR_047` `.Shared`/`.StickerThumbs` (`241 MiB`) + `DIR_043` `.tmp` (`207 MiB`) + `DIR_055` (`163 MiB`) + `DIR_056` (`108 MiB`) + `DIR_042` (`10 MiB`) | **`~4.6 GiB`** (+ **`~0.5–1.0 GiB`** internal app caches = **`~5.1–5.6 GiB`**) |
| **Verified Backup Offload** | `DIR_014` (`948.7 MiB`) + `DIR_021` root non-images (`~896 MiB`) | **`~1.8 GiB`** |
| **Review / Date-Wise Messaging** | `DIR_047` Stickers (`3.99 GiB`), `.Links` (`1.69 GiB`), Voice Notes (`4.08 GiB`), old Video/Images/Docs (`2022–2025` ≈ `~5.4 GiB` excl. Stickers) | **`~5–15+ GiB`** |
| **Apps / Unverified Albums** | OEM Browser (`889 MiB`), Cloud Drive cache (`718 MiB`), TTS offline voices (`1.48 GiB`), `DIR_022` (`3.08 GiB` after verifying), `DIR_023` (`959 MiB` after verifying) | **`~3–7 GiB`** |
