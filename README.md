<p align="center"><img src="assets/icon.png" alt="Extension icon" width="96"></p>

<h1 align="center">Private Web Store Extension: Ultra Video Download</h1>

A Chrome extension I built that finds the videos on a web page and saves them to your computer.

<p align="center"><img src="assets/screenshot.png" alt="The extension popup listing two videos found on the page, with a quality menu set to 1080p and Download buttons" width="417"></p>

## What it does

- **Finds videos for you:** a number on the icon shows how many were found on the page.
- **Handles streams, not just files:** reads HLS and DASH playlists and downloads the pieces several at a time.
- **Joins video and sound:** when a site sends them separately, you still get one file.
- **Checks before saving:** makes sure the finished file can actually be played.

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
