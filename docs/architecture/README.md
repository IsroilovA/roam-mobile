# Architecture

A native app that opens a Pi's own page, and a plugin on that Pi that sends notifications.
[Why each choice was made](decisions.md).

```text
 Phone                                    Your machine
┌───────────────────────────┐            ┌──────────────────────────┐
│ App                       │   https    │ Pi                       │
│  native: Pi list, errors  │◀──────────▶│  its page, sessions,     │
│  web view: Pi's page      │            │  agents, other plugins   │
│                           │            │                          │
│  shows notifications      │            │  our plugin              │
└─────────────▲─────────────┘            └────────────┬─────────────┘
              │         encrypted push                │
              └────────── Google's servers ◀──────────┘
```

The app stores no sessions and doesn't talk to agents: Pi's page does all of that, and we use it as it is.

## Code

```text
android/           one Gradle module, a folder per feature
  app/             start-up, navigation, connects the features
  pis/             the list of Pis: add, scan, rename, remove
  page/            the web view, Pi's bridge, the cover
  notifications/   push address, permission, showing notifications
plugin/            Pi's own plugin layout, from `pi-roam plugin new`
```

- A feature's contract is one small file that says what it offers. `page`, for example, offers a way to talk to Pi's
  page and knows nothing of notifications, which use it.
- An automatic check fails the build when a feature bypasses a contract or logic imports Android code.
- The page's states follow Pi's `reference-window.ts`, except signing in: a phone can't make its own link.

## App and page

Two separate channels:

1. **Pi's host bridge**, as in the Mac and Windows apps: safe areas, and when the page is ready, signed out or has
   moved. We follow Pi's spec, run its shared cases (`conformance.json`) and add no messages of our own. Without it the
   app shows the page as a browser would.
2. **Our own channel**, for registering the phone for push. Without our plugin only notifications are missing.

## Registering for push

On every open of a Pi, when signed in and with notifications on:

1. Our plugin, in the page, gives the app the Pi's public push key and asks for the phone's push address.
2. The app gets an address and an encryption key for this Pi from the phone's push service, and answers with them.
3. The page passes them to our plugin on the server, which saves them under the sign-in Pi says is calling.

Rules:

- Our channel answers only the Pi's own address, main frame only (`allowedOriginRules`, `isMainFrame`).
- It has two requests: "give me your push address" and "forget it". Other plugins run in the same page.
- The plugin sends only to Google's push servers, later also our iOS relay. Otherwise a guest could make the Pi send
  requests inside the owner's network.
- The app cancels its address on sign-out or when the Pi is removed. The plugin checks the sign-in before each send and
  deletes addresses reported as gone.
