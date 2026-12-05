---
title: "The Best Keyboard Shortcuts for Tiling Windows on a Mac"
author: "A.B. Anwar"
description: "Every keyboard shortcut you need to tile, move, resize and organize windows on a Mac with Hypertile, plus how to change them in a Hyprland-style config."
date: 2026-12-04
url: /best-keyboard-shortcuts-tiling-windows-mac/
image: /img/hypertile-launch.webp
categories:
  - Apps
  - macOS
tags:
  - Hypertile
  - Keyboard Shortcuts
  - Window Management
  - Tiling
  - Productivity
draft: false
---

The whole point of a tiling window manager is that you stop reaching for the mouse. Windows arrange themselves, and a handful of shortcuts covers everything else: moving focus, swapping windows, resizing, and jumping between workspaces.

This is the set of shortcuts I use every day in [Hypertile](/hypertile/), my tiling window manager for Mac. They're the defaults, so they all work the moment you install it.

<!--more-->

## The pattern: one modifier, three layers

Every Hypertile shortcut starts with **⌥** (Option). Once you learn the pattern, you don't need to memorize much:

- **⌥** + a key moves your **focus**.
- **⌥⇧** (Option-Shift) + the same key moves the **window**.
- **⌃⌥** (Control-Option) + the same key **resizes** it.

The direction keys are the vim keys: **H** left, **J** down, **K** up, **L** right. Your fingers never leave the home row.

## Why not the arrow keys?

This is the question I get most. On a Mac, ⌥ with the arrow keys jumps by word, and ⌥⇧ with the arrows selects by word. Those work in every text field on your system. A global shortcut swallows the keystroke before the app sees it, so binding ⌥+arrows for windows would break word navigation everywhere. The vim keys do the same job without taking anything away. (If you really want arrows, you can bind them yourself. More on that below.)

## Moving around

| Shortcut | What it does |
|---|---|
| ⌥H / ⌥J / ⌥K / ⌥L | Focus the window to the left / below / above / right |
| ⌥N / ⌥⇧N | Focus the next / previous window |
| ⌥⇧H / ⌥⇧J / ⌥⇧K / ⌥⇧L | Swap the focused window with its neighbor in that direction |
| ⌃⌥H / ⌃⌥L | Make the window narrower / wider |
| ⌃⌥K / ⌃⌥J | Make the window shorter / taller |

A focus border shows which window is active, so you always know where your typing is going.

## Workspaces

Hypertile has nine workspaces of its own, separate from macOS Spaces, and switching is instant.

| Shortcut | What it does |
|---|---|
| ⌥1 to ⌥9 | Go to workspace 1 to 9 |
| ⌥Tab | Go back to the last workspace you were on |
| ⌥[ / ⌥] | Go to the previous / next workspace that has windows |
| ⌥⇧1 to ⌥⇧9 | Send the focused window to that workspace and follow it |
| ⌃⌥1 to ⌃⌥3 | Send the window to workspace 1 to 3 and stay where you are |
| ⌥E | Show a map of every workspace and every window |

⌥Tab is the one that changed how I work. Two workspaces, one key to flip between them, like ⌘Tab for whole setups.

## Layouts

| Shortcut | What it does |
|---|---|
| ⌥M | Cycle this workspace through dwindle, master, columns and grid |
| ⌥T | Flip the split direction (side by side or stacked) |
| ⌥⇧Return | In master layout, swap the focused window into the big spot |
| ⌥⇧T | Re-tile: even out the splits and bring a window out of macOS full screen |

Each workspace remembers its own layout, so one can be columns for code and another master for writing.

## Windows that shouldn't tile

| Shortcut | What it does |
|---|---|
| ⌥V | Float the window above the tiles, or tile it again |
| ⌥⇧V | Float the window at the size its app normally opens at; press again to re-tile |
| ⌥F | Maximize the window, keeping the gaps |
| ⌥⇧F | Make the window full screen |
| ⌥Q | Close the window |

## The mouse, when you want it

Hold **⌥** and drag anywhere inside a window to move it. Hold **⌥** and right-drag to resize it. You can also drag a tiled window by its title bar onto another one to swap them, or drag the edge between two windows to move the split.

## Hypertile itself

| Shortcut | What it does |
|---|---|
| ⌥⇧P | Pause tiling. Every window comes back on screen, and ⌥ types special characters normally until you resume |
| ⌥, | Open Settings |
| ⌥⇧R | Reload the config file |
| ⌥⇧E | Quit Hypertile |

Pause is handy when you need to type a lot of special characters, like accented letters, that use ⌥.

## Changing a shortcut

Every shortcut lives in a plain-text file at `~/.config/hypertile/hypertile.conf`, written in Hyprland-style syntax. A binding is one line:

```
$mod = ALT

bind = $mod, H, movefocus, l
bind = $mod SHIFT, H, movewindow, l
bind = $mod CTRL, H, resizeactive, -60 0
bind = $mod, M, togglelayout
```

Want Command instead of Option as your base key? Change `$mod = ALT` to `$mod = CMD`, and every shortcut follows. Want the arrow keys after all? Add a line like `bind = $mod, left, movefocus, l`. Save the file and press ⌥⇧R to reload, and the change takes effect.

If you'd rather not edit a file, the Shortcuts tab in Settings lists every binding with a plain-English description, and any change you make there is written back to the same file.

## Try them yourself

The fastest way to learn these is to use them for a day. You can [download the free 14-day trial](https://github.com/bocciaman/hypertile-releases/releases/download/v0.3.1/Hypertile-0.3.1.dmg), with every feature included. After that, Hypertile is **$9.99, once**.

[Get Hypertile](https://bocciaman.gumroad.com/l/hypertile)

Still deciding which tiling window manager to use? I compared [Hypertile, yabai, AeroSpace, Amethyst and Rectangle](/hyprland-on-mac-tiling-windows-macos/). You can also watch the [video walkthrough](/hypertile-video-walkthrough/), where I go through these shortcuts on a real desktop. And if you track your reading, take a look at [Legi, my reading log app](/legi/).
