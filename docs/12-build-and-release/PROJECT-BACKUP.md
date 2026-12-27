# PROJECT-BACKUP.md — Android Phone-Only Backup & Recovery Plan: Rillstone

**Developer:** Jaya Prakash Sahu · **Cost:** **$0** (no paid backup services).

## 1. Backup Tiers (3-2-1 Adapted for Phone-Only Dev)
| Copy | Location | Frequency | What Is Saved |
| --- | --- | --- | --- |
| **Copy 1 (Live)** | Vivo `/storage/emulated/0/Documents/rillstone_vs/` | Continuous | Active Godot project |
| **Copy 2 (Local Snapshot)** | Vivo `/storage/emulated/0/Download/rillstone_backups/YYYYMMDD_tag.zip` | Before every milestone / risky sync | Full project ZIP (excl. `.godot/` cache) |
| **Copy 3 (Off-Device)** | Free **private** Git remote OR **private Google Drive** folder | End of every work session | Project ZIP + blueprint docs |

## 2. Release Keystore Safety (Critical!)
- Save `rillstone-release.keystore` + password in **2 separate private offline/encrypted locations** (e.g., private encrypted archive in Google Drive + trusted family USB/secondary device offline copy). **Losing it without Play App Signing prevents future updates!**
- **Never** commit keystore files to public Git or paste passwords into AI chat prompts!

## 3. Accidental-Delete Recovery Procedure
1. **STOP writing** to the project directory immediately.
2. Restore latest clean Git commit (`git restore .` / `git checkout <tag>`) **OR** extract latest `YYYYMMDD_tag.zip` into a **new folder** (`rillstone_vs_recovered/`).
3. Verify `project.godot` + `scripts/` + `data/` integrity before reopening in Godot 4.8.
4. Keep the damaged folder untouched until recovery is verified working!
