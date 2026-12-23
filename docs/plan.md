# Plan

A public app. Each step ends with something that works; the untested parts come first.

1. **Open a Pi**: paste a link and see its page, with the bridge and the cover. Tests the bridge in an Android web view,
   then Radius: which sign-in methods work there.
2. **First notification**: an agent finishes and the phone shows it. Tests Web Push straight from a Pi to Google.
3. **Your Pis**: the list, scanning a QR code, sign out, error messages.
4. **All notifications**: failed, needs you, the agent tool, other plugins.
5. **Finishing touches**: files, downloads, links to other sites.
6. **iOS**, with a push relay.

**Not now:** native Radius sign-in, replying or approving from a notification, notification filters or rate limits, an
HTTP address for scripts outside Pi.

**Open:** final name, icon and app ID, before publishing. Earendil's brand rules don't allow its names in ours, and the
app ID can't change later.

**Risks:** Earendil says its own mobile apps are in development (https://pi.dev/download). Pi Roam is in alpha, so check
its code before relying on details in these docs.
