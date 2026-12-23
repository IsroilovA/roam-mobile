# Decisions

All from 2026-12-23. "Untested" ones are checked by the first build steps ([plan](../plan.md)).

| Decision | Why |
| --- | --- |
| Show Pi's page, no session screens of our own | It has phone layouts and shows every Pi plugin. The community app ram4-dev/pi-roam-mobile built native session screens and removed them the same day. |
| Native shell per platform, not cross-platform | What is left for us is platform work: web view, Back, push. The Mac and Windows apps do the same: one spec, separate code. |
| Organized by feature, with contracts | A feature can be read, changed or added in one place. The Mac app is split by area too; the contracts come from Pi's plugins. |
| One Gradle module | Enough at this size: a check keeps the features apart. Split it when builds get slow. |
| No dependency injection framework | One readable file in `app` connects everything. The Mac and Windows apps have none either. |
| Build the real app, no separate prototype | The first two steps test the untested parts anyway, and the code is kept. |
| Android first | Our choice; iOS also needs iOS 26.2 and a push relay. |
| One way to connect: open an address | Tailscale, an own domain and Radius are all https addresses, so there is one code path. |
| Radius through its web page (untested) | Native sign-in needs a client ID from Earendil. Cost: no Google sign-in there, as Google forbids it in web views. |
| Push, not only local notifications | Android usually pauses the app in the background, so it can't notice events itself. Push also arrives when the phone can't reach the Pi. |
| Web Push straight from the Pi (untested) | No server or Firebase project of ours on Android, and the standard encrypts the content. iOS will need a relay: Apple requires the publisher's key. |
| Register for push through Pi's page | The page is already signed in, so the app needs no key of its own. Cost: a phone registers only when the Pi is opened in the app, and replying from a notification would need such a key. |
| No time limit on quiet phones | Google suggests removing them after about 30 days. For a personal Pi, removing ended sign-ins and dead addresses is enough. |
| Notifications live in a Pi plugin | It sees every session, agents and other plugins can use it, and Pi itself stays unmodified. |
| Every session notifies | On your own Pi they are all yours. Add filters if it proves noisy. |
| No native plugins in the app | Stores restrict loading code at runtime. Pi's plugins already extend the page. |
