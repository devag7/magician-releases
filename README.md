# Magician

A design canvas with Claude beside you. This page only holds the installers.

**[Download the latest version](https://github.com/devag7/magician-releases/releases/latest)**

| System | File |
|---|---|
| Mac with Apple silicon (M1 or newer) | `Magician-<version>-mac-arm64.dmg` |
| Windows 10 or 11, 64-bit | `Magician-Setup-<version>.exe` |

## What's new in 0.1.14 (16 December 2026)
- A change made just before the window reloads is no longer lost.
- View › Builder Mode opens the design you are in as a working page and closes it again.
- This Mac copy is still unsigned. Settings › General › Check for Updates says when a newer version is out, and Download opens its page.

Earlier this week:
- **0.1.13 (15 Dec):** Check for Updates in Settings › General, and a top row that holds still when you switch views.
- **0.1.12 (15 Dec):** every open tab stays in view in Builder and Design, an app and its design are one item, and full screen is solid instead of grey.
- **0.1.11 (14 Dec):** Liquid Glass on the toolbar and sidebar on macOS 26 and later, one 52 px toolbar, and side panels you can put away from the View menu.

Every version's notes are on the [releases page](https://github.com/devag7/magician-releases/releases).

## Install

**Mac**
1. Open the `.dmg` and drag Magician into Applications. Open it.
2. The first time, macOS says it cannot check the app: open System Settings → Privacy & Security, scroll down to Magician, and choose **Open Anyway**. Once for each version.
3. When you first sign in, macOS asks about the keychain ("Magician Safe Storage"): choose **Always Allow**.

**Windows**
1. Open the `.exe`. Magician installs for your own user; no administrator is needed.
2. If Windows shows "Windows protected your PC": choose **More info**, then **Run anyway**. Once for each version.

**Updating**
- Windows: Magician updates itself and puts the new version in when you restart.
- Mac: Settings › General › Check for Updates says when a newer version is out; Download opens its page. Drag the new copy into Applications to replace the old one. Your files stay where they are.

## Sign in
Type the email and password the owner of your Magician sent you, then choose your own password. Without an account, everything stays on your computer.

## Claude
Magician works with your own Claude plan through Claude Code. At the first start, choose **Install Claude Code…** and sign in there.
