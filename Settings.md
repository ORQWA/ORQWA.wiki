# Settings

The cog at the top right of the start page opens the settings: **Graphics** for how ORQWA
looks on this computer, **Courses** for keeping them ready to ride, and **About** for which
ORQWA you have and its licences. Changes apply as you make them; **Done** closes the settings.

Riders, zones, language and the HUD are each rider's own, in [Rider settings](https://github.com/ORQWA/ORQWA/wiki/Riders);
during a ride, the ride bar's cog opens the [ride settings](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#during-a-ride).

## Graphics and full screen

**Quality** sets the detail for this computer, from the next ride on — the presets and the
details both:

| Preset | For |
|---|---|
| Low | weaker computers |
| Medium | a balance of visual quality and performance |
| High | stronger GPUs |
| Ultra | fast GPUs |

### Trees and forests

Tree density and distance rise with the preset. **Low** draws fewer trees nearby to keep
riding smooth; **Ultra** keeps dense woods visible farther away. Medium and High sit between
them:

| Preset | Share of trees drawn | Tree distance |
|---|---|---|
| Low | about 1 in 8 | 600 m |
| Medium | about 1 in 4 | 1,200 m |
| High | about 1 in 2 | 2,200 m |
| Ultra | all | 3,240 m |

Changing quality applies from the next ride, including on a course already open or with a
kept world. It needs no regeneration. **Tree density** below sets the amount of trees apart
from the preset: **Auto** follows it, or choose **Low**, **Medium**, **High** or **Ultra**
using the shares above. **View distance** controls their distance independently. For example,
keep Ultra graphics and choose Low tree density to try fewer trees with the same effects.
**All details as the preset** returns Tree density to Auto.

Tree detail also adjusts automatically with distance and the size of the tree on screen.
Nearby trees retain their full detail; farther trees and their shadows use simpler forms
while keeping the forest's chosen population. This works on kept worlds without regeneration
and needs no extra setting.

![Dense woodland with automatic distant tree detail](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/views/forest-lod-drone.jpg)

For best performance on a weaker computer,
choose Low and leave details on Auto.

| Low | Ultra |
|---|---|
| ![Fewer nearby trees on Low](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/views/forest-low.jpg) | ![Dense woodland on Ultra](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/views/forest-ultra.jpg) |

### Graphics details

**Details** below set single things apart from the preset. Each starts at **Auto**, as the
preset has it; **All details as the preset** sets them all back:

| Detail | Choices |
|---|---|
| Shadows | Low, Medium, High, Ultra: how far and how sharp |
| Ambient occlusion | Off, On: soft shade in corners and creases |
| Reflections on water | Off, On: water mirrors the land, not only the sky |
| Bloom | Off, On: a soft glow round bright light |
| View distance | Low, Medium, High, Ultra: also how far trees are drawn |
| Tree density | Low, Medium, High, Ultra: how many trees, independently of distance |
| Grass | Off, Near, Medium, Far |
| Anti-aliasing | Off, FXAA, MSAA 2×, MSAA 4×: smoother edges |
| Render scale | 50–100 %: below 100 % draws the world smaller and scales it up, for speed |
| Frame rate limit | Auto: 60 fps at every preset; Unlimited, 30–144 fps |
| V-Sync | Off, On: no tearing, at most the screen's refresh rate |

ORQWA caps rendering at **60 fps by default**, including on high-refresh displays, to reduce
power use. A frame rate limit you choose takes precedence; **Unlimited** removes the cap.
V-Sync may limit the rate further to the screen's refresh rate. Graphics changes apply from
the next ride.

If a ride stays well below 60 fps, ORQWA suggests a lower preset. **Full screen** (or **F11**
on any page) is remembered for next time. All of these stay with this computer, even when your riders
and rides [follow you to another one](https://github.com/ORQWA/ORQWA/wiki/Riders#where-the-data-lives).

Text and buttons are as large as your system draws its own on that screen: set by the display
scaling on Windows and the resolution (Larger Text … More Space) on macOS; on Linux under X11,
which has no such setting, ORQWA picks a size from the screen. Resizing the window does not
make them larger or smaller: a smaller window rearranges the pages to fit, down to 1024 × 640,
and a larger one or full screen shows more. Only the
[overlay](https://github.com/ORQWA/ORQWA/wiki/Overlay) grows and shrinks with its
window.

![The settings: graphics](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-graphics.png)

## Courses

Before a ride, ORQWA builds the course's 3D world from its file: a few seconds for a short
climb, half a minute or more for a long course. **Keep courses ready to ride** keeps each
course's world on this computer once built, when you first ride the course or prepare it from a
GPX file. Pressing **Ride** on it again then starts within a second or two.

A kept world takes about 10 MB per kilometre of route, around 1 GB for a 100 km course, so this
is off until you turn it on; the tab tells how much room the kept worlds take. They stay in
ORQWA's cache folder, never in the course file, which stays as small to share, nor with your
riders and rides in a synced folder. Turned on with a course open, that course is kept at
once.

Kept worlds stay when you update ORQWA. If an update changes how worlds look, a course with a
kept world shows **Regenerate world** on its page: it builds the world with the new version and
keeps it in place of the old one. Until you press it, the course rides at once in the world
kept before. Now and then an update cannot use the kept worlds at all; then each course is
built again on its next ride and kept as before.

A kept world goes when you delete its course, also on another computer sharing your courses,
and they all go when you turn this off.

![The settings: courses](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-courses.png)

## About

**About** shows ORQWA's version and the commit it is built from. **Copy** puts both on the
clipboard, with Godot's version and your system's, ready for a
[bug report](https://github.com/ORQWA/ORQWA/issues).

### Updates

ORQWA looks for a newer version each time it starts, never during a ride. If there is one, it
tells you on the start page, or once your ride is over:

- **On Windows**, **Update now** downloads the installer, closes ORQWA, installs the new
  version and starts it again. Windows asks for permission, as ORQWA is installed for all users.
  Your rides and settings stay as they are.
- **On Android**, **Update now** downloads the new version and installs it over ORQWA, which
  Android then closes; open ORQWA again. The first time, Android asks you to allow ORQWA to
  **install unknown apps**: allow it and go back. Android may also ask you to confirm the
  update. Your rides and settings stay as they are.
  With Android's **Advanced Protection** on, or on a tablet an administrator manages, no app may
  install apps and there is no exception for one: ORQWA says so instead of downloading. To let it
  update itself, turn Advanced Protection off in Android's settings, then **Check for updates**
  again; you can turn it back on afterwards. It is under **Security & privacy**; on the Tab S7
  (LineageOS, in German) the switch is **Datenschutz & Sicherheit → Erweiterte Sicherheit →
  Geräteschutz**.
  With it on, only `adb` installs ORQWA (`adb install -r ORQWA-android-arm64.apk`).
- **On macOS and Linux**, **Open the release page** shows the new version to download.
- **What's new** opens the release notes; **Later** asks again the next time ORQWA starts.

**Look for updates when ORQWA starts** turns this off for this computer; **Check for updates**
looks right away. Builds started from the Godot editor never look on their own.

ORQWA is free software under the GNU General Public License, version 3, with its source code
on [GitHub](https://github.com/ORQWA/ORQWA). The list below shows the licence of
each part of the app with its full text:

| Part | What it covers |
|---|---|
| ORQWA | ORQWA itself (GPL-3.0) |
| Godot Engine | The engine the app runs on, and the libraries it includes |
| FFmpeg | The libraries that read [course videos](https://github.com/ORQWA/ORQWA/wiki/Video-courses) (LGPL 2.1 or later) |
| Rust libraries | Every library built into ORQWA's core, under its licence |
| Models and data | The riders' bodies, the map and terrain data, country codes |

![The settings: about](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-about.png)
