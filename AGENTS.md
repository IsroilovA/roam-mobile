# Working on roam-mobile

Read [architecture](docs/architecture/README.md) and the [specification](docs/specifications/README.md) of what you
change first. When a change makes a doc wrong, fix the doc in the same commit.

Simple means easy to read, change and extend, not few lines. Solve problems we have, not ones we might have.

## Structure

- Code lives with its feature. Use another feature only through its contract. Only `app` connects features.
- Logic imports no Android code. Files that touch Android stay thin.
- Follow Pi: check how Pi and its Mac and Windows apps solve something before inventing a way. If you deviate, say why.

## Code

- One concept per file, named after it. Its first line says what the file is for, in a line or two. Split by concept,
  not by size.
- The main thing comes first in a file, its helpers below in the order they are used.
- Functions do one job. No boolean parameter that switches behaviour: write two functions.
- State is one sealed type with a case per situation, never several flags that can contradict each other.
- Names use the words of the docs and of Pi (Pi, page, cover, sign-in). No second word for the same thing.
- Add an interface when there are two implementations or a test needs a stand-in, not before.
- No layers that only pass calls on, and no dependency injection framework.
- Check values where they enter: the page, a push message, a link, stored data. Trust our own types after that.
- Comments explain why, not what.
- Never log or show a sign-in link, token, push address or key.

## Tests

- Test a behaviour in the lowest layer that can show it: logic without a device, the rest on the emulator.
- The bridge runs Pi's shared cases (`conformance.json`).
- No test modes in the app.
- Use a throwaway Pi, never someone's real one.

## Commits

- One finished step or fix per commit: `feat|fix|docs(<feature>): <what changed>`.
- Stage files by name. Commit and push only when asked.
