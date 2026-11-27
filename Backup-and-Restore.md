# Backup &amp; Restore

ARK-Launcher can back up your home layout and settings to a **file you keep yourself**, so you can move to a new phone or recover after a reset.

Open **Settings ▸ Backup** to find export and import.

> **Since 0.7.12** the app has no Google Drive auto-backup any more (the launcher is now fully FOSS), and it opts out of Android's system backup — the file you export is the only backup. Backups you made to Drive with an older version stay in your Drive's app-data folder; remove them via Drive ▸ Settings ▸ Manage apps.

## What's included

A backup contains:

- your **home layout** — app positions across pages, the dock, and **folders**,
- **pinned shortcuts** and placed **widgets**,
- your **settings** (columns, labels, gestures, icon pack, status bar, and the rest).

Device-specific bookkeeping (such as the last-backup timestamp) is not included. Nothing about the apps of a private space (Android 15 and later) is in a backup either. The base colour travels with the settings; with *Chameleon*, the colour is read from the new phone's own wallpaper.

## File backup (export / import)

- **Export:** *Settings ▸ Backup ▸ Export* writes a `.json` file wherever you choose (Downloads, a cloud folder, a file manager, …). Keep it somewhere safe. From 0.8.2 the suggested file name carries the date and time (`ARK-Launcher-backup-2026-10-01_08-40.json`), so each backup gets its own name.
- **Import:** *Settings ▸ Backup ▸ Import* reads a file you pick and restores it.
- **Open with / Share** (0.9.3+): open a backup `.json` from a file manager, or share it from another app, and choose ARK-Launcher — it asks before it restores. On Android 12 and later other apps' overlays are hidden while that dialog is shown, so none can cover or trick it.
- If Android's storage service blocks reading the file, ARK says so instead of failing silently: pick the file from *Downloads* instead of the phone's storage folders, or open it with ARK-Launcher from another file manager app (0.9.3+).

A restore is a **full replace** of your current layout and settings.

## Profiles and backups (1.3.0+)

With **[profiles](Profiles)**, a backup file holds **one profile**, the one in use; the export button names it. Restoring a file replaces the profile in use and **removes the other profiles**. The confirmation names them before anything is changed.

Since 1.3.1 the suggested file name carries the profile's name when there are several profiles (`ARK-Launcher-backup-Work-2026-11-27_08-00.json`), so the files of different profiles are told apart.

## Restoring widgets

Widget IDs are specific to each device, so a restored widget can't be reconnected automatically. Instead, each restored widget comes back as a **"Tap to set up" placeholder** in its original position and size. **Tap the placeholder** to reconnect it — Android shows its permission dialog and the placeholder turns into the live widget. If you don't want a restored widget, long-press its placeholder to remove it.

A widget is restored only if its app is still installed on the new device.

## Tips

- After restoring to a **new phone**, install the apps you had first, then restore — apps that aren't installed are skipped.
- Widgets re-fetch their own content after you reconnect them; the backup restores their placement, not their internal data.
