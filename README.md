# Homebrew Tap for Fizzy Tools — Moving to `zainfathoni/tap`

> **This tap is moving to [`zainfathoni/tap`](https://github.com/zainfathoni/homebrew-tap).** New users should install from the shared tap. This repository and its `fizzy-md` formula will remain fully functional for the next 2–3 releases so existing installations continue to work.

## New installations

```bash
brew install zainfathoni/tap/fizzy-md
```

## Existing users

Your current installation will continue to work. To switch taps now:

```bash
brew uninstall fizzy-md
brew untap zainfathoni/fizzy
brew tap zainfathoni/tap
brew install fizzy-md
```

If `fizzy-md` is already installed and current, you can switch taps without reinstalling it:

```bash
brew untap zainfathoni/fizzy
brew tap zainfathoni/tap
```

## Compatibility window

- The formula in this repository remains installable as `zainfathoni/fizzy/fizzy-md`.
- Formula updates will continue here for the next 2–3 releases.
- The software itself is not deprecated; only its preferred Homebrew tap is changing.

## Formula

- **fizzy-md** - Transparent Markdown→HTML wrapper for Fizzy CLI

## About

This compatibility tap is maintained by [@zainfathoni](https://github.com/zainfathoni) and is part of the Autobots AI agent toolkit. Future Homebrew formulas live in the shared [`zainfathoni/tap`](https://github.com/zainfathoni/homebrew-tap).
