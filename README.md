<p align="center"><img src="assets/icon.png" alt="Extension icon" width="96"></p>

<h1 align="center">Private Web Store Extension: Ultra Video Download, Ad blockers, Trace Erasers</h1>

A Chrome extension I built that finds the videos on a web page and saves them to your computer FOR FREE even when you can't find the download button with highest qualities. It also blocks multiple kind of ads. It also protects privacy and reject websites to track your movements.

This tool allows you to download Youtube, Tiktok, Insta and many other sources. This is a banned tool, too dangerous to pass around so code is private. Even frontier model AI refused to build it. You have to know your crafts to build it.

<p align="center"><img src="assets/screenshot.png" alt="The extension popup listing two videos found on the page, with a quality menu set to 1080p and Download buttons" width="417"></p>

## What it does

- **Finds videos for you:** a number on the icon shows how many were found on the page.
- **Handles streams, not just files:** reads HLS and DASH playlists and downloads the pieces several at a time.
- **Joins video and sound:** when a site sends them separately, you still get one file.
- **Checks before saving:** makes sure the finished file can actually be played.

## Removes ads: before and after

The extension also cleans ads off web pages and blocks tabs that sites open on their own.

<table>
<tr><th width="50%">Before</th><th width="50%">After</th></tr>
<tr>
<td valign="top"><img src="assets/ads-before.webp" alt="Before: a page covered by a pop-up ad, a grid of banner ads at the top and more banners stuck to the bottom"></td>
<td valign="top"><img src="assets/ads-after.webp" alt="After: the same page with the pop-up and all the banners gone, showing only its own content"></td>
</tr>
</table>

It handles more than banners:

| Kind of ad | What the extension does |
|---|---|
| **Banners and ad frames** | Hides them, including ones the site hosts itself, and closes the gaps they leave |
| **Pop-ups over the page** | Hides them and lets the page scroll again |
| **Banners stuck to the screen** | Hides ads that follow you as you scroll |
| **Tabs that open by themselves** | Closes new tabs that go to another site when you didn't click a link to it |
| **Your page turning into an ad** | Stops the switch, or brings your page back |
| **Invisible links over the page** | Catches the click before it opens an ad |
| **Ads from known ad servers** | Blocks them before they load, including many inside video players |

Ad removal and tab blocking each have their own switch, and either can be turned off for a single site. If a tab was blocked by mistake, one click opens it.

Some ads still get through, such as video ads that come from the same server as the video, and text ads that look like normal content.

## Technical highlights

- **FFmpeg inside the browser:** joins video and sound with a WebAssembly build of FFmpeg. Nothing is re-encoded, so it's fast and the quality doesn't change.
- **Parallel download engine:** 8 connections at once, with large files split into byte ranges. A piece that stalls for 15 seconds is restarted, and failed pieces are tried up to 4 times.
- **My own HLS and DASH parsers:** written from scratch, covering quality levels, separate sound tracks, byte ranges and DASH's segment templates, lists and timelines.
- **Video and sound in sync:** packets are read side by side by timestamp and converted to the output's time units, which also keeps the joining buffer small.
- **Byte-level MP4 work:** reads the file's box structure to catch broken files before saving, repairs invalid track IDs, and restores the VP9 decoding details that get lost when joining.
- **Built around Manifest V3 limits:** Chrome shuts down idle background workers, so heavy work runs in an offscreen page, and the video list survives worker restarts.
- **Ad detection by scoring:** a banner is judged on several clues together, such as its shape, where it leads and what it's called. New elements are checked as the page adds them, so most ads never appear.
- **Click tracking to stop ad tabs:** compares where a new tab goes with what you really clicked, so normal links and common sign-in and payment windows keep working.
- **No framework, no build step:** about 2,900 lines of plain JavaScript modules, plus two open-source media libraries.

## How to use it

1. Open a page with a video and start playing it.
2. Click the extension's icon.
3. Pick a video, choose the quality if there is a menu, and click **Download**.

## Limits

- DRM-protected videos and live streams can't be saved.
- Very long videos need plenty of free memory.

## Built with

JavaScript, Chrome Manifest V3, WebAssembly (libav.js) and mux.js.

## About this repo

This is a private extension, so this page only shows what it does. The source code isn't included.

Please save only videos you own or have permission to download.
