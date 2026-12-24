# FoxDroid

FoxDroid is the Linux-based operating-system project. **FoxDroid-0 is a separate legacy Windows Mobile / Windows Phone project.**

## UI simulator

The root of this repository contains a touch-friendly browser simulator for the planned FoxDroid interface.

### Features
- Animated FoxDroid boot screen
- Home dashboard and device overview
- App launcher with application preview pages
- Update Center with a local demo check
- Settings for appearance, motion and compact layout
- Quick settings and notification panels
- Installable Progressive Web App (PWA) with an offline app shell

### Test on Android
1. Open the published GitHub Pages website in Chrome on Android.
2. Open Chrome's menu.
3. Choose **Install app** or **Add to Home screen**.
4. Launch FoxDroid from the home screen.

For local desktop testing, open `index.html` in a browser. PWA installation and service workers require a secure origin such as GitHub Pages or localhost.

## Publish with GitHub Pages
In the repository, open **Settings → Pages** and choose **Deploy from a branch**, select **main** and **/(root)**, then save. GitHub will publish the site at:

`https://foxythefox2545.github.io/FoxDroid/`

## Important scope
This repository currently provides an **interface simulator**, not a bootable Linux distribution. The Update Center is a UI demonstration: it does not contact an update server, download packages, modify partitions, or install OS updates. A real FoxDroid distribution, installer, hardware support, and secure update infrastructure are separate development milestones.

## Project direction
- Linux desktop distribution for VMware as the first bootable target.
- Raspberry Pi support as a later ARM64 target.
- Keep the browser simulator separate from the actual OS build system.
