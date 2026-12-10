# Count Tongula's Eye Break: releases

Downloads and the update feed for **Count Tongula's Eye Break**, a macOS menu bar app that reminds you to rest your
eyes using the 20-20-20 rule: every 20 minutes, look at something 20 feet away for 20 seconds.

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
| `appcast.xml` | The [Sparkle](https://sparkle-project.org/) update feed. The installed app reads it to find new versions |

The Homebrew cask lives in [alextongme/homebrew-cask](https://github.com/alextongme/homebrew-cask).

## Uninstall

```bash
brew uninstall --cask count-tongulas-eye-break
```

Add `--zap` to also remove the app's settings and its login item.

## License

[MIT](./LICENSE) for the files in this repository (the update feed and this README). The app's source code is not published here and is not covered.
