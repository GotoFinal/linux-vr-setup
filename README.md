# My Linux (+VR) setup

People said to use Linux, it's simple... it just works... So finally after 3-4 months of trying to make it not suck I'm publishing this dump of my horrific setup that I hope to get rid of one day.  
But thanks to huge amounts of AI slop I've managed to make it work, now I'm trying to slowly polish these changes and push them upstream - at least the generic fixes that would apply to everyone.

Disclaimer: Most of this is designed to only work for me and my setup. Use at your own risk and expect it to not work for your needs. A lot of code is AI slop mess that no one even read yet - but each commit is rewritten and often solution redesigned before I try to push it upstream, so it takes long time.

From good news, with all of that crap, it runs waaay better than the Windows setup. And it only did cost me like a month of my free time and 200$ on AI subscriptions! (if counting like a proportion of time/cost on these projects only)

## Hardware

- AMD Ryzen 9 7950X3D, NVIDIA GeForce RTX 5090
- Bigscreen Beyond 2e with Bigeye eye cameras, plus a Babble face camera
- Lighthouse base stations in two rooms, Index controllers and Tundra trackers

## Software stack

| Layer | What I use |
|---|---|
| OS / desktop | Fedora 45, KDE Plasma 6.8 on Wayland |
| GPU driver | NVIDIA 620.85.02 (RPM Fusion), with my patched open kernel modules |
| OpenXR runtime | [Monado](https://github.com/GotoFinal/monado) (my fork), managed with [Envision](https://gitlab.com/gabmus/envision) |
| Lighthouse driver | [openhouse](https://github.com/GotoFinal/openhouse) (my fork): an open replacement for SteamVR's Lighthouse driver, loaded by Monado |
| OpenVR → OpenXR | [xrizer](https://github.com/GotoFinal/xrizer) (my fork) |
| Overlay | [WayVR](https://github.com/GotoFinal/wayvr) (my fork) |
| Sleeping in VR | [NemuriXR](https://github.com/GotoFinal/NemuriXR) (my fork) |
| Eye and face tracking | LegendEye, my own Linux port (see [Eye and face tracking](#eye-and-face-tracking)) |
| Game | VRChat through SpookySkeletons' [proton-rtsp](https://github.com/SpookySkeletons/proton-rtsp) 11, with [my Wine fork](https://github.com/GotoFinal/wine) and DXVK with the [gplasync](https://gitlab.com/Ph42oN/dxvk-gplasync) patch |

## Fixed upstream

Things I got fixed in the original projects, so they are not in my forks (anymore), I hope this will be the longest section of this file one day...

- **KIO** ([!2580](https://invent.kde.org/frameworks/kio/-/merge_requests/2580), merged): KCoreDirLister finds a removed file with a binary search. It compared every item of the folder for every removed file: moving 1,500 files out of a folder with 55,000 items blocked every application showing that folder for 10 seconds.
- **Qt**: QMimeGlobPattern compiles the regular expression of a glob only once instead of on every match (merged into `dev`, to be picked to 6.12).

## My forks

Click a title to open the fork to read the detailed change log in each readme.  
Click on the short summary to see the longer list of changes.

### [Monado](https://github.com/GotoFinal/monado)

<details>
<summary>The OpenXR runtime. Hotplugging, recovering from USB and display dropouts, and a lot of runtime controls. Many of these expect my WayVR fork, which has the controls for them.</summary>

From [Eidenz's fork](https://github.com/Eidenz/Monado):
- Hotplug controllers and trackers.
- Freeze one app's controllers, while overlays and other apps keep tracking them.
- Report whether a device is on and tracked, and hold the last pose of a device that goes dark.
- Report where a device is, without an OpenXR session.
- Follow SteamVR's room setup while running.

Recovering from dropouts:
- Get the headset back after its USB drops, or when it's stuck calibrating.
- Reload the driver when tracker dongles come back after a USB hub reset.
- Get the display back after its link drops.
- Lease the headset from KWin instead of through Xwayland, which crashed with every X11 app a few seconds after each Monado stop.

Runtime controls (`monado-ctl` and libmonado):
- Render scale and frame rate cap while the game runs.
- Switch the display refresh rate.
- Display colour gain, for a warmer image at night.
- Dynamic resolution.
- Turn a controller or tracker off.
- Turn controllers and trackers off when Monado exits, like SteamVR.
- Override a device's pose for apps (used by NemuriXR).
- Per-app IO modes for each kind of input (used by WayVR to hold the game's input).
- Keep runtime settings over a restart.

Image quality:
- Supersample filter, and the game's image no longer squashed to 100% whenever an overlay is shown.
- Optional margin around the field of view.

Screenshots and mirror:
- In-headset screenshots on trigger + system button, like SteamVR.
- Desktop mirror: choice of eyes and the black border cropped.

Stability and smaller fixes:
- Refuse a broken playspace offset.
- Race in the IPC server.
- Shared memory leak in libmonado.
- Faster shutdown, so Envision doesn't kill the service before it releases the devices.
- Frame pacing with a frame rate cap.
- Sleep before waiting for the present, instead of NVIDIA's driver polling.

Logging:
- Service log on disk.
- The Lighthouse driver's log in that file.
- Frame timing log.

</details>

### [openhouse](https://github.com/GotoFinal/openhouse)

<details>
<summary>The open Lighthouse driver. I have 2 rooms that are mostly not connected through base stations, but sometimes a device is visible to both for a split second; this fork optimizes for that.</summary>

Walking between rooms:
- Faster room switching: about 2 seconds instead of 20.
- The room is chosen by the devices that are moving, so trackers charging in the other room can't keep it active.
- Devices reacquire after a room change instead of searching for the old room forever.
- A level correction still in progress is dropped when switching rooms.

Keeping the two rooms' stations apart:
- Separate rooms aren't merged from a short glimpse; they still are after a minute if more than one device sees both.

Levelling the view:
- Level the room from moving devices only.
- Level at once in a room whose stations moved a lot, instead of at 0.5° per second.
- Keep each room's level when walking between rooms.
- Manual level command.

Diagnostics and replays:
- Extra logs about tilt and gravity across rooms.
- Replays use the session clock.

</details>

### [xrizer](https://github.com/GotoFinal/xrizer)

<details>
<summary>The OpenVR to OpenXR layer VRChat runs on. Buttons with a double-press binding behave like in SteamVR, and the game quits instead of crashing when Monado stops.</summary>

Input:
- A button that also has a double-press binding waits to see whether a second press follows, like SteamVR. VRChat's quick menu no longer opens on top of the action menu.
- Shorter default and configurable double-press window.

Stability:
- The game quits cleanly instead of crashing when the runtime stops.
- A frame with a broken pose is dropped instead of crashing the game.

Overlays:
- Overlays from the game are no longer washed out.

</details>

### [WayVR](https://github.com/GotoFinal/wayvr)

<details>
<summary>The overlay. KDE window overlays without screen sharing prompts, XSOverlay-like grabbing, flexible bindings, and controls for my Monado fork.</summary>

KDE Plasma:
- Screens captured straight from KWin, no screen sharing prompts.
- Any single window as an overlay, with real input.
- Screens follow monitors being turned on, off, moved or rescaled.

Grabbing and moving overlays:
- XSOverlay-like grabbing, moving and zooming.

Input bindings:
- Generic bindings engine with an in-VR editor.
- Haptics for overlay interactions that you can actually feel.
- The game's input is held while pointing at overlays, so grabbed things stay grabbed.

Playspace:
- Playspace controls only while the overlay is hidden.
- Reset only the rotation.
- Thumbstick turn and flying while rotating.
- Follow other programs' playspace moves.
- Never send a broken playspace offset.

Keyboard:
- Key labels follow Shift and AltGr.
- Customizable row heights.

Dashboard (Monado tab):
- Render scale, frame rate limit, supersample filter and dynamic resolution.
- Bigscreen Beyond brightness.

</details>

### [NemuriXR](https://github.com/GotoFinal/NemuriXR)

<details>
<summary>The VR sleeping utility, still in active development.</summary>

- Sleep phases can change Monado's render scale, frame rate cap and refresh rate to save power.
- VRChat: a status per sleep phase, and an auto-reply to invites while asleep.
- Bigscreen Beyond quick controls: brightness, fan and colour temperature, with safety limits.
- Sandboxed Luau event scripts with per-script settings.
- Tracking guard while asleep: holds a recorded pose for a device that slips.
- Turns off controllers and trackers with a low battery while asleep.
- Activity log of what the automations did.

</details>

### [Wine for proton-rtsp](https://github.com/GotoFinal/wine)

<details>
<summary>VRChat froze for a moment every time a video player resolved a URL, because it starts yt-dlp.exe.</summary>

- New processes start with `posix_spawn()` instead of `fork()`.
- The product name of a new process is read without mapping its whole image.

</details>

VRChat runs on a copy of proton-rtsp with this Wine and with DXVK 3.1.1 plus the [gplasync](https://gitlab.com/Ph42oN/dxvk-gplasync) patch, which compiles shaders asynchronously, to cut the freezes while avatars load.

### KDE Plasma and apps

Built as Fedora RPMs (Fedora's spec plus my patches), installed over the stock packages and kept with `dnf versionlock`. Most to fix poor performance when operating on large folder + some UX fixes + customized image viewer/editor.

#### [KWin](https://github.com/GotoFinal/kwin)

<details>
<summary>Separate SDR and HDR brightness, and a workaround for Chromium clipping HDR video.</summary>

- Optional independent SDR and HDR brightness: the SDR brightness slider no longer dims HDR content or cause it to clip.
- Optional workaround for Chromium before 159 clipping HDR video.

</details>

#### [KIO](https://github.com/GotoFinal/kio)

<details>
<summary>A New Folder button in open dialogs, and no freezes with tens of thousands of files selected or on the clipboard.</summary>

- New Folder button in open dialogs, and Dolphin-like side padding in the file dialog's detail view.
- What can be done with a selection is checked per folder, not per file.
- The clipboard is read once and searched quickly when files are moved, renamed or deleted.
- File types for context menus are only looked up when a menu needs them.

</details>

#### [Dolphin](https://github.com/GotoFinal/dolphin)

<details>
<summary>Selecting, right-clicking and copying tens of thousands of files no longer freezes Dolphin.</summary>

- The selected items and what can be done with them are cached.
- No disk checks of every item just for the "N selected files" text.
- Service menus get the selection only when one of them is about to run.
- No selection change is announced when the selection didn't change.
- A hidden selection mode bar isn't updated.
- Cut files on the clipboard are only parsed again when they changed.
- Huge selections aren't exported to the documents portal.
- The `.hidden` file is read once, not once per item.

</details>

#### [Ark](https://github.com/GotoFinal/ark)

<details>
<summary>The Extract and Compress menu entries no longer open or check every selected file.</summary>

- "Extract" in the context menu uses the file types the file manager already has, instead of opening every file.
- "Compress" names the archive without looking up every file's type.

</details>

#### [Koko](https://github.com/GotoFinal/koko)

<details>
<summary>KDE's photo viewer, made into something closer to the Windows Photos app.</summary>

Gallery:
- A Gallery of all media sorted by date taken.
- Several gallery folders.
- Dates taken from file names (screenshots, game captures, VRChat pictures) when there's no Exif date.

Viewer:
- HDR images shown in HDR.
- Tone mapped thumbnails of HDR images.
- Opens OpenEXR images.
- Copy puts the image itself on the clipboard, not only its file.
- The mouse Back button goes back to the gallery.
- Finer zoom steps.

Editor:
- Opens fitted to the window, finer zoom steps, wheel zooms without Ctrl.
- Crop starts from the whole image.
- Straighten by any angle.
- Exposure, saturation, warmth, tint, highlights, shadows and vignette.
- Filters with live previews, including Auto Enhance.
- Tool options and colour adjustments fit small windows.
- Keep the metadata between edits.

Fixes:
- The zoom box shows the right zoom after undoing a crop.
- No binding loop warning when the editor opens.
- No errors when leaving the viewer.
- QML modules are loaded from Koko's own install prefix first.

</details>

#### [KQuickImageEditor](https://github.com/GotoFinal/kquickimageeditor)

<details>
<summary>The image editing library behind Koko's editor.</summary>

New features:
- Straightening by any angle.
- Automatic colour enhancement.
- Shadows, highlights and vignette.

Speed:
- Applying colours is about 50× faster.
- Drawing on large images is fast.
- Small previews share their scaled image.
- A new viewport's texture isn't made twice.

Fixes:
- 16-bit images had their colour channels mixed up.
- Gray and CMYK images are converted to sRGB, so colour adjustments work on them.
- Colour adjustments are applied in the order they were made.
- Undoing a colour adjustment works for any adjustment.
- Applying a desaturating adjustment sometimes did nothing.
- A tool's options are updated before its type change is announced.

</details>

## Eye and face tracking

- **LegendEye**, my Linux "port" of [LegendEye](https://github.com/Encapsulation/LegendEye) 5.2.0 (Bigscreen Beyond 2e eye tracking), not published due to licensing. With some custom training for both eye and face tracking models, as default babble face models are not too good. And some automatic toggles to not run the models if face tracking is not active via OSC. Thanks to LegendEye it can do more eye expressions like wide eyes etc.  
Still exploring better ideas for face tracking that will not hallucinate faces I'm not doing or ignore them, open to ideas here... 

## Launching VR: `vr-run`

A Steam launch option wrapper (`vr-run %command%`) that brings up the whole stack before the game:

- Starts Envision's profile (Monado, WayVR, NemuriXR) if Monado isn't running and holds the game back until the service answers, so VRChat never starts against a missing runtime.
- Starts the eye/face tracking companions in the right order and closes them when the game exits.
- Puts the whole VR stack into a `vr.slice` with CPU and IO weight far above everything else, and while VR runs, fences other apps to the non-V-Cache CCD.
- VRChat settings: `PROTON_DISABLE_HIDRAW=1` (Proton exposed the headset, dongles and trackers as HID devices and Unity read every report: wineserver went from 25-31% of a core to 2%), `PROTON_USE_XALIA=0`, a fixed Unity job worker count, and DXVK's shader compile threads spread over all CPUs.
- A small root helper (`vr-tune`) for the session: transparent huge pages set to `always`, and deep CPU idle states off on the V-Cache CCD.

## CPU: Ryzen 9 7950X3D

- Every Steam game is kept on the V-Cache CCD by a user service; `vcache-ccd` and `freq-ccd` run anything else on either CCD, and `x3d-mode` switches the preferred CCD (udev rule for a `gamemode` group).
- While VR runs, Envision, Monado, WayVR and NemuriXR share the V-Cache CCD with the game; eye/face tracking runs on the other CCD, with everything else.
- irqbalance keeps interrupts off the V-Cache CCD.

## System configuration

- `nvidia-modeset conceal_vrr_caps=1`: the desktop monitor's VRR caused tearing in the headset.
- NVIDIA `RegistryDwords` raise the context switch timeout to 20 s and the watchdog to 25 s (from about 4 s and 7 s). A GPU stall of a few seconds used to end in Xid 109 and a lost device, which crashed VRChat; now the headset freezes briefly and the game keeps running.
- `monado-service` gets `CAP_SYS_NICE`
- udev rules: `io.cost` on NVMe disks so the VR session can get IO priority, and the `gamemode` group for the X3D preferred CCD switch.
- WayVR and NemuriXR log to the journal instead of Envision's plugin pipe

## Monitoring

- **vr-crashmon**: a passive recorder of GPU stalls, Xid errors, VRAM use and crashes of Monado, xrizer and the game, so there's something to read after a crash.
- **envision-memwatch**: snapshots Envision when its memory runs away.
- Monado's frame timing log (in my fork)

## Things I found that might help others

- **Periodic judder, about once a second:** Plasma System Monitor with a GPU column runs `nvidia-smi pmon`, which stalls the NVIDIA driver for long enough that Monado misses refreshes. Close it while in VR.
- **Black headset with `VK_ERROR_UNKNOWN` on every present after the HDR monitor was turned off:** NVIDIA drivers before 620.70.06 carried the monitor's HDR colorimetry over to the headset. Update the driver, or switch the monitor to SDR before turning it off.
- **Beyond flashing inverted colours** after Monado was frozen for 30 s: the headset's display controller gets stuck; restarting Monado doesn't help, power cycling the headset does.
- **Desktop freezes of 1-3 s:** a launcher that sets its own `XDG_CONFIG_HOME` but shares `~/.cache` makes KDE apps rebuild the KSycoca cache back and forth forever, and KWin's global shortcuts wait for it on the compositor thread. Isolate `XDG_CACHE_HOME` too.
- **Tracker battery not shown for minutes after Monado starts:** the Lighthouse driver doesn't report battery while a tracker is full.

## Where the code is

| Component | Repository | Branch |
|---|---|---|
| Monado | [GotoFinal/monado](https://github.com/GotoFinal/monado) | `main` |
| openhouse | [GotoFinal/openhouse](https://github.com/GotoFinal/openhouse) | `master` |
| WayVR | [GotoFinal/wayvr](https://github.com/GotoFinal/wayvr) | `main` |
| Wine (proton-rtsp) | [GotoFinal/wine](https://github.com/GotoFinal/wine) | `rtsp-11.0-20260609-4` |
| KWin | [GotoFinal/kwin](https://github.com/GotoFinal/kwin) | `master` |
| KIO | [GotoFinal/kio](https://github.com/GotoFinal/kio) | `master` |
| Dolphin | [GotoFinal/dolphin](https://github.com/GotoFinal/dolphin) | `master` |
| Ark | [GotoFinal/ark](https://github.com/GotoFinal/ark) | `master` |
| Koko | [GotoFinal/koko](https://github.com/GotoFinal/koko) | `master` |
| KQuickImageEditor | [GotoFinal/kquickimageeditor](https://github.com/GotoFinal/kquickimageeditor) | `master` |
| xrizer | [GotoFinal/xrizer](https://github.com/GotoFinal/xrizer) | `main` |
| NemuriXR | [GotoFinal/NemuriXR](https://github.com/GotoFinal/NemuriXR) | `main` |
| LegendEye Linux port | not published | |
