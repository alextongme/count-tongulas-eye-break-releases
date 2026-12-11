# Count Tongula's Eye Break: releases

Downloads and the update feed for **Count Tongula's Eye Break**, a macOS menu bar app that reminds you to rest your
eyes using the 20-20-20 rule: every 20 minutes, look at something 20 feet away for 20 seconds.

**Download: [latest release](https://github.com/alextongme/count-tongulas-eye-break-releases/releases/latest)**

![An eye break in progress: a card over a night sky with clouds and a full moon, with the Count, "Look at something 20 feet away." and 16 seconds remaining](./docs/break.jpg)

This repository holds no source code. It exists so the app has a public place to download from and update from.

## Install

With Homebrew:

```bash
brew tap alextongme/cask
brew install --cask count-tongulas-eye-break
```

Or download the `.dmg` from the [latest release](https://github.com/alextongme/count-tongulas-eye-break-releases/releases/latest),
open it and drag the app into Applications.

## What the app does

- Sits in the menu bar and puts up a break screen when it is time to look away.
- Makes every third eye break a longer stretch break. This can be turned off.
- Has an optional Pomodoro timer, started from the menu bar. Eye breaks pause while a session runs.
- Lets you set the timings yourself.

Each release's notes list what changed: see [Releases](https://github.com/alextongme/count-tongulas-eye-break-releases/releases).

## What is in this repository

| Item | What it is for |
|---|---|
| [Releases](https://github.com/alextongme/count-tongulas-eye-break-releases/releases) | A `.dmg` and a `.zip` of each version |
| `appcast.xml` | The [Sparkle](https://sparkle-project.org/) update feed. The installed app reads it, through alextong.me, to find new versions |

The Homebrew cask lives in [alextongme/homebrew-cask](https://github.com/alextongme/homebrew-cask).

## How it works

Updates come through Sparkle. The app asks `alextong.me/api/eye-break/appcast` for the feed, and that route fetches this repository's `appcast.xml` from GitHub's API rather than the raw file URL, so a new version shows up within about a minute instead of waiting out GitHub's cache. Each release in the feed carries an EdDSA signature. The app has the matching public key built in, so it refuses any download whose signature does not match, even if the feed itself were tampered with.

Each update check is logged: the route stores a shortened hash of your IP address (not the address itself), the app version, the request's user agent and the time, keeping one row per hashed address that the next check overwrites. Those rows are used to count how many copies are in use and on which version. Turning off automatic update checks stops this, apart from any check you start yourself.

## Uninstall

```bash
brew uninstall --cask count-tongulas-eye-break
```

Add `--zap` to also remove the app's settings and its login item.

## Status

Active. New versions are published under [Releases](https://github.com/alextongme/count-tongulas-eye-break-releases/releases). The app checks for them by itself (you can turn that off in its settings), or pick **Check for Updates...** from its menu.

## License

[MIT](./LICENSE) for the files in this repository (the update feed and this README). The app's source code is not published here and is not covered.

---

Built by [Alex Tong](https://alextong.me/?utm_source=github&utm_medium=bio&utm_campaign=evergreen&utm_content=footer).
