# Fl!t — DFIR Write-up

**Flag:** `bi0sctf{dr0n3yyyy_c0m3_t0_m3}`

The profile archive contained a nested `flyWithMe.zip` with the ArduPilot logs. The NTFS `$I30` metadata for the downloaded ZIP placed its installation at **2026-12-04 19:54:23 UTC**. PowerShell history showed the download URL, `http://192.168.204.151:8000/flyWithMe.zip`; its UTF-16LE MD5 matched the Cryptnet URL-cache key **339F72D1185C8A1596E475BDB48C4E60**.

In `001.BIN`, the first GPS position was **13.0542, 80.2837**, which rounds to **13.05, 80.28**. The final `MODE` record was aligned to GPS time at **2026-12-04 12:44:26.182553 UTC**, accepted in the challenge’s format as **2026-12-04 12:44:26.18**. The log contained 14 `MODE` records; counting the entries after the initial state gave the accepted transition count of **13**.

An unsaved Windows Notepad tab under `AppData/Local/Packages/Microsoft.WindowsNotepad_8wekyb3d8bbwe/LocalState/TabState` contained the interrupted ground-station note: **192.168.56.110:14550**. Submitting these findings returned the flag above.

---
* [🔙 Back to GeneralSkills Directory](../)
* [🔙 Back to GeneralSkills Index Directory](../INDEX.md)
* [🔙 Back to Main Directory](../../README.md)
