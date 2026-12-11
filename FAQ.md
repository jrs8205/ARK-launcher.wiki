# FAQ &amp; Troubleshooting

## Is it on the Play Store?

Not currently, but it is on [F-Droid](https://f-droid.org/packages/org.arkikeskus.launcher/). You can also download the signed APK from the [Releases](https://github.com/jrs8205/ARK-launcher/releases/latest) page. To update, install the newer APK from the same page (*Settings ▸ About and feedback ▸ Check for updates* opens it), or let [Obtainium](https://github.com/ImranR98/Obtainium) do it with this repository as the source. Since 0.7.12 there is no in-app updater.

## Is it free? Does it have ads or tracking?

Yes, it's free and open-source (Apache-2.0). No ads, no analytics, no accounts, and since 0.7.12 no Google libraries. Network access is used only for the weather in the clock widget (plus an optional place-name lookup you can turn on), and only if you grant location. See [PRIVACY.md](https://github.com/jrs8205/ARK-launcher/blob/main/PRIVACY.md).

## How do I set it as my default launcher? How do I switch back?

Tap **Set as default launcher** on the first-run card, or use *Settings ▸ Apps ▸ Default apps ▸ Home app*. Use the same screen to switch back to another launcher.

## Which Android versions are supported?

Android 11 (API 30) and newer.

## Notification dots don't show

Grant **notification access**: *Settings ▸ Notifications ▸ Notification access* (there's a shortcut in the app's notification settings), then enable dots in the launcher's settings. Some apps also disable badges in their own notification-channel settings.

## Notification access is greyed out and cannot be turned on

That is Android's *restricted settings* protection (Android 13 and later) for apps installed from an APK file. Tap the greyed-out switch once, then open *Settings ▸ Apps ▸ ARK-Launcher*, tap the three dots in the top right corner and choose **Allow restricted settings**. After that the switch can be turned on. Since 1.2.0 the launcher's *Settings ▸ Permissions* page says this too and opens the app's info for you.

## The screensaver is replaced by a dim clock in a dark room

On Android 17 that is the system's *Low light mode*: in the dark it shows its own clock in place of the chosen screensaver. Turn it off on Android's screensaver page (*Settings ▸ Display ▸ Screen saver ▸ Low light mode*) to keep the launcher's screensaver in the dark too. No app can change that setting for you.

## An icon pack doesn't appear in the picker, or doesn't change some icons

- Make sure the pack is a real, fully-installed icon pack. A few "icon pack maker" apps only produce a pack after you export it.
- Packs only include icons for the apps their author drew, so some apps keep their normal icon — this is normal.
- See the full guide: **[Icon Packs](Icon-Packs)**.

## My widgets disappeared after restoring a backup

They come back as **"Tap to set up" placeholders** in their original spot. Tap each one to reconnect it. See **[Backup &amp; Restore ▸ Restoring widgets](Backup-and-Restore#restoring-widgets)**. A widget is only restored if its app is installed.

## The mobile-signal indicator in the status bar is missing

The status bar shows mobile signal only when a SIM with service is present. On a Wi-Fi-only device (no SIM) it is hidden by design.

## Can I stop it moving my icons around by accident?

Turn on **Lock desktop** in *Settings ▸ Home screen*. Icons can't be moved, removed, or added while it's on; taps still launch apps.

## Is a profile the same as Android's work profile?

No. A **[profile](Profiles)** (1.3.0+) is a home screen of its own inside the launcher: its own pages, dock, widgets and look. It installs, hides and pauses nothing: apps that a profile leaves off its home screen keep running and notifying. Android's work profile is a separate thing and shows as the *Work* tab in the app drawer.

## Where is my private space?

ARK-Launcher shows Android's own private space; it does not create one. Set it up first in Android's settings (on a Pixel: *Settings ▸ Security & privacy ▸ Private space*). Since 1.1.0 (Android 15 and later) it is then the **Private** tab in the app drawer, once ARK-Launcher is your default launcher. If you hide it while it is locked, type "private space" in the drawer's search to open it. See **[Features ▸ App drawer](Features#app-drawer--universal-search)**.

## Which languages does the launcher speak, and how do I change it?

Since 0.8.4: English, Finnish, German, Spanish, French, Portuguese, Russian, Swedish and Turkish; since 0.8.7 also Polish, and since 1.4.0 Sardinian (a contributor's translation). The launcher follows the phone's language and falls back to English for any other language. On Android 13 and newer you can also pick the launcher's own language under *Settings ▸ System ▸ Languages ▸ App languages ▸ ARK-Launcher*. English and Finnish are maintained by the author; the other languages have not been reviewed by native speakers yet, so corrections are welcome as an issue or a pull request (the strings live in each module's `values-<lang>/strings.xml`).

## How do I report a bug or request a feature?

For bugs, open an [issue](https://github.com/jrs8205/ARK-launcher/issues) on GitHub. For feature ideas, questions, and general feedback, use [**GitHub Discussions**](https://github.com/jrs8205/ARK-launcher/discussions) or the [**r/ArkLauncher**](https://www.reddit.com/r/ArkLauncher/) community — in English or Finnish; release news goes out on the [**Telegram channel**](https://t.me/ARKLauncherUpdates). All three open straight from the app via *Settings ▸ About and feedback*. Pull requests are welcome too.

## How do I build it from source?

You need JDK 21 and the Android SDK:

```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

See the [README](https://github.com/jrs8205/ARK-launcher#build) for details on the module layout and tech stack.
