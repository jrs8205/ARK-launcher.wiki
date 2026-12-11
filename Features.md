# Features

A practical guide to what the launcher does and how to use it.

## Home screen &amp; dock

- **Paged home screen** with **free icon placement** — put icons anywhere on the grid, not just the next free slot.
- **Drag and drop** icons within a page, **across pages** (drag to the screen edge to flip), and between the home grid and the dock.
- **Dock** of favourite apps and folders at the bottom. Drag apps in and out; long-press and drag sideways to reorder. Drop an app onto a dock app to make a folder there, or drag a home folder into the dock (0.9.7+). A swipe up from the dock opens the app drawer, as from anywhere on the home screen (1.0.0+). *Settings ▸ Dock ▸ Space below the dock* lifts the dock so the thumb reaches it on a tall phone (1.0.2+).
- **Dock settings (1.4.0+):** *App drawer button* puts a button that opens the app drawer at the start, in the middle or at the end of the dock, and *Space above the dock* and *Space at the sides of the dock* set the room around it (down to none between the page dots and the dock).
- **Remove** an item by dragging it up to the **Remove** pill at the top of the screen.
- **Lock desktop** — a toggle in *Settings ▸ Home screen* that prevents accidental moving, removing, or adding of items. Taps still launch apps, and a long press still opens an app's menu with the rows that change nothing there: the app's shortcuts, *App info* and *Uninstall* (1.3.0+). Each [profile](Profiles) has a lock of its own.
- **Home menu from the page dots (1.4.0+):** a long press on the page dots, or on the launcher's own status bar, opens the home screen's menu also on a page that is full of icons and widgets. The menu has *Lock desktop* / *Unlock desktop*.
- **App menu** — long-press an icon for app info, **Edit** (its icon and name, 0.9.3+; *Rename* before), remove, uninstall and the app's **shortcuts**, picked the way Pixel Launcher does (0.8.9+): the app's fixed shortcuts first, then up to two dynamic ones, each with its own icon. Pinned shortcuts follow the app's changes: a new name or icon shows at once, a disabled one turns grey and explains itself on tap, and one the system no longer has is removed. An app with home-screen widgets also gets a **Widgets** row that opens the widget picker on that app's widgets (0.8.9+; on the home screen, in the dock, inside a folder and in the app drawer).
- **Other apps can add to the home screen** (0.8.9+): a browser's *Add to Home screen* or *Install app*, a conversation shortcut from a chat app, an app's own *Add widget* button. ARK-Launcher shows its own confirmation with the app's name, a preview and the size, then puts the item on the first free spot — a new page at the end if every page is full. Nothing already on the home screen moves. A locked desktop, a work-profile widget, a widget too big for the grid or a full home screen is explained instead of added.
- **Pinned shortcuts in the dock and in folders (1.4.0+):** a pinned shortcut (a web page from the browser, a chat or any other) can be dragged into the dock as a tile of its own, into a folder on the home screen or in the dock, or onto another icon to make a folder. It starts from where it is, can be reordered and dragged out again; a hold on it offers its own icon, and inside a folder also *Remove from folder*.
- **ARK-Launcher's own icon (1.4.0+)** on the home screen or in the dock opens the launcher's settings.
- **The menu opens while you hold** (0.9.3+): an icon's menu opens as soon as the icon lifts under your finger after the long-press delay — no need to let go; move on from there to drag the icon instead. A menu too tall for its room draws its rows closer, so it need not scroll (1.3.0+).
- **Opening animation** (0.9.3+): an app opens with a zoom from the icon you tapped — on the home screen, the dock, in folders, the app drawer and its search — as in Pixel Launcher.
- **Pages** appear when you drop an icon onto a new one, and an optional page indicator shows your position (its dots have a soft shadow, so they show on light wallpapers too, 0.8.8+). The **page menu** (long-press the home background, 0.8.0+) adds a page to the left or right, sets the **home page** (its dot wears a ring, or shows a house icon if you pick that under Settings ▸ Home screen ▸ *Home page marker*, 0.8.6+; HOME returns there and the launcher opens there) and removes an empty page. Pages you add stay even while empty.
- **Infinite scrolling** (0.8.8+, on by default; *Settings ▸ Home screen ▸ Infinite scrolling*): after the last page comes the first again, in both directions, following your finger. Dragging is unchanged: a drag never wraps, and holding an icon at the right edge still opens a new page. With a *Left edge* app set, the swipe right on the first page keeps opening it, so the first page wraps only forwards. With infinite scrolling off, or with a single page, both ends stop with Android's edge stretch and show *No more pages*.
- **Rows and page speed** (0.9.6+; *Settings ▸ Home screen*): up to ten rows on a page, and *Page switch speed* — normal, fast or fastest — for swipes, the Home button, drags and accessibility paging.
- **Glass layer over the wallpaper** (1.0.5+; *Settings ▸ Home screen*): an optional frosted sheet behind the icons and the bars, from the top of the screen to the bottom, with a strength slider. The system bars' icons turn dark or light to stay readable over it.
- **Charging animation** (1.2.0+, on by default; *Settings ▸ Appearance ▸ Charging animation*): a short glow in the theme's colour rises from the bottom of the home screen when the charger is connected, and the battery in the launcher's own status bar fills from its level while the phone charges. Nothing moves when the system's animations are off.
- **Wallpaper scrolling** (1.1.0+, on by default; *Settings ▸ Home screen ▸ Wallpaper scrolling*): the wallpaper moves with the home pages as you swipe. Turn it off for a wallpaper that stays still.

## Profiles (1.3.0+)

Up to eight home screens of your own, each with its own pages, dock, widgets, folders, grid and look, and one in use at a time: *Settings ▸ Profiles*. Since 1.3.1 a profile is also switched from the home screen: the *Profiles* row of the home screen's menu, or a one-cell **Switch profile** widget. See **[Profiles](Profiles)**.

## App drawer &amp; universal search

Swipe up to open the drawer. The single search box finds:

- installed **apps**,
- common **system settings** pages — type "wifi", "battery", "bluetooth", … to jump straight to them,
- **contacts** (opt-in; needs the *Read contacts* permission),
- a **calculator / unit converter** — type `12*7` or `100 cm to in`.

An optional **most-used apps** row can appear above the alphabetical list. You can also **hide apps** from the drawer and restore them later from settings. By default the drawer reopens scrolled back to the top on every open; turn off *Settings ▸ App drawer ▸ Always open at top* if you'd rather it remembers your last scroll position. The drawer opens with a soft top edge — rounded corners and a shadow that square off as it opens — and the home screen dims behind it (0.9.3+).

**Search field at the bottom, most used apps, hidden apps (1.3.0+).** *Settings ▸ App drawer ▸ Search field at the bottom* puts the search field within reach of the thumb, with the most used apps right above it. *Count apps opened elsewhere* (off by default; needs Android's usage access, given in Android's settings) makes an app opened from a notification, a widget or another app count for the most used apps too; without it only the launcher's own launches count. *Find hidden apps in search* (off by default) lets the search show hidden apps by name; they still stay out of the app list.

**Most used apps at the bottom without the search field, a vibration (1.4.0+).** The switch is now *Search and most used apps at the bottom* and moves the most used apps to the bottom also when the search field is switched off. *Settings ▸ Gestures ▸ Vibrate when the app drawer opens* (off by default) gives a short tick when the drawer opens.

**The drawer's look.** *Settings ▸ App drawer* gives the drawer an **icon size** of its own (0.9.8+), a **background colour** or none at all with an opacity slider (0.9.7+, 1.0.0+; the text turns black or white to match, or takes a **label colour** of your own, 1.0.1+), a **picture of your own** behind the drawer with a dim for legibility (1.0.0+), and an optional **wallpaper blur** behind the rising drawer with a strength slider (Android 12+, 0.9.9+). The **search field** is as see-through as the drawer itself, and its text turns black or white by what shows through it; a solid drawer keeps the field it had (1.2.1+). *Hide apps that are on the home screen* keeps the drawer to the apps you have not placed (0.9.8+).

**Work profile (0.9.2+).** When the phone has a work profile, the drawer shows **Personal | Work** tabs under the search box. The Work tab lists the work profile's apps with the work badge, and a floating **Pause work apps** button pauses the profile; while it is paused, a card with **Unpause** replaces the grid (pausing needs ARK-Launcher as the default home app). Search covers both profiles. The tabs appear and disappear on their own as the profile is set up, paused or removed; without a work profile the drawer looks as before.

**Private space (1.1.0+, Android 15 and later).** When the phone has a private space and ARK-Launcher is the default home app, the drawer shows a **Private** tab under the search box, with *Personal* (and *Work*). While the space is locked the tab says so and offers **Unlock**; unlocked, it lists the space's apps with a **Lock** button, an **Install** tile and a shortcut to Android's **Private space settings**. While the space is unlocked the search finds its apps too, marked with a lock, and typing "private space" leads to the tab. To keep a locked space out of sight, use Android's own hide setting on Android 16, or *Settings ▸ App drawer ▸ Hide Private space when locked* on Android 15: a locked space then has no tab and is opened by typing "private space" in the drawer's search. ARK-Launcher stores nothing about private apps: they are in no backup, they get no notification dots, and their notifications appear in none of the launcher's widgets.

## Widgets

- **Add** a widget from the empty-area menu (long-press the home background ▸ *Widgets*). The picker is a searchable gallery of large previews: **drag a preview** to the spot you want, or tap **Add**.
- **Move** a widget in one gesture: long-press it and keep dragging. Hold it at a screen edge to change pages, or drop it on *Remove*. **Resize** it by long-pressing without moving, then dragging the handles.
- **Reconfigure** widgets that support it. A widget can be resized up to the **full width** of the grid (edge to edge) with the side handles.
- The built-in clock, battery, notifications and people widgets adapt their layout to their size; *Settings ▸ Widgets ▸ Themed backgrounds for built-in widgets* switches them from the translucent style to theme colours. *Widget edges align with icons* lines a widget's edges up with the icon grid (0.9.8+).
- **Collection widgets** (chat lists, calendars, …) scroll in place.

## Clock & calendar widget

The launcher also has its own built-in widget: a large clock, the date, your **next alarm**, the **next calendar event** (7-day lookahead) and the **current weather** with your locality (data by [Open-Meteo](https://open-meteo.com/)).

- New installs get it automatically at the top of the first page; add it any time from the widget picker's **ARK-Launcher** section.
- Long-press to move or resize — the content scales with the size.
- Tap the clock to open your clock app, the date to open the calendar, and the event to open it in your calendar app.
- **Lines and date format (1.4.0+):** *Show the date*, *Show the next alarm* and *Show calendar events* switch each line on or off, and *Date format* chooses *Automatic*, *Short* or *Numbers* (*Settings ▸ Widgets*). A 12-hour time fits the widget too.
- The event row needs the *Calendar* permission and the weather a *coarse location* permission — both asked with a tap in the widget itself. The weather slot can be turned off in *Settings ▸ Widgets ▸ Weather in the widget*.
- The place name comes from your phone's own location service. Some phones have none; on those, *Settings ▸ Widgets ▸ Place name from the internet* (0.8.3+, off by default) looks it up from [BigDataCloud](https://www.bigdatacloud.com/) instead.
- **Look** (1.0.5+; *Settings ▸ Widgets*): a background colour and opacity, the text size, and a weather icon that is standard, colourful or animated, in three sizes (the third since 1.3.0). Since 1.3.0 the animated icon keeps moving, a clear night shows a moon, and the temperature is in Fahrenheit where the phone's region uses it. *Tap on weather opens* picks the app the weather line opens (0.9.6+).

## People widget (0.8.0+)

A built-in widget (Widgets ▸ ARK-Launcher ▸ People) that shows your **messages, missed calls and mail grouped by person**, across apps, as tiles. A tile is grey while quiet, takes the accent colour while something is unread (fading over two hours) and goes quiet again when dismissed; people you **pin** keep a tile even when quiet.

- **Tap** opens the newest message in its app. **Swipe sideways** dismisses everything behind the tile. **Long-press** offers open, reply from the tile, call, dismiss, contact, pin, and *Link to a person…* for merging a differently spelled name into the right tile.
- **Other apps' notifications** (news, deliveries, system) show as tiles grouped by app after the people; switch them off in *Settings ▸ Widgets*.
- Tiles pack into the widget's footprint; whatever doesn't fit folds into a "+N" tile. Stretch the widget to the whole grid for a tile-only page.
- **Privacy** (*Settings ▸ Widgets ▸ People widget privacy*): sender and message, sender only, or count only.
- **Batch delivery** (off by default): messages from people who aren't pinned wait in the launcher until the times you set (default 08:00, 12:00, 17:00). Only the launcher's tiles, dots and status bar wait; Android's shade, sounds and pop-ups work normally. Pinned people, missed calls and one-time codes come through at once, and turning batching off releases everything.

Needs notification access (the widget asks for it). Contacts are used only if contact search is already on. Everything stays on the device.

## First-run setup

A fresh install starts with a short intro: set ARK-Launcher as your default launcher, learn the core gestures and grant the permissions in one place (you can skip it — everything is still asked in context where it's needed). New installs also start with a ready-made dock: phone, messages, settings, browser and camera.

Until ARK-Launcher is your default home app, a card on the home screen offers to set it. *Not now* closes it for good on that phone (0.8.8+); *Settings ▸ Set as default launcher* stays available.

Since 1.4.0, while ARK-Launcher is the default, the *Set as default launcher* row says so, and a tap opens Android's default home app page, where another launcher can be chosen.
- Widgets are included in backups — see [Backup &amp; Restore](Backup-and-Restore).

## Folders

- **On the home screen:** drop one app onto another to create a folder — from the home screen, from the app drawer or from the dock (0.8.9+); dropping an app onto a folder adds it there. Open a folder to rename or launch apps; drag a folder like any icon. The icon beside the open folder's name gives the folder **an icon of its own** in place of the preview of its apps — from an icon pack or a gallery picture, saved at once; *Original* brings the preview back (0.9.3+, home and drawer folders). **Long-press an app inside the open folder** for the same menu as on the home screen — app info, rename, *Remove from folder*, uninstall and the app's shortcuts (0.8.9+).
- **Rearrange and take out (0.9.0+):** the open folder is a card over the home screen; its name is edited at the top, and Back or a tap outside closes it. Long-press an app and **drag it to another slot** to reorder the folder — the other apps slide out of the way. **Drag it past the folder's edge** to drop it on a home cell (onto another app makes a folder, onto a folder adds it there), on the dock when there is room, or on *Remove* at the top to take it off the home screen; the folder closes after the drop. A folder left with one app turns back into that app's icon. Screen readers stay inside the open folder: the home screen behind it is out of reach until it closes.
- **Look or edit (0.9.7+):** a tap opens a folder to look at it and launch its apps; the **pencil** opens its editor, where the name and the icon are changed.
- **Opens by its icon (1.2.1+):** the home screen's open folder is a card beside the folder's own icon, with a small pointer at it, as in the app drawer: the same width, the folder's name as its title, and nothing darkened behind it. Before 1.2.1 it opened in the middle of the screen over a dimmed home screen.
- **In the middle of the screen, more rows (1.4.0+):** *Settings ▸ Folders ▸ Folders open ▸ In the middle of the screen* opens a home screen folder in the middle, with what is behind it dimmed. An open folder shows as many rows as fit before it scrolls.
- **In the dock (0.9.7+):** drop an app onto a dock app, or drag a home folder into the dock.
- **Settings ▸ Folders (1.2.1+):** every folder setting is on this one page; before 1.2.1 they were on the *Home screen*, *App drawer* and *Folder appearance* pages. *Show folder names* switches for the home screen and the app drawer (0.9.5+), *Folder columns* for 3 to 6 icons per row in an open folder (0.9.9+), and the open folder's look under the heading *Folder appearance* (1.0.5+): app names in folders on or off, the folder's icon size, row spacing, and a background colour and opacity of your own — the text turns dark or light to match.
- **Colours of their own (1.4.0+):** *Label colour in folders* sets the colour of the app names inside an open home screen folder. The app drawer's folders have their own *background colour*, *background opacity* and *label colour*.
- **In the app drawer:** create drawer folders from *Settings ▸ Folders ▸ Folders in app drawer* (under *App drawer* before 1.2.1) to group apps in the drawer itself; the list there edits them, and its *Add apps* picker has a search field (0.9.5+). In the drawer a tap opens a folder as a card by its icon and a long-press opens its editor; folders are listed A–Z or moved by hand (0.9.5+), and can lead the list or sit among the apps A–Z (0.9.9+). A long-press on an app in the opened drawer folder shows the app's menu, as in the list (1.2.1+). **Drag a drawer folder to the home screen (1.2.1+):** hold the folder and pull; a copy of it is made where you drop it on the home screen, and the drawer keeps its own. A hold without a pull still opens the folder's editor.

- **Add several apps and sort (1.2.0+):** the open home-screen folder's editor (the pencil) has *Add apps*, a searchable list where several apps are ticked and added at once, and *Sort A–Z*, which puts the folder's apps in the order of their names. An app that has an icon of its own on the home screen moves into the folder. The editor of an app drawer folder has *Sort A–Z* for its apps too (1.3.0+).

## Look and colours (1.1.0+)

*Settings ▸ Appearance ▸ Base colour* colours the whole launcher from one colour of your choice: **Orange** (the default), **Blue**, **Green**, **Violet**, **Rose**, **Teal**, **Yellow** or **Red**, **Classic** (the grey surfaces and the warm orange of the look before 1.1.0; 1.3.0+), **Black** for a look without colour, or **Chameleon**, which follows your wallpaper. Everything is coloured from it, in the light and the dark theme, and text stays readable on every colour. The shapes are softer too: grouped lists and pill-shaped controls in Settings, a pill-shaped search field and tabs in the app drawer, and grouped long-press menus.

## Icons

- **[Third-party icon packs](Icon-Packs)** — apply an installed icon pack across home, dock, drawer and folders.
- **Material You themed icons** — monochrome, tinted to your system colours (on supported Android versions). *Theme every icon* gives apps without a themed icon a one-colour silhouette of their own (0.9.9+).
- **Icon size** — the *Icon size* slider in Settings (80–130 %) scales the icons on the home screen, in the dock and in the app drawer; an icon never grows past its cell (0.9.0+). The size sliders (icon, label text, notification badge) show their value as a percent, move in 5 % steps with a small tick, and a *Default* button appears whenever the value is off 100 % (0.9.1+).
- **App-label text size and colour**, adjustable per your taste, and **one- or two-line labels**: a *Two-line labels* switch for the home screen (off by default) and one for the app drawer (on by default) lets long names wrap instead of being cut off (0.7.16+).
- **Automatic label colour** (1.3.1+; *Settings ▸ Icons ▸ Label text color ▸ Automatic*): the home screen's texts follow the wallpaper, dark on a light one and light on a dark one: app and folder names, the page dots and the built-in battery, notification and People widgets. A new install starts with it; updating keeps the colour you had.
- **Your own icon and name for an app** (0.9.3+) — *Edit* in the long-press menu shows the app's icon and name: type a new name, or tap the icon to pick another — *Original*, a picture *From gallery* (cut to your phone's icon shape) or any icon of an installed icon pack, with a search and the pack's own match for the app first, marked *Suggested*. The picked icon shows everywhere the app does (home, dock, drawer, folders, search). *Reset to default* brings back the app's own name and icon. An icon from a pack travels in a backup; a gallery picture stays on the phone.
- **Icon shapes** (1.2.0+; *Settings ▸ Icons ▸ Icon shape*) — circle, squircle, rounded square, square, teardrop, hexagon, octagon or flower for every app icon and pinned shortcut, or *System* for the phone's own shape. An older icon without layers is enlarged to fill the shape (a free-form logo stands on a plate of it). Icons from an icon pack keep the shape their pack gave them.
- **Font** (1.0.0+; *Settings ▸ Icons ▸ Font*) — one font for everything the launcher draws, from the six families Android ships.
- **Shortcut icons** (1.0.2+) — a pinned shortcut, such as a browser's web shortcut, can take an icon from an icon pack or the gallery, like an app.

## Gestures

Configure these in *Settings ▸ Gestures*:

- **Swipe up** → open the app drawer.
- **Swipe down** → open the notification shade.
- **Left-edge swipe** → launch an app of your choice.
- **Swipe up on a home folder** → open the folder's first app (optional, 0.9.8+).
- **Swipe up or down on an app icon** → open another app: pick it under *Swipe up opens* (1.0.3+) or *Swipe down opens* (1.0.5+) in the icon's *Edit* dialog, on the home screen and in the dock. *Icon swipe distance* sets how far such a swipe must travel before it fires (1.0.5+), from 100 to 1000 % (to 400 % before 1.3.0).
- **Double-tap** empty home-screen space → lock the screen (0.7.12+; uses a minimal accessibility service that reads nothing — enable it in the system accessibility settings).
- **Back** (gesture or button) on the bare home screen does nothing (0.8.9+). Overlays still close first: the drawer, an open folder, a menu.
- **Long-press delay** (0.9.1+) — how long an icon is held before its menu opens or it can be moved, from half to twice your phone's own delay, shown in milliseconds; a *Default* button returns to the system delay. It applies everywhere in the launcher (home screen, dock, folders, app drawer, widgets); Android's accessibility *Touch & hold delay* still works underneath it.

## Status bar (optional)

An optional themed status bar shows the clock, live indicators (Wi-Fi, mobile signal, Bluetooth, battery, alarm, Do-Not-Disturb, and more) and notification icons, with dynamic colours. Turn it on in *Settings ▸ Status bar and navigation*, and optionally hide the system status bar for a full-screen look. The darkness of the bar's background reads as a percent — 0 % transparent to 100 % solid, in 5 % steps, with a chip back to the 60 % default (0.9.3+).

The phone's own status bar icons (clock, battery, signal) follow what is behind them — the wallpaper, ARK's own bar or the open app drawer — instead of the phone's light or dark mode, so they stay readable on any wallpaper (0.9.3+).

*Hide system navigation bar* (1.0.5+, on the same page of Settings) hides the navigation bar on the home screen and in the app drawer; a swipe up from the bottom edge shows it for a moment.

## Screensaver (1.2.0+)

ARK-Launcher can be chosen as Android's screensaver (*Android's Settings ▸ Display ▸ Screen saver*) for a phone that is charging or docked. It has six styles — **Glow**, **Minimal**, **Night**, **Ring**, **Gauges** and **Edge** — with a large clock, the date, the next alarm, the battery's level and charging power, and the icons of unread notifications (with notification access).

- The launcher's own page, *Settings ▸ Screensaver* (also behind the gear in Android's screensaver list), previews every style and holds its options: what is shown, an accent colour, dimming by hand or by night hours, a brightness of its own, a flip for a phone that stands upside down, and burn-in protection.
- **Start as soon as charging begins** (off by default) wakes the screen for a second when the charger is connected, so the screensaver can start.
- **Battery full notification** (off by default) tells once per full charge when the battery is full while the screensaver is up. Android asks for the permission to send notifications only when you turn it on.
- On Android 17 the system shows its own dim clock in place of any screensaver in a dark room. That is Android's *Low light mode*; its switch is on Android's screensaver page, and the launcher's page leads there.
- The screensaver's settings are part of the launcher's [backup](Backup-and-Restore).

## Lock and unlock sounds (0.9.3+)

*Settings ▸ Sounds ▸ Lock and unlock sounds* (off by default) plays a sound of your own when the phone locks and when you unlock it — each picked from a file (mp3, wav, ogg, m4a, flac, …) or from the phone's own sounds, with a play button to try it. Sounds play at the system sounds volume, are cut at 3 seconds with a short fade, and never play when the phone is silent or on vibrate, in Do not disturb or during a call. Android doesn't let an app change or mute the phone's own lock sound, so the setting links to the system's sound settings for that.

## Notifications

- **Notification dots / badges** on app icons — a plain dot or a Nova-style count. Needs notification access.
- A built-in **notifications widget** (one row per app, tap to open) and the **[People widget](#people-widget-080)** (by person, with optional batch delivery).

## Customization summary

Settings open on a short main page of categories, each with a page of its own, and a search field there finds any setting by its name or description and opens its page at the row (1.0.6+); reopening Settings within five minutes returns to the page that was open. From **Settings** you can adjust: **profiles** (1.3.0+), the **base colour** of the whole launcher (1.1.0+), home / dock / drawer **grid columns**, **labels** (show/hide, one or two lines, size, colour), **dock opacity**, the **page indicator** and its **home page marker** (ring or house icon), **infinite scrolling**, **wallpaper scrolling**, **themed icons** and **icon packs**, the **status bar**, **gestures**, **notification** style, the **people widget's privacy and batch delivery**, the **home page**, **drawer search** sources, and more.

## Keeping up to date

Updates come from the [GitHub Releases](https://github.com/jrs8205/ARK-launcher/releases) page — *Settings ▸ About and feedback ▸ Check for updates* opens it — or automatically through [F-Droid](https://f-droid.org/packages/org.arkikeskus.launcher/), or [Obtainium](https://github.com/ImranR98/Obtainium) with this repository as the source. (The in-app updater was removed in 0.7.12.)
