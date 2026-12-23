# Architecture

A native app that opens a Pi's own page, and a plugin on that Pi that sends notifications. Why each choice was made:
[decisions.md](decisions.md).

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

## Parts

| Part | Does | Does not |
| --- | --- | --- |
| Pi's page | all sessions, chat and settings UI | anything of ours; we use it as it is |
| The app (`android/`, later `ios/`) | what a page can't: keep a list of Pis, scan, Back, files, errors, notifications | store sessions, talk to agents |
| Our plugin (`plugin/`) | decide what to notify about, encrypt it, send it | draw screens, hold chat data |

The Android app has two modules: `core`, plain Kotlin without Android imports (the page's states, the bridge, addresses),
and `app` (Compose, the web view, push). The Mac and Windows apps are split the same way, so the logic is tested
without a device.

## How the app and the page talk

Two separate channels:

1. **Pi's host bridge**, the one the Mac and Windows apps use. It tells the page about safe areas, and tells the app
   when the page is ready, signed out or has moved. We follow Pi's spec and run its shared test cases
   (`conformance.json`). We never add messages of our own to it.
2. **Our own small channel**, between the app and our plugin's part of the page. It registers the phone for push.

Without the bridge the app shows the page as a browser would. Without the plugin only notifications are missing.

## How the phone gets registered for push

Each time the person opens their Pi in the app, signed in and with notifications turned on:

1. Our plugin, in the page, gives the app this Pi's public push key and asks for the phone's push address.
2. The app registers with the phone's push service and answers with an address and an encryption key for this Pi.
3. The page passes both to our plugin on the server. Pi tells the plugin which person and sign-in is calling, so the
   phone can't claim to be someone else. The plugin saves them under that sign-in, or updates what it has.

So the app needs no Pi API or token of its own.

Rules:

- **Every open, not once.** Addresses change, and this also repairs a new sign-in or a restored Pi.
- **Only the Pi's own address reaches the app**, and only its main page, not frames inside it (`allowedOriginRules`,
  `isMainFrame`). Never `addJavascriptInterface`.
- **Two requests only:** "give me your push address" and "forget it". Other plugins run in the same page, so nothing
  worth abusing goes here.
- **The plugin sends only to Google's push servers** (later also our iOS relay). It refuses any other address, or a
  guest could make the Pi send requests inside the owner's network.
- **Both sides clean up.** The app cancels its address on sign-out or when the Pi is removed. The plugin checks the
  sign-in before each send, and deletes addresses the push service reports as gone.
