# Plan

What we build is in [architecture](architecture/README.md) and [specifications](specifications/README.md).

For the public, not only for us. Keep it simple: solve a problem once it shows up. Pi Roam is in alpha, so recheck its
code before relying on details in these docs.

## Order

Each step ends with something that works, reviewed and committed. The untested parts come first.

1. **Open a Pi**: paste a link and see its page, with the bridge and the cover. Tests whether Pi's page talks to an
   Android web view through a script we inject before it loads (`addDocumentStartJavaScript`, `addWebMessageListener`).
   Then check Radius: which sign-in methods work, and how its page behaves there.
2. **First notification**: an agent finishes and the phone shows it, plugin included. Tests whether a Pi can send Web
   Push straight to Google's servers, with no server or Firebase project of ours.
3. **Your Pis**: the list, scanning a QR code, sign out, error messages.
4. **All notifications**: failed, needs you, the agent tool, other plugins.
5. **Finishing touches**: files, downloads, links to other sites.
6. **iOS**, which needs 26.2 or newer.

Built and tested on the Android emulator against a throwaway Pi, never a real one.

## Not now

Native Radius sign-in, replying or approving from a notification, our own notification filters or rate limits, an HTTP
address for scripts outside Pi, iOS and the push relay it needs.

## Open

- Final name, icon and app ID, before publishing: the app ID can't change after that. `roam-mobile` is a working name,
  as Earendil's brand rules don't allow its names in another product's name.

## Known risk

Earendil says its own iOS and Android apps are in development (https://pi.dev/download).
