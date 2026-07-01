# Backup &amp; Restore

Arkikeskus Launcher can back up your home layout and settings, so you can move to a new phone or recover after a reset. There are two options — a **file** you keep yourself, and optional **Google Drive** auto-backup.

Open **Settings ▸ Backup** to find both.

## What's included

A backup contains:

- your **home layout** — app positions across pages, the dock, and **folders**,
- **pinned shortcuts** and placed **widgets**,
- your **settings** (columns, labels, gestures, icon pack, status bar, and the rest).

Device-specific data (Google Drive tokens, backup timestamps) is not included, so a restore never overwrites another device's Drive state.

## File backup (export / import)

- **Export:** *Settings ▸ Backup ▸ Export* writes a `.json` file wherever you choose (Downloads, Drive, a file manager, …). Keep it somewhere safe.
- **Import:** *Settings ▸ Backup ▸ Import* reads a file you pick and restores it.

A restore is a **full replace** of your current layout and settings.

## Google Drive auto-backup

- Turn on **Google Drive backup** and sign in. Backups are stored privately in your Drive **app-data folder** (they don't clutter your visible Drive).
- Choose a schedule (daily or weekly) and optionally restrict it to **Wi-Fi only** and/or **while charging**.
- **Restore from Drive:** the list shows each backup's **date and time**, with the newest marked **Latest**, so you always know which one to pick.

## Restoring widgets

Widget IDs are specific to each device, so a restored widget can't be reconnected automatically. Instead, each restored widget comes back as a **"Tap to set up" placeholder** in its original position and size. **Tap the placeholder** to reconnect it — Android shows its permission dialog and the placeholder turns into the live widget. If you don't want a restored widget, long-press its placeholder to remove it.

A widget is restored only if its app is still installed on the new device.

## Tips

- After restoring to a **new phone**, install the apps you had first, then restore — apps that aren't installed are skipped.
- Widgets re-fetch their own content after you reconnect them; the backup restores their placement, not their internal data.
