# Settings

The cog at the top right of the start page opens the settings: **Graphics** for how Torqa
looks on this computer, and **About** for which Torqa you have and its licences. Changes apply
as you make them; **Done** closes the settings.

Riders, zones, language and the HUD are each rider's own, in [Rider settings](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Riders);
during a ride, the ride bar's cog opens the [ride settings](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Devices-and-riding#during-a-ride).

## Graphics and full screen

**Quality** sets the detail for this computer, from the next ride on:

| Preset | For |
|---|---|
| Low | weaker computers |
| Medium | a balance of visual quality and performance |
| High | stronger GPUs |
| Ultra | fast GPUs |

If a ride stays well below 60 fps, Torqa suggests a lower preset. **Full screen** (or **F11**
on any page) is remembered for next time. Both stay with this computer, even when your riders
and rides [follow you to another one](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Riders#where-the-data-lives).

Text and buttons are as large as your system draws its own on that screen: set by the display
scaling on Windows and the resolution (Larger Text … More Space) on macOS; on Linux under X11,
which has no such setting, Torqa picks a size from the screen. Resizing the window does not
make them larger or smaller: a smaller window rearranges the pages to fit, down to 1024 × 640,
and a larger one or full screen shows more. Only the
[overlay](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Overlay) grows and shrinks with its
window.

![The settings: graphics](https://raw.githubusercontent.com/Torqa-Indoor-Cycling/Torqa/main/docs/images/app/settings-graphics.png)

## About

**About** shows Torqa's version and the commit it is built from. **Copy** puts both on the
clipboard, with Godot's version and your system's, ready for a
[bug report](https://github.com/Torqa-Indoor-Cycling/Torqa/issues).

Torqa is free software under the GNU General Public License, version 3, with its source code
on [GitHub](https://github.com/Torqa-Indoor-Cycling/Torqa). The list below shows the licence of
each part of the app with its full text:

| Part | What it covers |
|---|---|
| Torqa | Torqa itself (GPL-3.0) |
| Godot Engine | The engine the app runs on, and the libraries it includes |
| FFmpeg | The libraries that read [course videos](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Video-courses) (LGPL 2.1 or later) |
| Rust libraries | Every library built into Torqa's core, under its licence |
| Models and data | The riders' bodies, the map and terrain data, country codes |

![The settings: about](https://raw.githubusercontent.com/Torqa-Indoor-Cycling/Torqa/main/docs/images/app/settings-about.png)
