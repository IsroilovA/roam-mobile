# The app

Android 10 or newer. The page is Pi's; these are the parts around it.

| Screen | Shows |
| --- | --- |
| Add a Pi | scan a QR code, or paste a link |
| Pis | the added Pis: open, rename, turn notifications on or off, remove |
| Pi | the page, full screen |
| Cover | over the page while it loads or failed: what happened and what to do |

## Add a Pi

- Takes Pi's one-time sign-in link ("Sign in another device": 10 minutes, one use), or any https address of a Pi.
- The web view opens the link and keeps the sign-in. The app stores only the Pi's name and address.
- Tailscale and an own domain need the host name under Public address in Pi.

## The page

- Covered until it says it is ready. After 8 seconds the cover offers **Reload** and **Show anyway**.
- Back closes sheets and goes back in the page, then leaves the app.
- Content stays clear of the system bars and the keyboard.
- Choosing files, the camera, the microphone and downloads work.
- Links to other sites open in the browser.

## When something is wrong

| What | The app |
| --- | --- |
| No network, or the Pi doesn't answer | says so, mentions Tailscale or the server, offers Reload |
| Signed out, or the sign-in ended | asks for a new link |
| The page crashed | reloads it once at the same place, then offers Reload |
| No bridge, or another version of it | offers Show anyway |

**Sign out** is in the app, as Pi's page hides its own inside one. It ends the sign-in at the Pi and clears the page's
data.
