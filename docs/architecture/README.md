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

## How the code is organized

By feature. The Android app is one Gradle module with a folder per feature:

```text
android/
  app/             start-up, navigation, connects the features
  pis/             the list of Pis: add, scan, rename, remove
  page/            the web view, Pi's bridge, the cover
  notifications/   push address, permission, showing notifications
plugin/            Pi's own plugin layout, from `pi-roam plugin new`
```

- **A feature uses another only through its contract**, one small file that says what it offers. Pi's plugins work the
  same way. Only `app` knows every feature.
- **A new feature plugs in**: a new folder and a line in `app`. For example, `page` offers a way to talk to Pi's page
  and knows nothing of notifications, which use it.
- **Logic imports no Android code**, so it is tested without a device. Files that touch Android stay thin.
- **The page's states follow the Mac and Windows apps'** (Pi's `reference-window.ts` and its shared test cases), except
  signing in, as a phone can't make its own link.

An automatic check fails the build when the first or third rule is broken. How we write code:
[AGENTS.md](../../AGENTS.md).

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
