# Getting Started

This page explains how to install and run WebTrack in a local Chrome-based browser environment.

## Prerequisites

Before installing the extension, make sure you have:
- a modern Chrome or Chromium-based browser,
- developer mode enabled in the browser extension settings,
- access to the repository files on your machine.

## Installation

1. Clone or download the repository.
2. Open Chrome and go to:
   `chrome://extensions`
3. Turn on Developer mode in the top-right corner.
4. Click **Load unpacked**.
5. Select the repository folder containing `manifest.json`.
6. Pin the extension if desired for easier access.

## First-run behavior

When the extension loads:
- it initializes tracking listeners,
- starts collecting active usage data,
- and begins recording tab activity based on browser state.

The extension does not require a login or backend account.

## What you will see

After installation, WebTrack exposes:
- a popup for daily usage snapshots,
- a dashboard for weekly trends and insights,
- a cleanup interface for reviewing inactive tabs.

## Local development notes

The project is built as a Manifest V3 Chrome extension and includes:
- background service worker logic,
- persistent local storage,
- UI panes for popup and dashboard,
- and test tooling for validation.

## Related pages

- [How Tracking Works](How-Tracking-Works)
- [Architecture Overview](Architecture-Overview)
- [Dashboard and Insights](Dashboard-and-Insights)
- [Tab Cleanup and Suggestions](Tab-Cleanup-and-Suggestions)