# Bakso User Guide

Bakso records your Mac's screen as sharp as the original, then helps you tidy it up, cut it and
share it. This guide covers the **0.4.x** beta (macOS 14 or later).

**Contents:** [Install](#1-install) · [Record](#2-record) · [Library](#3-library-recordings) ·
[Editor](#4-editor) · [Export](#5-export) · [Settings](#6-settings) · [Shortcuts](#7-shortcuts) ·
[Updates & feedback](#8-updates-and-feedback) · [Troubleshooting](#9-troubleshooting)

---

## 1. Install

1. Download the latest `Bakso-x.y.z.dmg` from the
   [releases page](https://github.com/caturhidayat/bakso-releases/releases).
2. Open the DMG and drag **Bakso** to **Applications**.
3. Open Bakso from Applications. This beta isn't notarized by Apple yet, so macOS stops it the
   first time: open **System Settings › Privacy & Security**, scroll down, click **Open Anyway**
   and confirm. You only do this once.
4. **Permissions.** Bakso asks when it needs them:
   - **Screen Recording** — required to record the screen. After you allow it, macOS asks to quit
     and reopen Bakso; choose **Quit & Reopen**.
   - **Camera** and **Microphone** — only when you turn them on.

Bakso lives in the **menu bar** (the bakso silhouette). While one of its windows is open it also
shows in the **Dock**; click the Dock icon to open the recorder.

## 2. Record

![The recorder](guide-images/01-recorder-window.png)

Open the **recorder** from the menu bar › **New Recording…** (⌘N), by clicking Bakso in the Dock,
or let it open when Bakso starts. It floats over your windows: point at an icon to see what it is, drag
it to move it, press **Esc** to close it.

The small row on top is for the sound:

- **Microphone** — click the icon to turn it on or off. Click its name to pick another one; the
  same menu has the [clean-up](#clean-up-the-microphone) switches.
- **System audio** — sound from apps and the Mac, on or off.

The main row, from left to right:

1. **Mode**
   - **Studio** — record first, then polish it in the editor (backgrounds, zoom, cuts, captions…).
   - **Instant** — a 1080p MP4 is ready the moment you stop.
     **Keep Editable Copy** (in Options, on by default) also saves the full-quality project, so you
     can edit it later. Turn it off to save only the MP4: much less disk space and work for your
     Mac, but the recording can't be edited in Bakso.
     An hour's project takes roughly 4–6 GB, or 11–13 GB with a 1080p camera; more if the screen
     moves a lot. Short on space? Settings › **Recording** › **HEVC 10-bit, smaller files** takes
     about half.
   - **Live** — streams to YouTube while you record. See [Go live](#go-live-to-youtube-early-test).
2. **What to record** — the button shows what is chosen; click it to change it:
   - **Display** — a whole screen. With more than one monitor, click **Record this display** on the
     screen you want.
   - **Window** — pick one from the list; it's recorded even when other windows cover it.
   - **Area** — drag a rectangle on the screen, then press **Return** (Esc cancels).
3. **Camera** — click to turn it on or off, right-click to pick another one.
4. **Recordings** opens your [library](#3-library-recordings). The recorder and the camera close;
   the recorder is back when you close the library.
5. **Options** (⋯) — the countdown (Off, 3, 5 or 10 seconds), what the mode adds, the devices and
   Settings.
6. The red button **starts recording** (or press ⌥⌘R in any app). A short sound tells you it has
   begun; it isn't in the recording, and you can turn it off in **Settings › General**.

![Choosing a display](guide-images/16-display-picker.png)

### The camera bubble

With the camera on, its bubble shows on screen before and during recording. Its default shape is
the **bakso** bun; circle, rounded square and rectangle are there too.
- While the camera is opening, the bubble shows the Bakso logo.
- **Hover over the bubble** for a small toolbar: smaller, larger, shape, mirror, camera off.
- **Drag the bubble** to another corner; it snaps to the nearest one.
- The bubble is **not captured** in the screen video. The camera is recorded as its own track and
  placed where the bubble was when you export — so you can still change it in the editor.

### While recording

![The island while recording](guide-images/15-island-recording-hover.png)

- A red dot and the recording time sit beside the **notch**. Hover over the notch for **Pause** and
  **Stop**. (On a Mac without a notch, the island is a pill at the top centre.)
- **Is your voice being recorded?** An orange microphone beside the red dot means it isn't: the
  microphone gives no sound at all (muted, or turned down) or was disconnected. The notch drops
  down for a moment to say which. A grey microphone only means you're recording without one.
- Shortcuts: **⌥⌘P** pause/resume, **⌥⌘.** stop; **⌥⌘R** stops too.
- The menu bar has **Stop Recording** and **Pause**.

### Go live to YouTube (early test)

Live streams your screen, camera, microphone and system audio at 30 fps, in 1080p, 720p or 480p.

1. Streaming must be enabled on your YouTube channel. The first time, YouTube can take up to
   24 hours to turn it on.
2. In **YouTube Studio**, choose **Create › Go live › Stream**. For a first try, set the visibility
   to **Private** or **Unlisted**. Copy the **stream key**.
3. In the recorder choose **Live**, click the key button at the right end and paste the key. It's kept in your Mac's
   keychain and never shown again. Treat it like a password: anyone who has it can stream to your
   channel.
4. In **Options** (⋯), pick the **Stream Quality** your upload speed can carry (see the table below).
5. Click the red button to **go live**. Check the picture and sound in YouTube Studio, which runs some seconds behind.
6. **Stop** in the island ends the stream. End the broadcast in YouTube Studio too.

- **Only that button, with Live chosen, starts a stream.** The start shortcut always just records.
- **Pause** keeps the stream open with a still picture and no sound.
- **Keep Editable Copy** (in Options) also saves the full-quality project while you stream. Turn it off to
  only stream.
- **The notch shows how it's going:** a red **LIVE** badge and the time on air. Hover over it for the
  quality and the upload rate. The rate falls when little moves on screen; that's normal. An orange
  badge means the connection is too slow and some frames are left out.
- **If the connection drops**, Bakso reconnects by itself for up to 10 minutes. The notch shows an
  orange Wi-Fi sign meanwhile, and viewers go on from the present moment. If the stream can't come
  back, a recording with a master carries on; without one, Bakso stops and tells you.
- The stream is always 16:9. A screen or window of another shape sits on a teal background, so there
  are no black bars.

**Scenes.** With the camera on when you go live, hover over the notch to choose what viewers see:

| Scene | Viewers see | Shortcut |
| --- | --- | --- |
| Screen + Camera | Your screen with the camera bubble | ⌥⌘1 |
| Screen only | Your screen | ⌥⌘2 |
| Camera only | Your camera, filling the picture; your screen isn't shown | ⌥⌘3 |

The camera flows from one place to the next: its bubble grows into the full picture and shrinks back.

The shortcuts work in every app, but only while you're live. The notch drops down for a moment to show
the scene that's on. With **Keep Editable Copy**, the screen and the camera are recorded whole
whatever the scene, and the changes appear in the editor's camera track, where you can move or delete
them.

**Quality.**

| Stream quality | Uses about | Upload speed to have |
| --- | --- | --- |
| 1080p | 6 Mbps | 10 Mbps |
| 720p | 3 Mbps | 5 Mbps |
| 480p (small text gets hard to read) | 1.2 Mbps | 2 Mbps |

On weak or unsteady Wi-Fi, start with 720p. The quality can't be changed during a stream. The
editable copy is always full quality, whatever you stream in.

### After you stop

**Settings › General › When a recording stops** decides what happens:
- **Open the editor** — straight to the editor (default).
- **Export an MP4** — exports with your default preset, then shows the file.
- **Instant MP4 (ready at stop)** — a 1080p MP4 is already written when you stop.
- **Show the recording in Finder** — keeps the `.bks` project for later.

Recordings are saved as **`.bks`** projects in **Movies › Bakso** (you can change the folder in
Settings). If your Mac shuts down mid-recording, Bakso recovers it the next time it opens.

## 3. Library (Recordings)

![The library](guide-images/02-library.png)

Open it from the menu bar › **Recordings…** (⌘L) or the icon in the recorder.
- **Sidebar:** Recordings, Exported, Not Exported, and **Instant** (every Instant MP4, with or
  without an editable copy). Hide or show it with the toolbar button or **⌃⌘S**.
- **Search** and **Sort** (newest, oldest, longest, largest) in the toolbar.
- **Hover** over a thumbnail for **Edit** and **Play**. **Double-click** to open the editor.
  **Right-click** for Export, Show in Finder and Move to Trash. In **Instant**, double-click plays
  the MP4; **Edit** is there when its master was kept.
- Keyboard: ↑ ↓ select, **Return** opens, **⌘⌫** moves to the Trash, **⇧⌘R** shows in Finder,
  **⌘1–4** switch sections.

## 4. Editor

![The editor](guide-images/09-editor-style.png)

**Layout:** the video on the left with the timeline under it, settings on the right. Bakso's
windows are dark, so you judge the video's colours against a neutral surround; for a light look, or
the same as your Mac, see **Settings › General › Appearance**.
Every change is saved as you go and can be **undone** (⌘Z) / **redone** (⇧⌘Z).

### Timeline
- **Clip** — the recording as a strip of frames. Drag the **handles** at either end to
  **trim**. Click or drag to move the playhead, which shows the time to a tenth of a second.
- **Voice** — how loud your voice is, as it will sound: the flat parts are pauses, good places to
  split. Drag to move the playhead, click for the voice's settings. If the microphone recorded
  nothing, it says so here.
- **Zoom**, **Camera** and **Captions** — blocks on their own tracks. Click empty space to add one,
  drag a block to move it, drag its edges to change its length, press **Delete** to remove it.
- **Overlays** — texts, arrows, boxes and blurs (see below). Those that show together lie on rows.
- **+ Add** puts a zoom, a camera part, a caption or an overlay at the playhead.
- Zoom the timeline with −/+ (⌘− / ⌘+) or the slider. In the middle, where it starts, the timeline
  fills its area; to the left it gets narrower, to the right you see more detail. The playhead keeps its place as you
  zoom, and the timeline follows it as it plays.

### Settings on the right
Click a card's name to unfold it; a folded card says what it is set to. Click something on the
timeline to see only its settings, and **‹** (or **Esc**) to go back.
- **Clip** — speed and volume, for the whole clip or per part (see below).
- **Voice** — microphone clean-up.
- **Background** — the backdrop (gradient or colour), padding, rounded corners, shadow.
  **Screen Only** removes padding, corners and shadow; **Reset** brings back the defaults.
- **Zoom** — **From Clicks** adds a zoom at every click; **Add** puts one at the playhead.
  Select a zoom to set its magnification and whether it follows **the cursor** or **the centre**.
  Bakso tells you how far you can zoom and stay pixel-sharp at the chosen output size.
- **Overlays** — add a text, an arrow, a box or a blur (see below).
- **Cursor** — show or hide it, click rings, size and smoothing. The cursor is redrawn from data,
  so it stays sharp when zoomed.
- **Camera** — shape, corner, size, mirror; and **Hide** or **Move** it for part of the
  video, from the playhead.
- **Captions** — automatic captions (see below).

### Split, delete, speed, volume

![Cuts and speed](guide-images/11-editor-cut-and-speed.png)

1. Put the playhead where you want and press **S** (or **Split**) to split the clip.
2. Click a part. In the panel on the right:
   - **Speed** 0.5× – 4× (voices keep their pitch),
   - **Volume** 0–200% or **Mute**,
   - **Delete Part** (or the **Delete** key) cuts it out.
3. A cut part stays on the timeline, striped; click **Restore** to bring it back. Right-click a
   split line to remove it. **Final** next to the time shows how long the finished video is.

### Clean up the microphone

In the **Voice** card (nothing needs to be selected):
- **Reduce noise** keeps only your voice: fans, hum and keyboard sounds go. Leave it off when you
  record singing or an instrument, because it removes those too.
- **Full, even volume** makes your voice as loud as in other videos, soft and loud words alike,
  without clipping. It's on for new recordings.
- **Lower system audio while talking** turns music and app sounds down under your voice and brings
  them back after.

It all happens on your Mac, and the recorded microphone is kept: turn a switch off and you hear the
original again. The first time takes a moment for a long recording.

To choose what new recordings, Instant files and live streams start with, set it in
**Settings › Recording › Microphone clean-up**. An Instant file or a stream made without the
editable copy can't be changed afterwards.

### Texts, arrows, boxes and blurs

![Overlays](guide-images/17-editor-overlays.png)

1. Put the playhead where it should appear, then **+ Add** (or the **Overlays** card) → **Text**,
   **Arrow**, **Box** or **Blur**.
2. With the video paused, drag it into place; drag its round handles to resize or aim it.
   Double-click a text to edit it.
3. On the timeline, drag its block to move it in time, or the block's edges to change how long it shows.

- They stick to what is on the screen, so they move and grow with it when the video zooms.
- **Box** can **dim everything else**. **Text** can have a label behind it, or stand alone.
- **Blur** hides something private, such as a name or an address. It stays where you put it: play that
  part through to check that nothing scrolls out from under it. For passwords and keys, turn on
  **Solid block instead**.
- A blur is in the exported video only. The recording itself (the .bks file) still has the original
  picture, so share the export, not the project.
- Up to 8 can show at once.

### Crop

![Crop](guide-images/13b-editor-crop.png)

Click **Crop** in the toolbar, drag the frame (or its corners), or lock it to Free / 16:9 / 4:3 /
1:1 / 9:16, then click **Crop**. The screen stays 1:1, so cropping never blurs it.

### Portrait 9:16 (Shorts, Reels, TikTok)

![Portrait](guide-images/13-editor-portrait.png)

Choose **Portrait 9:16** in the **Landscape** menu of the toolbar. The screen fills the top and follows the cursor; your
camera fills the bottom (set its height in the **Camera** card). The output becomes 1080×1920.
One recording can be exported both landscape and portrait.

### Automatic captions

![Captions](guide-images/12-editor-captions.png)

Requires **macOS 26**.
1. **Captions** card → pick the language (English, Indonesian and about 50 more) → **Make Captions**.
   The first time, the language's model downloads once.
2. Speech is recognised **on your Mac**; nothing is sent anywhere.
3. Edit the text right in the list; move or retime lines on the Captions track.
4. Choose **Show in the video**, the position (bottom or top) and the text size, or
   **Export Subtitles (.srt)**.

Note: some languages (Indonesian, for example) come without punctuation, and recognition can mishear
words — read the lines before you export.

### Preview
- **⋯ › Preview Quality** — 1/4, Half or Full (lower plays big recordings more smoothly). Exports are
  always full quality.
- **⤢** (⌃⌘F) — play full screen. **Space** plays/pauses, ←/→ jump, **Esc** (or ⌃⌘F) comes back.
- Editor keys: **Space** play/pause, **←/→** one frame, **⇧←/⇧→** one second.

## 5. Export

![The export window](guide-images/18-export.png)

Click **Export** in the editor's toolbar (⌘E), pick a **Format** and a **Resolution**, then click
**Save Video**. The switch beside Format goes between **Video** (Original, Crisp, Compatible) and
**Share** (YouTube, X, Slack & chat, GIF). Your default preset (Settings › Export) is already picked. You can also right-click a
recording in the Library.

At the top you see the recording's size and about how big the export will be. Bakso works that
out by exporting a few short samples, so it takes a moment and can be off by a fifth or so, more for
a recording that changes a lot from one part to the next.

| Preset | For |
| --- | --- |
| **Original** | The master as recorded, not re-encoded (becomes Crisp when there are trims, cuts or styling) |
| **Crisp (HEVC 10-bit)** | The best quality in a small file |
| **Compatible (H.264)** | Players and sites without HEVC |
| **YouTube** | H.264 up to 4K at YouTube's recommended bitrates |
| **X / Twitter** | H.264 up to 1080p |
| **Slack & chat** | H.264 1080p, small files |
| **GIF** | 10 fps, up to 960 px |

- **Resolution**: Original, 1080p, 1440p, 4K (upright sizes in portrait), each with its exact size.
  Recordings are never enlarged, so sizes above the recording or a platform's limit can't be picked.
- Export progress shows in the toolbar and in the notch; click **✕** (or **Cancel**) to stop it. When
  it's done, click **Show in Finder**. A new export replaces the earlier file only once it's complete.
- Exported files are saved next to the `.bks` project.
- **Separate audio tracks** (in the export window, or Settings › Export): the file also carries the
  microphone and the system audio as their own named tracks next to the mix, in a `.mov`, so
  Final Cut, Premiere or Resolve can level them apart. Players still play only the mix.
  (Not for the YouTube, X and chat presets.)

## 6. Settings

Open them from the menu bar › **Settings…** (⌘,) or **Options** (⋯) in the recorder.

![Settings](guide-images/04-settings-general.png)

- **General** — the appearance (Dark, Light or System), what happens when a recording stops, the countdown and
  the start sound, opening the recorder when Bakso starts, opening at login, the **save folder** (**Change…**), updates and feedback.
- **Recording** — tracks recorded by default (system audio, microphone, camera, key presses) and
  the master quality (HEVC 10-bit recommended; **smaller files** for about half the size, with a little less
  detail when a lot moves; ProRes for professional workflows), and
  **Microphone clean-up**.
- **Export** — the default preset.
- **Shortcuts** — change every shortcut (see below).
- **Permissions** — what's allowed, with buttons to allow the rest.

## 7. Shortcuts

Change any of them in **Settings › Shortcuts**: click a shortcut and press the new keys
(Esc cancels, Delete clears it).

![Shortcuts](guide-images/07-settings-shortcuts.png)

| Action | Default | Works |
| --- | --- | --- |
| Start recording | ⌥⌘R | In every app |
| Stop recording | ⌥⌘. | In every app |
| Pause / resume | ⌥⌘P | In every app |
| Live scenes: Screen + Camera / Screen only / Camera only | ⌥⌘1 / ⌥⌘2 / ⌥⌘3 | In every app, while live |
| Recorder window | ⌘N | Bakso |
| Recordings | ⌘L | Bakso |
| Library sidebar | ⌃⌘S | Library |
| Refresh / Open / Trash / Show in Finder | ⌘R / ⌘O / ⌘⌫ / ⇧⌘R | Library |
| Play / pause | Space | Editor |
| Split | S | Editor |
| Full screen | ⌃⌘F | Editor |
| Delete selection | Delete | Editor |
| Undo / Redo | ⌘Z / ⇧⌘Z | Editor |

## 8. Updates and feedback

- **Updates** — Bakso checks for updates once a day and installs them in place; your permissions
  stay granted. Check now from the menu bar › **Check for Updates…**. Every update is verified
  with Bakso's signing key before it installs.
- **Send Feedback…** (menu bar, Settings, or the Library's sidebar) — pick Bug / Idea / Other, write
  a message and press **Send**. It goes straight to Bakso's developer, without an account or leaving
  the app. Add your email if you'd like a reply, and system info if you like; **What will be sent**
  shows everything first. Your recordings are never included.
- **After a crash**, Bakso asks whether you'd like to send a report. Nothing is sent without your
  say-so, and you can turn the question off in Settings.

## 9. Troubleshooting

**"Screen Recording is off" even though I allowed it.**
Quit Bakso (menu bar › Quit Bakso) and open it again — macOS applies the permission only after a
relaunch. Still off? In **System Settings › Privacy & Security › Screen & System Audio Recording**,
select Bakso, click **−** to remove it, open Bakso again and allow it once more.

**My Mac won't open Bakso ("Apple could not verify…").**
See step 3 of [Install](#1-install): System Settings › Privacy & Security › **Open Anyway**.

**The camera or microphone isn't recorded.**
Check that its switch is on in the recorder, that the right device is selected, and that it's
allowed in **Settings › Permissions**.

**Captions aren't available.**
Captions need macOS 26. The first time you use a language, its model has to download (internet
needed once).

**Recordings on my external monitor look less sharp.**
Bakso records each monitor at its native resolution. A 1080p monitor at 1× gives a 1920×1080
video — not as sharp as a Retina screen.

**Where are my recordings?**
In **Movies › Bakso**, or the folder you chose in Settings › General. Open it from the menu bar ›
Recordings… or the folder link in the Library's sidebar.

**Still stuck?** Use **Send Feedback…** and tell us the steps you took.
