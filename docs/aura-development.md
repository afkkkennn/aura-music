# AURA Music development

Independent Android-focused GPL-3.0 fork of Metrolist. Preserve upstream license, credits, playback, account functionality and user data. Keep main unchanged until verification.

## Visual foundation

Android display labels, violet theme seed, neutral light/dark surfaces, mini-player defaults and styling, home shelf spacing and player typography. Existing wallpaper colors, custom colors, OLED mode and system contrast remain selectable. Shared changes also affect other platform builds. Existing preferences are retained. Application ID remains upstream until integration and updater review; avoid installing over another build with the same application ID.

## Verification

Source anchors checked against upstream revision 0a9dbcaa5fdaeba184695ffcefc8548dbbbce23e. Local environment lacks JDK 25 and Android SDK; compilation, lint, device testing and benchmarks are not verified. See docs/development.md for the toolchain and build commands. Use debug APK builds initially; do not require release signing secrets.

## Remaining work

1. Obtain passing Android build, unit tests and lint. Verify artwork, large text, RTL, phone/TV layouts and playback controls on device.
2. Audit independent package identity, updater, account callbacks, widgets, and launcher icon; rebrand without breaking existing integrations.
3. Redesign Home, Search, Library, Now Playing and lyrics incrementally using existing components; preserve all navigation and playback features.
4. Profile startup, memory, scrolling and battery on a 4 GB RAM phone; implement only measured optimizations.
5. Review privacy, third-party dependencies, accessibility, signing and release documentation. No guarantee of ad-free third-party streaming.
