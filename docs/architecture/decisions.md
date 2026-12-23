# Decisions

| Decision | Why |
| --- | --- |
| Show Pi's page, no session screens of our own | It has phone layouts and shows every Pi plugin. ram4-dev/pi-roam-mobile built native session screens and removed them the same day. |
| Native per platform | What's left for us is platform work: web view, Back, push. Pi's Mac and Windows apps do the same. |
| Android first | iOS also needs iOS 26.2 and a push relay. |
| Features with contracts | Each can be read, changed or added in one place, as Pi's plugins. |
| One Gradle module | Enough at this size. Split it when builds get slow. |
| No native plugins in the app | Stores restrict loading code at runtime. Pi's plugins already extend the page. |
| One way to connect: open an https address | Covers Tailscale, an own domain and Radius with one code path. |
| Radius through its web page (untested) | Native sign-in needs a client ID from Earendil. Cost: no Google sign-in, which Google forbids in web views. |
| Push, not only local notifications | Android pauses the app in the background, so it can't notice events itself. |
| Web Push straight from the Pi (untested) | Encrypted, with no server or Firebase project of ours. iOS needs a relay, as Apple requires the publisher's key. |
| Notifications live in a Pi plugin | It sees every session, and agents and other plugins can use it. |
| Register for push through Pi's page | It is already signed in, so the app needs no key. Cost: replying from a notification would need one. |
| Every session notifies | On your own Pi they are all yours. |
| No time limit on quiet phones | Removing ended sign-ins and dead addresses is enough for a personal Pi. |
