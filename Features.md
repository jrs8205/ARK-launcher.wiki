# Features

A practical guide to what the launcher does and how to use it.

## Home screen &amp; dock

- **Paged home screen** with **free icon placement** — put icons anywhere on the grid, not just the next free slot.
- **Drag and drop** icons within a page, **across pages** (drag to the screen edge to flip), and between the home grid and the dock.
- **Dock** of favourite apps at the bottom. Drag apps in and out; long-press and drag sideways to reorder.
- **Remove** an item by dragging it up to the **Remove** pill at the top of the screen.
- **Lock desktop** — a toggle in *Settings ▸ Home* that prevents accidental moving, removing, or adding of items. Taps still launch apps.
- **App menu** — long-press an icon for app info, **Edit** (its icon and name, 0.9.3+; *Rename* before), remove, uninstall and the app's **shortcuts**, picked the way Pixel Launcher does (0.8.9+): the app's fixed shortcuts first, then up to two dynamic ones, each with its own icon. Pinned shortcuts follow the app's changes: a new name or icon shows at once, a disabled one turns grey and explains itself on tap, and one the system no longer has is removed. An app with home-screen widgets also gets a **Widgets** row that opens the widget picker on that app's widgets (0.8.9+; on the home screen, in the dock, inside a folder and in the app drawer).
- **Other apps can add to the home screen** (0.8.9+): a browser's *Add to Home screen* or *Install app*, a conversation shortcut from a chat app, an app's own *Add widget* button. ARK-launcher shows its own confirmation with the app's name, a preview and the size, then puts the item on the first free spot — a new page at the end if every page is full. Nothing already on the home screen moves. A locked desktop, a work-profile widget, a widget too big for the grid or a full home screen is explained instead of added.
- **The menu opens while you hold** (0.9.3+): an icon's menu opens as soon as the icon lifts under your finger after the long-press delay — no need to let go; move on from there to drag the icon instead.
- **Opening animation** (0.9.3+): an app opens with a zoom from the icon you tapped — on the home screen, the dock, in folders, the app drawer and its search — as in Pixel Launcher.
- **Pages** appear when you drop an icon onto a new one, and an optional page indicator shows your position (its dots have a soft shadow, so they show on light wallpapers too, 0.8.8+). The **page menu** (long-press the home background, 0.8.0+) adds a page to the left or right, sets the **home page** (its dot wears a ring, or shows a house icon if you pick that under Settings ▸ Home ▸ *Home page marker*, 0.8.6+; HOME returns there and the launcher opens there) and removes an empty page. Pages you add stay even while empty.
- **Infinite scrolling** (0.8.8+, on by default; *Settings ▸ Home screen ▸ Infinite scrolling*): after the last page comes the first again, in both directions, following your finger. Dragging is unchanged: a drag never wraps, and holding an icon at the right edge still opens a new page. With a *Left edge* app set, the swipe right on the first page keeps opening it, so the first page wraps only forwards. With infinite scrolling off, or with a single page, both ends stop with Android's edge stretch and show *No more pages*.

## App drawer &amp; universal search

Swipe up to open the drawer. The single search box finds:

- installed **apps**,
- common **system settings** pages — type "wifi", "battery", "bluetooth", … to jump straight to them,
- **contacts** (opt-in; needs the *Read contacts* permission),
- a **calculator / unit converter** — type `12*7` or `100 cm to in`.

An optional **most-used apps** row can appear above the alphabetical list. You can also **hide apps** from the drawer and restore them later from settings. By default the drawer reopens scrolled back to the top on every open; turn off *Settings ▸ Drawer ▸ Always open at top* if you'd rather it remembers your last scroll position. The drawer opens with a soft top edge — rounded corners and a shadow that square off as it opens — and the home screen dims behind it (0.9.3+).

**Work profile (0.9.2+).** When the phone has a work profile, the drawer shows **Personal | Work** tabs under the search box. The Work tab lists the work profile's apps with the work badge, and a floating **Pause work apps** button pauses the profile; while it is paused, a card with **Unpause** replaces the grid (pausing needs ARK-launcher as the default home app). Search covers both profiles. The tabs appear and disappear on their own as the profile is set up, paused or removed; without a work profile the drawer looks as before.

## Widgets

- **Add** a widget from the empty-area menu (long-press the home background ▸ *Widgets*). The picker is a searchable gallery of large previews: **drag a preview** to the spot you want, or tap **Add**.
- **Move** a widget in one gesture: long-press it and keep dragging. Hold it at a screen edge to change pages, or drop it on *Remove*. **Resize** it by long-pressing without moving, then dragging the handles.
- **Reconfigure** widgets that support it. A widget can be resized up to the **full width** of the grid (edge to edge) with the side handles.
- The built-in clock, battery, notifications and people widgets adapt their layout to their size; *Settings ▸ Home screen ▸ Themed backgrounds for built-in widgets* switches them from the translucent style to theme colours.
- **Collection widgets** (chat lists, calendars, …) scroll in place.

## Clock & calendar widget

The launcher also has its own built-in widget: a large clock, the date, your **next alarm**, the **next calendar event** (7-day lookahead) and the **current weather** with your locality (data by [Open-Meteo](https://open-meteo.com/)).

- New installs get it automatically at the top of the first page; add it any time from the widget picker's **ARK-launcher** section.
- Long-press to move or resize — the content scales with the size.
- Tap the clock to open your clock app, the date to open the calendar, and the event to open it in your calendar app.
- The event row needs the *Calendar* permission and the weather a *coarse location* permission — both asked with a tap in the widget itself. The weather slot can be turned off in *Settings ▸ Home ▸ Weather in the widget*.
- The place name comes from your phone's own location service. Some phones have none; on those, *Settings ▸ Home ▸ Place name from the internet* (0.8.3+, off by default) looks it up from [BigDataCloud](https://www.bigdatacloud.com/) instead.

## People widget (0.8.0+)

A built-in widget (Widgets ▸ ARK-launcher ▸ People) that shows your **messages, missed calls and mail grouped by person**, across apps, as tiles. A tile is grey while quiet, takes the accent colour while something is unread (fading over two hours) and goes quiet again when dismissed; people you **pin** keep a tile even when quiet.

- **Tap** opens the newest message in its app. **Swipe sideways** dismisses everything behind the tile. **Long-press** offers open, reply from the tile, call, dismiss, contact, pin, and *Link to a person…* for merging a differently spelled name into the right tile.
- **Other apps' notifications** (news, deliveries, system) show as tiles grouped by app after the people; switch them off in *Settings ▸ Home screen*.
- Tiles pack into the widget's footprint; whatever doesn't fit folds into a "+N" tile. Stretch the widget to the whole grid for a tile-only page.
- **Privacy** (*Settings ▸ Home screen ▸ People widget privacy*): sender and message, sender only, or count only.
- **Batch delivery** (off by default): messages from people who aren't pinned wait in the launcher until the times you set (default 08:00, 12:00, 17:00). Only the launcher's tiles, dots and status bar wait; Android's shade, sounds and pop-ups work normally. Pinned people, missed calls and one-time codes come through at once, and turning batching off releases everything.

Needs notification access (the widget asks for it). Contacts are used only if contact search is already on. Everything stays on the device.

## First-run setup

A fresh install starts with a short intro: set ARK-launcher as your default launcher, learn the core gestures and grant the permissions in one place (you can skip it — everything is still asked in context where it's needed). New installs also start with a ready-made dock: phone, messages, settings, browser and camera.

Until ARK-launcher is your default home app, a card on the home screen offers to set it. *Not now* closes it for good on that phone (0.8.8+); *Settings ▸ Set as default launcher* stays available.
- Widgets are included in backups — see [Backup &amp; Restore](Backup-and-Restore).

## Folders

- **On the home screen:** drop one app onto another to create a folder — from the home screen, from the app drawer or from the dock (0.8.9+); dropping an app onto a folder adds it there. Open a folder to rename or launch apps; drag a folder like any icon. The icon beside the open folder's name gives the folder **an icon of its own** in place of the preview of its apps — from an icon pack or a gallery picture, saved at once; *Original* brings the preview back (0.9.3+, home and drawer folders). **Long-press an app inside the open folder** for the same menu as on the home screen — app info, rename, *Remove from folder*, uninstall and the app's shortcuts (0.8.9+).
- **Rearrange and take out (0.9.0+):** the open folder is a card over the home screen; its name is edited at the top, and Back or a tap outside closes it. Long-press an app and **drag it to another slot** to reorder the folder — the other apps slide out of the way. **Drag it past the folder's edge** to drop it on a home cell (onto another app makes a folder, onto a folder adds it there), on the dock when there is room, or on *Remove* at the top to take it off the home screen; the folder closes after the drop. A folder left with one app turns back into that app's icon. Screen readers stay inside the open folder: the home screen behind it is out of reach until it closes.
- **In the app drawer:** create drawer folders from *Settings ▸ Drawer* to group apps in the drawer itself.

## Icons

- **[Third-party icon packs](Icon-Packs)** — apply an installed icon pack across home, dock, drawer and folders.
- **Material You themed icons** — monochrome, tinted to your system colours (on supported Android versions).
- **Icon size** — the *Icon size* slider in Settings (80–130 %) scales the icons on the home screen, in the dock and in the app drawer; an icon never grows past its cell (0.9.0+). The size sliders (icon, label text, notification badge) show their value as a percent, move in 5 % steps with a small tick, and a *Default* button appears whenever the value is off 100 % (0.9.1+).
- **App-label text size and colour**, adjustable per your taste, and **one- or two-line labels**: a *Two-line labels* switch for the home screen (off by default) and one for the app drawer (on by default) lets long names wrap instead of being cut off (0.7.16+).
- **Your own icon and name for an app** (0.9.3+) — *Edit* in the long-press menu shows the app's icon and name: type a new name, or tap the icon to pick another — *Original*, a picture *From gallery* (cut to your phone's icon shape) or any icon of an installed icon pack, with a search and the pack's own match for the app first, marked *Suggested*. The picked icon shows everywhere the app does (home, dock, drawer, folders, search). *Reset to default* brings back the app's own name and icon. An icon from a pack travels in a backup; a gallery picture stays on the phone.

## Gestures

Configure these in *Settings ▸ Gestures*:

- **Swipe up** → open the app drawer.
- **Swipe down** → open the notification shade.
- **Left-edge swipe** → launch an app of your choice.
- **Double-tap** empty home-screen space → lock the screen (0.7.12+; uses a minimal accessibility service that reads nothing — enable it in the system accessibility settings).
- **Back** (gesture or button) on the bare home screen does nothing (0.8.9+). Overlays still close first: the drawer, an open folder, a menu.
- **Long-press delay** (0.9.1+) — how long an icon is held before its menu opens or it can be moved, from half to twice your phone's own delay, shown in milliseconds; a *Default* button returns to the system delay. It applies everywhere in the launcher (home screen, dock, folders, app drawer, widgets); Android's accessibility *Touch & hold delay* still works underneath it.

## Status bar (optional)

An optional themed status bar shows the clock, live indicators (Wi-Fi, mobile signal, Bluetooth, battery, alarm, Do-Not-Disturb, and more) and notification icons, with dynamic colours. Turn it on in *Settings ▸ Home*, and optionally hide the system status bar for a full-screen look. The darkness of the bar's background reads as a percent — 0 % transparent to 100 % solid, in 5 % steps, with a chip back to the 60 % default (0.9.3+).

The phone's own status bar icons (clock, battery, signal) follow what is behind them — the wallpaper, ARK's own bar or the open app drawer — instead of the phone's light or dark mode, so they stay readable on any wallpaper (0.9.3+).

## Lock and unlock sounds (0.9.3+)

*Settings ▸ Sounds ▸ Lock and unlock sounds* (off by default) plays a sound of your own when the phone locks and when you unlock it — each picked from a file (mp3, wav, ogg, m4a, flac, …) or from the phone's own sounds, with a play button to try it. Sounds play at the system sounds volume, are cut at 3 seconds with a short fade, and never play when the phone is silent or on vibrate, in Do not disturb or during a call. Android doesn't let an app change or mute the phone's own lock sound, so the setting links to the system's sound settings for that.

## Notifications

- **Notification dots / badges** on app icons — a plain dot or a Nova-style count. Needs notification access.
- A built-in **notifications widget** (one row per app, tap to open) and the **[People widget](#people-widget-080)** (by person, with optional batch delivery).

## Customization summary

From **Settings** you can adjust: home / dock / drawer **grid columns**, **labels** (show/hide, one or two lines, size, colour), **dock opacity**, the **page indicator** and its **home page marker** (ring or house icon), **infinite scrolling**, **themed icons** and **icon packs**, the **status bar**, **gestures**, **notification** style, the **people widget's privacy and batch delivery**, the **home page**, **drawer search** sources, and more.

## Keeping up to date

Updates come from the [GitHub Releases](https://github.com/jrs8205/ARK-launcher/releases) page — *Settings ▸ Updates ▸ Check for updates* opens it — or automatically through [F-Droid](https://f-droid.org/packages/org.arkikeskus.launcher/), or [Obtainium](https://github.com/ImranR98/Obtainium) with this repository as the source. (The in-app updater was removed in 0.7.12.)
