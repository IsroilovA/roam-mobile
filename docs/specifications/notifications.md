# Notifications

Sent by our plugin, installed on the Pi by its owner.

## Who can send

| Sender | When | A tap opens | Android channel |
| --- | --- | --- | --- |
| Pi, automatically | an agent finished | the session | Agents |
| Pi, automatically | an agent failed | the session | Agents |
| Pi, automatically | a request waits in your Inbox | the request | Needs you |
| An agent, with a tool | it decides, or you asked it to | what it names, else its session | Agents |
| Another plugin | it decides | what it names, else the Pi | Apps |

All use one function: `{ title, message, open? }`. `open` is a page in the Pi, never an outside address.

- **Agents** get it as a tool.
- **Plugins** import it from our server contract and also name the people to notify. Our README shows how, so an agent
  building an app finds it.

## Turning them on

- After the first sign-in to a Pi with our plugin, the app asks: "Get told when an agent finishes or needs you?" with
  **Turn on** and **Not now**. Only **Turn on** brings up Android's own permission question.
- After **Not now** the app doesn't ask again. They can be turned on later from that Pi's entry in the list.
- Phones without Google Play services get no notifications for now.

How a phone is registered: [architecture](../architecture/README.md#how-the-phone-gets-registered-for-push).

## Rules

- People are only notified about sessions they may see, checked at each send.
- Every notification shows its source, the session or plugin. The plugin adds it; the sender can't set it.
- A phone belongs to the sign-in it registered with. When that ends, so do its notifications.
- An address the push service reports as gone is deleted.

## Content

- Standard Web Push, encrypted for the phone (RFC 8291). Google sees that something was sent and when, not what.
- At most about 3,900 bytes, so long messages are cut.
- The app decrypts it and shows the notification. What the lock screen shows follows Android's settings.

## Where the events come from in Pi

| Event | Source |
| --- | --- |
| Finished | a newer `answeredAt` in the session's summary |
| Failed | the session's `attention` becomes `failed` |
| Needs you | a new row in the person's `RequestInbox` |

A session opens at `/at/w/<session>`, a request at the coding app's `~inbox/<request>`.
