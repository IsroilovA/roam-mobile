# The app

Android first, version 10 or newer. The page is Pi's; these are the parts around it.

## Screens

| Screen | Shows |
| --- | --- |
| Add a Pi | scan a QR code, or paste a link |
| Pis | the added Pis: open, rename, turn notifications on or off, remove |
| Pi | the page, full screen |
| Cover | over the page while it loads or failed: what happened and what to do |

## Add a Pi

- Accepts Pi's one-time sign-in link ("Sign in another device": 10 minutes, one use), or any https address of a Pi.
- The app opens the link in its web view, which keeps the sign-in. The app stores only the Pi's name and address, never
  the link's token.
- Tailscale and an own domain need the host name under Public address in Pi. Radius is opened by its link and signed in
  to on its page.

## The page

- Covered until it says it is ready. After 8 seconds the cover offers **Reload** and **Show anyway**, as on desktop.
- Back closes sheets and goes back in the page, then leaves the app.
- Content stays clear of the system bars and the keyboard.
- Choosing files, the camera and the microphone work, with Android's permission prompts. Downloads go to Downloads.
- Links to other sites open in the browser.

## When something is wrong

| What | The app |
| --- | --- |
| No network, or the Pi doesn't answer | says so, mentions Tailscale or the server, offers Reload |
| Signed out, or the sign-in ended | asks for a new link: a phone can't make one itself |
| The page crashed | reloads it once at the same place, then offers Reload |
| No bridge, or another version of it | Show anyway |

**Sign out** is in the app, since the page hides its own for this device in a host app. It ends the sign-in at the Pi
and clears the page's data.
