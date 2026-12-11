# Dynamic Deck

> **Everything in reach.** Live activities, focus sessions, a file shelf, media controls with synced lyrics and more, right in your Mac's notch.

**[Download Dynamic Deck for Mac](https://github.com/cmd-naveen/dynamic-deck-releases/releases/latest/download/DynamicDeck.dmg)**. It's free, with every feature included. It needs macOS 14 Sonoma or later and runs on Apple silicon and Intel.

Website: https://cmd-naveen.github.io/dynamic-deck-releases/

## Installing

1. Open **DynamicDeck.dmg** and drag Dynamic Deck into **Applications**.
2. Open Dynamic Deck. Because it isn't notarized by Apple yet, macOS says it can't verify the app. Click **Done**.
3. Open **System Settings › Privacy & Security**, scroll down to **Security** and click **Open Anyway** next to "Dynamic Deck was blocked". Confirm, then click **Open Anyway** again.

Prefer Terminal? After step 1, run `xattr -dr com.apple.quarantine "/Applications/Dynamic Deck.app"`.

You only do this once. After that, Dynamic Deck updates itself, and it checks each update against the developer's signature before installing it.

## About this repository

This repository holds the download page and the releases only. Dynamic Deck's source code is not public.

- [Privacy](PRIVACY.md)
- [License agreement](LICENSE.txt)

© 2026 Naveen. All rights reserved.
