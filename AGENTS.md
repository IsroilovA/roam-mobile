# roam-mobile

We're building mobile apps for [Pi Roam](https://pi.dev/roam), Android first, then iOS. The app shows a Pi's own web
page and adds what a page can't do; our plugin on the Pi sends the notifications.

[Architecture](docs/architecture/README.md) · [Specifications](docs/specifications/README.md) · [Plan](docs/plan.md)

## Code

- Simple means easy to read, change and extend, not fewest lines. Build only what the current step needs.
- Features use each other only through their contract. Only `app` connects them.
- Logic has no Android imports.
- Before designing something, see how Pi's own apps do it: `apps/roam-mac` and `apps/roam-windows` in
  `earendil-works/pi`.
- State is one sealed type, not several flags.
- One concept per file. Its first line says what the file is for.
- An interface needs two implementations or a test stand-in. No dependency injection framework.

## Docs and commits

- Keep docs short. Update them in the commit that changes what they describe.
- Work on `dev`; parallel work gets its own branch from it. `main` only takes finished steps, when the user says so.
- Commit as needed, one step or fix each: `feat|fix|docs(<feature>): <what changed>`. Don't push.
