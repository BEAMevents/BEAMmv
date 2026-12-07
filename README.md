# BEAMmv

Live media playout for events. People on the local network send pictures and videos from a web page on their phone or laptop; each one becomes a button the operator plays out, several at once, as **cut + fill** on a Blackmagic UltraStudio / DeckLink so the video switcher can key them over its own picture. A Stream Deck can play them too: every picture and video gets a key. Files from the computer are linked where they are, and the whole list can be saved and opened as a show file. By [BEAM Events](https://beamevents.com).

This repository only holds the **installers and updates**.

## Download
Get the latest version from **[Releases](https://github.com/BEAMevents/BEAMmv/releases/latest)**:

- **BEAMmv-x.y.z-mac-arm64.dmg** (Mac, Apple Silicon).
- **BEAMmv-Setup-x.y.z.exe** (Windows) installs BEAMmv. **BEAMmv-Portable-x.y.z.exe** runs without installing.

## Install
- **Mac**: open the .dmg and drag BEAMmv into Applications (it must be in Applications to update itself). The first time, macOS asks whether BEAMmv may find devices on your local network: click **Allow**, or the upload page can't be reached.
- **Windows**: run the Setup file (or the Portable one). The Windows installer isn't code-signed yet, so SmartScreen may warn: click **More info → Run anyway**. When Windows Firewall asks, allow BEAMmv on **private networks**, or phones can't reach the upload page.
- For Blackmagic output install **Blackmagic Desktop Video** (blackmagicdesign.com/support), and in Desktop Video Setup give the device the two SDI outputs you want for cut and fill.

## Updates
Click the version number at the top of the window. Installed copies download new versions in the background and show **Update x.y.z ready**: click it, then **Install & restart**. Nothing installs while something is on air or the Blackmagic output is on. The Windows portable version only links to the download page.

## Bitfocus Companion
In BEAMmv turn on **Output › Allow Bitfocus Companion**. In Companion, go to **Modules › Import module package** and choose **beam-beammv-x.y.z.tgz** from the release, then add a **BEAM Events: BEAMmv** connection with the BEAMmv computer's IP address and port 9510. Its presets give a button for every picture and video.

## Problems?
Use **Help → Send Diagnostics to BEAM…** (or the version number at the top). It sends BEAMmv's log and a short status report to BEAM, never your pictures or videos.
