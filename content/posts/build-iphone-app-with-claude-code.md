---
title: "How I Built an iPhone App With Claude Code (No Coding)"
author: "A.B. Anwar"
description: "I built Orin, an iPhone mindfulness bell, with Claude Code and no hand-written code. Watch the full build: App Store research, Focus mode, Siri, the icon and TestFlight."
date: 2026-12-17T08:05:00-08:00
url: /build-iphone-app-with-claude-code/
image: /img/orin-video.webp
image_alt: "A.B. Anwar next to the Orin bell icon with the words It Runs Itself"
categories:
  - Apps
  - iOS
tags:
  - Claude Code
  - iPhone
  - Shortcuts
  - Focus Mode
  - Video
  - Indie Apps
draft: false
youtube_id: "6GgtxpmSskQ"
video_duration: 788
video_chapters:
  - { start: 0, title: "Intro" }
  - { start: 17, title: "Why I wanted a mindfulness bell" }
  - { start: 78, title: "The idea" }
  - { start: 164, title: "Kick-off" }
  - { start: 223, title: "The first bell" }
  - { start: 306, title: "The 64-notification limit" }
  - { start: 377, title: "Focus runs it" }
  - { start: 451, title: "Shortcuts & Siri" }
  - { start: 524, title: "The icon & the look" }
  - { start: 610, title: "Shipping to TestFlight" }
  - { start: 723, title: "What's next" }
---

I didn't touch the app. My phone decided it was time to breathe. In this video I build **Orin**, an iPhone mindfulness bell, with **Claude Code**, from checking the App Store for competitors all the way to installing it from TestFlight, without writing the code myself.

<!--more-->

## Video

{{< youtube 6GgtxpmSskQ >}}

## Why I wanted a mindfulness bell

When you're stressed and need a break, what tells you to take one? I wanted a bell that reminds me to stop and take one slow breath during the day, without me having to remember to start it. That last part is the whole point: the computer should do the remembering, not me.

Orin is named after the Japanese bowl bell. It rings at the times you choose, even when the app is closed, and it turns itself on with my Work Focus.

## How I built it with Claude Code

### 1. Check what's already on the App Store

Before building anything, I searched the App Store for "mindfulness bell". The best-known one hadn't been updated in about five years. That told me there was room for a simple, modern version that works with iOS automation.

### 2. Give Claude Code a small, clear first version

My first prompt kept the scope tight: an iPhone-only app, no Apple Watch, no iPad and no subscriptions. Claude Code followed the same playbook I used for my reading app, [Legi](/legi-reading-log-is-on-the-app-store/), and built the first screens in the iOS Simulator.

### 3. Hear the first bell

The real test was whether it would ring by itself. It rang in the Simulator first, then on my own iPhone, with the sound coming from Orin and nothing else.

### 4. Get past iOS's 64-notification limit

Here's the catch most people don't know about: iOS only lets an app schedule **64 notifications** at a time. With a bell every 15 minutes, that runs out in 16 hours and the app would go quiet. The fix was to have Orin top the queue back up every time a bell rings or the app opens, so the count goes 64, 63, 62… and back to 64.

### 5. Let Focus mode run it

Next I asked for a **Focus filter**. Now the bells start on their own when Work Focus turns on, and stop when it turns off. I never open the app.

### 6. Add Shortcuts, Siri and the Action button

For the moments I just want one breath right now, Orin has Shortcuts actions: start bells, stop bells, ring now and set the interval. They work with the Action button and with Siri: "Hey Siri, breathe with Orin."

### 7. Design the icon

I described what I wanted, a bowl with waves and a lit candle in orange, asked for numbered variations, and picked one with a white bowl. Claude Code made light and dark versions.

### 8. Ship it to TestFlight

Finally, Claude helped me set up App Store Connect in Chrome, add an internal tester, and upload the build. A few minutes later the TestFlight email arrived on my phone and Orin was installed like a real app.

## Do you need to know how to code?

No, not to follow along. I described what I wanted in plain English, tested on my iPhone, and asked for changes when something wasn't right. What helps is knowing what you want the app to do and keeping the first version small. You do need a Mac and an Apple Developer account to put an app on your own iPhone through TestFlight.

## Chapters

- 0:00 Intro
- 0:17 Why I wanted a mindfulness bell
- 1:18 The idea
- 2:44 Kick-off
- 3:43 The first bell
- 5:06 The 64-notification limit
- 6:17 Focus runs it
- 7:31 Shortcuts & Siri
- 8:44 The icon & the look
- 10:10 Shipping to TestFlight
- 12:03 What's next

## More apps I've built

- [Legi](https://apps.apple.com/us/app/legi-reading-log/id6832634207), a private reading log for iPhone. [Read the launch post](/legi-reading-log-is-on-the-app-store/).
- [Hypertile](/hypertile/), a tiling window manager for Mac. [Watch the walkthrough](/hypertile-video-walkthrough/).

You can see all of them on the [Apps page](/apps/). If you'd like more builds like this, [subscribe on YouTube](https://www.youtube.com/@AutomationMaestro?sub_confirmation=1).

<small>Music in the video: Golden Hours by Qlowdy, licensed under CC BY 3.0.</small>
