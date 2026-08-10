# OneNest — Native App Shell (Capacitor)

This folder is a real Capacitor project. It wraps the `www/` web app
(the same OneNest prototype) in a native Android/iOS shell so it can be
built into an `.aab` for Play Store and an `.ipa` for App Store.

Nothing here needs Anthropic/Claude to run — everything below runs on
your own machine.

## Prerequisites (install once, on your machine)

- Node.js + npm (you already have this)
- Android: [Android Studio](https://developer.android.com/studio)
- iOS: a Mac with Xcode (no way around this — Apple requires it)

## First-time setup

Open Git Bash in this folder:

```bash
npm install
npx cap init OneNest in.codemetric.onenest --web-dir www
```

(`cap init` will ask a couple of questions — the answers above match
what's already in `capacitor.config.json`, so it's safe to accept
defaults / overwrite.)

## Add the native platforms

```bash
npm run add:android
npm run add:ios      # only works on a Mac
```

This generates two new folders: `android/` (a full Android Studio
project) and `ios/` (a full Xcode project). Both are committed to git
like normal source — they're yours to customize.

## Every time you change the web app (www/index.html etc.)

```bash
npm run sync
```

This copies your latest `www/` files into both native projects.

## Open and build

```bash
npm run open:android   # opens Android Studio
npm run open:ios       # opens Xcode (Mac only)
```

From there:
- **Android**: Build → Generate Signed Bundle / APK → choose Android
  App Bundle → create/select a keystore → build `.aab` → upload to
  [Google Play Console](https://play.google.com/console) ($25 one-time).
- **iOS**: Product → Archive → Distribute App → App Store Connect →
  upload → submit via [App Store Connect](https://appstoreconnect.apple.com)
  (Apple Developer Program, $99/year).

## Before submitting to either store

- [ ] Replace the prototype's fake data with real backend calls
      (auth, feed, Nests, messages)
- [ ] Write a privacy policy and host it somewhere public — both stores
      require a URL to it in the listing
- [ ] Take real device screenshots for the store listings
- [ ] Remove the "⇅" dev screen-jump button in `www/index.html`
      (search for `dbg-fab` and delete that block + its script)
- [ ] Decide app icon final crop/shape per each store's spec (Android
      adaptive icon, iOS rounded-square — `icon-512.png` is the source
      to regenerate both from)

## Files in this project

```
onenest-app/
├── package.json            – npm scripts + Capacitor deps
├── capacitor.config.json   – app ID, name, colors
├── www/                    – the actual web app (edit this)
│   ├── index.html
│   ├── manifest.json
│   ├── sw.js
│   ├── icon-192.png
│   └── icon-512.png
├── android/                – generated after `npm run add:android`
└── ios/                    – generated after `npm run add:ios`
```
