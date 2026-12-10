---
title: "Hyprland on Mac: How to Get Tiling Windows on macOS"
author: "A.B. Anwar"
description: "Hyprland doesn't run on macOS, but you can get the same tiling feel. An honest comparison of Hypertile, yabai, AeroSpace, Amethyst and Rectangle, with prices."
date: 2026-12-04
url: /hyprland-on-mac-tiling-windows-macos/
image: /images/hypertile/hero.jpg
youtube_id: "fmpA0BRDVqg"
categories:
  - Apps
  - macOS
tags:
  - Hypertile
  - Hyprland
  - Window Management
  - Tiling
  - yabai
  - AeroSpace
  - Amethyst
  - Rectangle
draft: false
---

{{< youtube fmpA0BRDVqg >}}

If you've used Hyprland on Linux, the Mac feels slow by comparison. New windows land on top of each other, nothing arranges itself, and you spend the day dragging corners. So the obvious search is "Hyprland on Mac."

Here's the short answer: **Hyprland itself doesn't run on macOS.** It's a Wayland compositor, and macOS draws its windows with its own window server, which you can't swap out. What you *can* do is run a tiling window manager that sits on top of macOS and arranges your windows for you. There are several good ones, and they make very different trade-offs.

<!--more-->

I built one of them, [Hypertile](/hypertile/), so keep that bias in mind. I've tried to be fair to the others below. Everything here comes from each project's own site or GitHub page, checked in December 2026.

## The quick comparison

| | Hypertile | yabai | AeroSpace | Amethyst | Rectangle |
|---|---|---|---|---|---|
| **Price** | $9.99 once, 14-day free trial | Free (MIT) | Free (MIT) | Free (MIT) | Free and open source; Pro is US$9.99 |
| **Tiles automatically** | Yes | Yes | Yes | Yes | No, you place each window |
| **Layout style** | Dwindle, master, columns, grid | Binary space partitioning | i3-style tree (tiles, accordion) | Tall, wide, BSP, columns and more | Halves, thirds, quarters, snap areas |
| **Workspaces** | Its own nine | macOS Spaces | Its own | macOS Spaces | Can't move windows between Spaces |
| **Keyboard shortcuts** | Built in | Needs skhd or similar | Built in | Built in | Built in |
| **Config** | Hyprland-style text file *and* a Settings window | Shell script | TOML file, no GUI | Settings window or YAML | Settings window |
| **Disable SIP?** | No | Only for some features | No | No | No |
| **Needs macOS** | 14+ | 11+ (Intel), 12+ (Apple Silicon) | 13+ | 10.15+ | 14+ (older versions for older macOS) |

## yabai: the most powerful, if you'll do the setup

[yabai](https://github.com/asmvik/yabai) is the long-running heavyweight. It tiles with binary space partitioning, which is close to how Hyprland's dwindle layout feels, and it can control nearly everything about windows, Spaces and displays.

The catch is setup. yabai has no keyboard shortcuts of its own; its README says to define them with skhd or another hotkey tool, so you're configuring two programs. Its config is a shell script. And some features, including creating, moving and destroying Spaces, scratchpad windows, sticky windows and window animations, need System Integrity Protection to be partially disabled. Basic tiling works with SIP on.

**Pick yabai if** you want maximum control, you're comfortable in a terminal, and turning off part of SIP doesn't bother you.

## AeroSpace: i3 for the Mac

[AeroSpace](https://github.com/nikitabobko/AeroSpace) describes itself as an i3-like tiling window manager. It's free, it comes with sensible default shortcuts, and it never asks you to disable SIP. Like Hypertile, it uses its own workspaces instead of macOS Spaces: inactive windows are moved out of view rather than onto another Space.

Two things to know. It's configured only through a TOML file, and the project says it will never have a GUI for settings. And it's still a public beta: the README says it's fine as a daily driver but to expect breaking changes until 1.0. It also isn't notarized, so it's installed through Homebrew.

**Pick AeroSpace if** you've used i3 or Sway, you like keeping your setup in dotfiles, and you don't mind beta software.

## Amethyst: the friendly free option

[Amethyst](https://ianyh.com/amethyst/) has been around for years and is the easiest of the free tiling managers to start with. It's xmonad-style: you pick from a long list of layouts (Tall, Wide, Column, Row, Fullscreen, BSP and more) and windows follow. It has a real Settings window, plus an optional YAML file.

It works with macOS Spaces rather than its own workspaces, with shortcuts to throw a window to another Space. Its default shortcuts use Option-Shift as the base modifier.

**Pick Amethyst if** you want automatic tiling for free without editing files.

## Rectangle: snapping, not tiling

[Rectangle](https://rectangleapp.com) is the app most Mac users already have, and it's excellent at what it does. It moves windows to halves, thirds, quarters and other positions with a keyboard shortcut or by dragging to a screen edge. It's free and open source. Rectangle Pro, a separate paid app, adds more and costs US$9.99 after a 10-day free trial.

But Rectangle isn't a tiling window manager. Its own README says moving or opening windows doesn't rearrange the others. It does have on-demand Tile All, Tile in Rows and Tile in Columns actions, but you trigger them. Rectangle also can't move windows to another Space, because Apple doesn't offer a public API for it.

**Pick Rectangle if** you mostly want two windows side by side and don't want the computer making decisions for you.

## Hypertile: Hyprland's feel, Mac manners

[Hypertile](/hypertile/) is the one I made, because I wanted something that felt like Hyprland and still behaved like a Mac app. Here's what that means in practice:

- **Hyprland-style config.** Settings live in `~/.config/hypertile/hypertile.conf`, with `general {}` blocks, `bind =` lines and `windowrule =` lines. If you have a Hyprland config, a lot of it will look familiar.
- **A Settings window too.** Gaps, borders, layouts and shortcuts can all be changed without touching the file, and the window writes to that same file, so they stay in sync.
- **Four layouts.** Dwindle (the default, just like Hyprland), master, columns and grid. Big displays can get a different layout automatically.
- **Nine workspaces of its own**, separate from macOS Spaces and instant to switch, plus a map of every window with **⌥E**.
- **Shortcuts that work on day one.** Everything is on ⌥ with the vim keys. I wrote a [full guide to the shortcuts](/best-keyboard-shortcuts-tiling-windows-mac/).
- **One permission.** Accessibility, which every window manager needs. No SIP changes, no Screen Recording, no account, no analytics.
- **Signed and notarized by Apple**, so it opens like any other Mac app.

The trade-offs are honest ones: Hypertile costs $9.99 while the others are free, it needs macOS 14 Sonoma or later, and it's newer and smaller than yabai or Amethyst. It's a one-person project.

**Pick Hypertile if** you want the Hyprland way of working on your Mac without disabling SIP, wiring up a separate hotkey daemon, or giving up a Settings window.

## Try it

You can [download the free 14-day trial](https://github.com/bocciaman/hypertile-releases/releases/latest/download/Hypertile.dmg). Every feature works during the trial. If it fits, Hypertile is **$9.99, once**, with no subscription.

[Get Hypertile](https://bocciaman.gumroad.com/l/hypertile)

One tip whichever tool you choose: run only one window manager at a time. Two of them will fight over the same windows.

If you want to see Hypertile in action first, there's a [15-minute video walkthrough](/hypertile-video-walkthrough/), and the [launch post](/hypertile-tiling-window-manager-for-mac/) explains why I built it. And if reading is more your thing than windows, I also make [Legi, a simple reading log app](/legi/).
