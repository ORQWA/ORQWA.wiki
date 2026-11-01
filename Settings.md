# Settings

The cog at the top right of the start page opens the settings: **Graphics** for how ORQWA
looks on this computer, **Courses** for keeping them ready to ride, **Sound** for ORQWA's own
sounds, and **About** for which ORQWA you have and its licences. Changes apply as you make them; **Done** closes the settings.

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

To have ORQWA choose for this computer, select **Benchmark graphics**. Keep its window in
front while it tests the presets; it takes about 30 seconds and works offline, without a
trainer or a course. Watch the **live fps** beside the preset under test to see its
performance. It selects the highest preset that meets its smooth **60 fps** target, sets
every detail to **Auto**, and saves the result for the next ride on this computer.
When it finishes, the settings show the chosen preset, measured **fps** and tested pixel
resolution. A cancelled test shows no new score and keeps your previous settings.
**Cancel** or **Escape** keeps your previous settings. Switching to another app or resizing
the main window also cancels the test.

Run it at the window size and power mode you use for riding, and again after changing your
display. Some courses can be more demanding than the test. If riding is still slow or jerky,
choose a lower preset and leave details on **Auto**. If even Low tests below 60 fps, try a
smaller window and run it again.

![The benchmark with live fps](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/graphics-benchmark/preview.jpg)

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

Changes apply from the next ride. **Tree density** and **View distance** can be lowered
independently for better performance. The default frame rate limit is **60 fps**;
V-Sync can limit it further to the screen's refresh rate.

Toggle **Full screen** here, with **F11** / **Alt + Enter**, or with the full-screen icon beside
**Overlay** in the ride's control bar; **Esc** leaves full screen. Graphics and full-screen
settings are remembered for this computer.
To make text and buttons larger, change your system's display scaling.

![The settings: graphics](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-graphics.png)

## Courses

Enable **Keep courses ready to ride** to save prepared worlds on this computer and start
repeat rides faster. It is off by default and uses about **1 GB per 100 km** of course;
the tab shows total disk usage.

Under **Kept worlds**, the tab lists each saved world by course name with its size. To free
disk space without deleting the course, select the bin beside a world. The course stays in
your library, and its next ride waits while the world is rebuilt and saved again.

When **Regenerate world** appears on a course page, use it to rebuild the saved world with
the current version of ORQWA. You can keep riding the saved version until then.
Incompatible saved worlds rebuild automatically.

Deleting a course removes its saved world. Turning this setting off removes all saved worlds;
course files and recorded rides are kept.

### Map detail

The maps ORQWA downloads for a course only tell paved from unpaved roads, so cobbled streets
look like asphalt. To get the real road surfaces of the places you ride:

1. Enable **Download map detail**. It is off by default.
2. Select **Add a region…**, choose a country (or, for a large country, one of its parts),
   check its size and select **Download**. A country takes from half a gigabyte to five; a
   smaller part downloads faster.
3. Wait until the region shows a date under **Regions**. ORQWA downloads it and then reads
   it, which takes from seconds to a few minutes.
4. Open or import a course in that region. A course already in your library takes the
   region's detail the next time you open it, and its saved world is rebuilt on that ride;
   there is nothing to delete or import again.

After downloading a region, open a course to save its map detail in the `.tqc` file. The
`.tqc` includes that detail, so share or sync it to ride on another device without downloading
the Geofabrik region again. After you download a newer version of a region, courses take it
the same way the next time you open them.

Beside each region, the download button fetches a newer version (or says it is up to date)
and the bin deletes it. The stop button beside a download's progress pauses it; adding the
region again goes on where it stopped. Turning **Download map detail** off asks first, then
deletes all regions.

![The settings: courses](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-courses.png)

## Sound

**Play a chime with the ride's moments** plays two short bell notes whenever a card tells of a
[moment of the ride](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#moments), also in
the overlay. It is on by default and applies to every rider on this installation; **Play the
chime** lets you hear it. The rider's [voice](https://github.com/ORQWA/ORQWA/wiki/Riders#profile)
set to off also silences it. Wind, bicycle and video sound are chosen for each ride in its
options.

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
  If **Advanced Protection** or an administrator blocks installation, see
  [Android installation](https://github.com/ORQWA/ORQWA/wiki/Getting-started#on-an-android-tablet).
- **On macOS and Linux**, **Open the release page** shows the new version to download.
- **What's new** opens the release notes; **Later** asks again the next time ORQWA starts.

**Look for updates when ORQWA starts** turns this off for this computer; **Check for updates**
looks right away.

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
