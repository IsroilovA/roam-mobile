# How Roam works, for a mobile client

Checked against `earendil-works/pi` at `ce15659d` (2026-12-23). Roam is in alpha, so recheck before relying on this.
Paths are in `apps/roam` unless they say otherwise.

## Web engine

The page needs the Navigation API (`README.md`): iOS 26.2, or Android System WebView 102.

## Sign-in

- "Sign in another device" makes a link that lasts 10 minutes and works once (`plugins/sign-in/device-link.ts`). Its
  token is in the URL fragment; the link's page posts it and gets a sign-in token (`plugins/sign-in/link-page.ts`).
- The sign-in token is kept in `localStorage`, per origin, never in a cookie. Unused for 400 days, it ends.
- The device link's page doesn't speak the host bridge. When it refuses a link it only shows text, so the app gets no
  `ready` or `signedOut`.
- A Pi reached only through Radius makes no device link. Its Radius address signs in only inside Radius's own page
  (`docs/radius-sharing.md`).

## Host bridge

How the page and a native shell talk: `plugins/host-bridge/spec/README.md`. Wire version 1, not frozen.

- Page to app: `webkit.messageHandlers.piHost` (WebKit) or `chrome.webview` (WebView2). Android's WebView has neither,
  so the app must provide one (untested).
- App to page: a `CustomEvent` named `pi-host` on `window`, with the message in `detail`.
- Useful here: safe-area insets, `ready` (when to uncover the page), appearance, and the capabilities `route` (where the
  page is) and `signIn` (it is signed out).
- With an app channel present, the page hides its Sign out for this device.
- Radius shows the Pi's page in a frame and is its host there. An app channel inside that frame would win over it.

## Shells to learn from

At the root of Pi's repo. Both are native windows around the page that the server serves.

- `apps/roam-mac`: Swift 6, SwiftUI `WebView`
- `apps/roam-windows`: C#, WinUI 3, WebView2
