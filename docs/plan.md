# Plan

What we build is in [architecture](architecture/README.md) and [specifications](specifications/README.md).

For the public, not only for us. Keep it simple: solve a problem once it shows up. Pi Roam is in alpha, so recheck its
code before relying on details in these docs.

## Order

1. **Prototype**, on the Android emulator against a throwaway Pi. It answers three untested questions:
   - Bridge: does Pi's page talk to an Android web view through a script we inject before it loads
     (`addDocumentStartJavaScript`, `addWebMessageListener`)?
   - Push: can a Pi send Web Push straight to Google's servers, with no server or Firebase project of ours?
   - Radius: which sign-in methods work in a web view, and how does its page behave there?
2. **The Android app.**
3. **The plugin and notifications.**
4. **iOS**, which needs 26.2 or newer.

## Not now

Native Radius sign-in, replying or approving from a notification, our own notification filters or rate limits, an HTTP
address for scripts outside Pi, iOS and the push relay it needs.

## Open

- Final name and icon, before publishing. `roam-mobile` is a working name: Earendil's brand rules don't allow its names
  in another product's name.

## Known risk

Earendil says its own iOS and Android apps are in development (https://pi.dev/download).
