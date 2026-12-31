<p align="center"><img src="assets/icon.png" alt="Extension icon" width="96"></p>

<h1 align="center">Private Web Store Extension: Ultra Video Download</h1>

A Chrome extension I built that finds the videos on a web page and saves them to your computer. Any websites if you can watch you can download, except Netflix due to their high level of encrypton, this tool allows you to download Youtube, Tiktok, Insta and many other sources. This is a banned tool, too dangerous to pass around so code is private, normal AI won't be able to do build this, you need to know your crafts.

<p align="center"><img src="assets/screenshot.png" alt="The extension popup listing two videos found on the page, with a quality menu set to 1080p and Download buttons" width="417"></p>

## What it does

- **Finds videos for you:** a number on the icon shows how many were found on the page.
- **Handles streams, not just files:** reads HLS and DASH playlists and downloads the pieces several at a time.
- **Joins video and sound:** when a site sends them separately, you still get one file.
- **Checks before saving:** makes sure the finished file can actually be played.

## Technical highlights

- **FFmpeg inside the browser:** joins video and sound with a WebAssembly build of FFmpeg. Nothing is re-encoded, so it's fast and the quality doesn't change.
- **Parallel download engine:** 8 connections at once, with large files split into byte ranges. A piece that stalls for 15 seconds is restarted, and failed pieces are tried up to 4 times.
- **My own HLS and DASH parsers:** written from scratch, covering quality levels, separate sound tracks, byte ranges and DASH's segment templates, lists and timelines.
- **Video and sound in sync:** packets are read side by side by timestamp and converted to the output's time units, which also keeps the joining buffer small.
- **Byte-level MP4 work:** reads the file's box structure to catch broken files before saving, repairs invalid track IDs, and restores the VP9 decoding details that get lost when joining.
- **Built around Manifest V3 limits:** Chrome shuts down idle background workers, so heavy work runs in an offscreen page, and the video list survives worker restarts.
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
