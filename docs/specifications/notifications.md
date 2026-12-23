# Notifications

Sent by our plugin, installed on the Pi by its owner.

| Sender | When | A tap opens | Android channel |
| --- | --- | --- | --- |
| Pi | an agent finished: a newer `answeredAt` in the session's summary | the session | Agents |
| Pi | an agent failed: the session's `attention` becomes `failed` | the session | Agents |
| Pi | an agent needs you: a new row in your `RequestInbox` | the request | Needs you |
| An agent, with a tool | it decides, or you asked it to | what it names, else its session | Agents |
| Another plugin, through our server contract | it decides, and names the people | what it names, else the Pi | Apps |

All use one function: `{ title, message, open? }`. `open` is a page in the Pi, never an outside address: a session is
`/at/w/<session>`, a request the coding app's `~inbox/<request>`.

## Turning them on

- After the first sign-in the app asks: "Get told when an agent finishes or needs you?" **Turn on** brings up Android's
  permission question; after **Not now** the app doesn't ask again.
- They can be turned on or off from the Pi's entry in the list.
- Phones without Google Play services get none for now.

[How a phone is registered](../architecture/README.md#registering-for-push).

## Rules

- People are only notified about sessions they may see, checked at each send.
- Every notification shows its source, the session or plugin. The sender can't set it.
- When the sign-in a phone registered with ends, so do its notifications.
- Content is encrypted for the phone (Web Push, RFC 8291): Google sees when something was sent, not what.
- At most about 3,900 bytes; longer messages are cut.
