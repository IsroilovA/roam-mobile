# How Roam works, for a mobile client

Read from `earendil-works/pi` at `47d23946e` (2026-12-23). Roam is in alpha, so recheck before relying on this.
Paths are relative to `apps/roam` in that repo.

## Shape

The official Mac and Windows apps are native shells around the web page that the Roam server serves.

## Minimum web engine

The page needs the Navigation API (`README.md`):

- iOS: Safari/WebKit 26.2, so iOS 26.2 or newer
- Android: Chrome 102, so an up-to-date Android System WebView

## Sign-in

- A sign-in link carries a one-time token in its URL fragment. The link's page posts it and gets a sign-in token.
- The sign-in token is kept in `localStorage`, not in a cookie (`plugins/sign-in/link-page.ts`).
- A signed-in person can make a link for another device. It lasts 10 minutes and works once
  (`plugins/sign-in/device-link.ts`).
- So the app can take a scanned or pasted link and open it in its own web view, which then keeps the sign-in.
- iOS Home Screen web apps start signed out: https://github.com/earendil-works/pi/issues/13454

## Host bridge

How the page and a native shell talk: `plugins/host-bridge/spec/README.md`. Wire version 1, not frozen.

- Page to app: `webkit.messageHandlers.piHost` (WebKit) or `chrome.webview` (WebView2)
- App to page: a `CustomEvent` named `pi-host` on `window`, with the message in `detail`
- Useful here: safe-area insets, `ready` (when to uncover the page), appearance, and the `route` and `signIn` capabilities
- Android's WebView has neither channel built in, so the app must provide one of them. Untested.

## Existing shells to learn from

- `apps/roam-mac`: Swift 6, SwiftUI `WebView`
- `apps/roam-windows`: C#, WinUI 3, WebView2
