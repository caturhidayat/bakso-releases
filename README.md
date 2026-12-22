# Bakso — releases

Downloads and the update feed for **Bakso**, crisp screen recording for the Mac.
The app's source is not here; this repository holds only the builds.

📖 **[User guide](GUIDE.md)** — recording, editing, exporting, shortcuts and troubleshooting.

## Install (beta)

1. Download the latest `Bakso-x.y.z.dmg` from [Releases](https://github.com/caturhidayat/bakso-releases/releases).
2. Open it and drag **Bakso** to **Applications**.
3. Open Bakso. Because this beta is not notarized by Apple yet, macOS stops it the first time:
   open **System Settings › Privacy & Security**, scroll down and click **Open Anyway**, then confirm.
   This is needed only once.
4. Allow **Screen Recording** (and Camera / Microphone if you use them) when Bakso asks.

Requires macOS 14 or later. Automatic captions need macOS 26.

## Updates

Bakso checks this feed once a day (`appcast.xml`) and installs updates in place.
Every update is verified with Bakso's signing key before it is installed,
and your permissions stay granted.
