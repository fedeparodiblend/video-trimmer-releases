# Video Trimmer

A small Mac app that trims a video at exact frames: where you cut is where it cuts. Only the few frames around each cut
are re-encoded; the rest is copied untouched. H.264, HEVC (iPhone HDR included) and ProRes, in MOV / MP4. WebM and AV1
videos (from the web) open too: the part you keep is converted to an H.264 MP4.

![Video Trimmer with a video open: the picture, In and Out on the timeline, and the Trim button](Video%20Trimmer%20Screenshot.png)

This repository holds the downloads only. Once installed, the app updates itself: **Settings › check for updates**.

## Install

1. Download the `.dmg` from the [latest release](../../releases/latest) and drag **Video Trimmer** to **Applications**.
2. The first time you open it, macOS says it can't check it (the app isn't notarized by Apple). Click **Done**, then
   go to **System Settings › Privacy & Security**, scroll down and click **Open Anyway** next to Video Trimmer.
   That's needed only once.

Needs a Mac with Apple silicon (M1 or later) and macOS 13 Ventura or later.

To open a video: drop it on the window, or right click it in Finder › **Open With › Video Trimmer**, or › **Video
Trimmer** at the bottom of the menu.

## About

Video Trimmer is a personal tool I made for my own work and share in case it's useful to someone else. It's free and
provided as is, without warranty of any kind. Trimming never changes the video you open (unless you turn on *Replace
the original file*, which moves the original to the Trash), but keep a copy of anything you can't afford to lose.
