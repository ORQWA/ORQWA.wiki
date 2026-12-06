# Settings

Press the cog at the top right of the start page to open **Settings**. Changes are saved as
you make them; **Done** closes the window.

For your weight, zones, language and ride figures, use
[Rider settings](https://github.com/ORQWA/ORQWA/wiki/Riders). During a ride, the control bar's
cog opens [ride settings](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#during-a-ride).

## Graphics and full screen

Choose **Benchmark graphics** to find a suitable quality level for this computer. Keep ORQWA
in front while it runs, for about 30 seconds. It works offline without a trainer or course.
The result applies from your next ride.

Run the test at the window size and power mode you normally use. **Cancel**, **Esc**, switching
apps or resizing the window cancels the test and keeps your previous settings.

![Testing graphics performance](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/graphics-benchmark/preview.jpg)

You can also choose **Quality** yourself. Every level draws the 3D world at fewer pixels than
your window and sharpens it up, as games do, so a large or high-resolution window costs less
than it used to:

| Quality | Made for | What it draws |
|---|---|---|
| **Low** | Tablets and laptops with integrated graphics | Half the window's pixels, short shadows, trees to 500 m, no grass |
| **Medium** | Everyday laptops | Three quarters of the pixels, shadows to 180 m, trees to 900 m, some grass |
| **High** | Computers with a graphics card | Three quarters of the pixels, sharpened over time, shadows to 300 m, reflections on water, trees to 1.6 km |
| **Ultra** | Powerful graphics cards | Two thirds of the pixels, sharpened over time, soft shadows to 600 m, every tree to 2.5 km, close building detail |

Far trees are drawn as flat cards and the farthest forests as a canopy on the ground; you see
the switch only if you look for it. If riding is slow or jerky, choose a lower level and leave
the details on **Auto**. If Low is still slow, lower **Render scale** or try a smaller window.

### Graphics details

Leave details on **Auto** to follow the quality preset. Use **All details as the preset** to
reset any adjustments. Changes apply from the next ride.

| Setting | What it changes |
|---|---|
| Shadows | Their sharpness and distance, or **Off** for the smoothest ride on tablets and laptops |
| Ambient occlusion | Soft shading in corners |
| Reflections on water | Reflections of the surrounding land |
| Bloom | Glow around bright light |
| View distance | How far you can see scenery |
| Tree density | How many trees are shown |
| Grass | How far grass is shown |
| Anti-aliasing | Smoothness of edges; High and Ultra smooth them over time already |
| Render scale | How many of the window's pixels the 3D is drawn at; lower it for better performance at a softer picture, 33 % and 40 % help most on 4K displays |
| Frame rate limit | Maximum frames per second; Auto is your display's refresh rate |
| V-Sync | Prevents visible splits in the picture as it moves |

Use **Full screen**, **F11** / **Alt + Enter**, or the full-screen icon in the ride controls
to fill the display. **Esc** returns to a window. Graphics and full-screen choices stay with
this computer. To make text and buttons larger, change your system's display scaling.

Turn on **Show frame rate and memory in rides** to see how smoothly riding runs. During a ride,
a small box in the bottom-right corner shows the frames per second, a graph of recent frames,
and how much memory ORQWA and the graphics card use. Yellow and red bars are frames that took
too long. If you see many of them, choose a lower **Quality**. The limit is your display's
refresh rate (or the limit you set), so a faster level shows as a higher frame rate.

![Graphics settings](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-graphics.png)

## Courses

Enable **Keep courses ready to ride** to make repeat rides start faster. It uses about
**1 GB per 100 km** on this computer; the tab shows the total space used. A course's world
is saved once all of it is built, which goes on while you ride it the first time. If you
leave that ride early, building goes on while ORQWA stays open, and opening the course again
picks it up. Riding another course stops it; riding this course again while ORQWA is still
open carries on from where it stopped.

- Under **Kept worlds**, press a course's bin to free its space. The course stays in your
  library, but its next ride takes longer to prepare.
- When **Regenerate world** appears on a course page, press it to update that saved world.
  You can keep riding the saved version until you choose to update it.
- Turning **Keep courses ready to ride** off removes saved worlds. Course files and rides
  are kept.

### Map detail

Map detail adds what map tiles leave out: cobbled and unpaved roads, which way traffic goes
round roundabouts, what buildings are, such as garages, barns, carports and churches, and
the shapes and colours of their roofs and walls where the map has them.

To download extra detail for the places you ride:

1. Enable **Download map detail**.
2. Press **Add a region…** and choose a country or part of one. Check the download size,
   then press **Download**.
3. Wait until the region shows a date under **Regions**.
4. Open or import a course in that region to apply the detail.

Downloads can use several gigabytes. The stop button pauses a download; adding the region
again resumes it. Beside a region, the download button checks for an update and the bin
deletes it. Turning **Download map detail** off deletes all downloaded regions after confirmation.

Before sharing or syncing a course, open it once to include the downloaded detail in its
`.oqc` file. The other device can then ride it offline.

When an ORQWA update adds to map detail, ORQWA prepares your downloaded regions again in the
background after starting. A region's detail is used again once it shows a date. Courses
you prepared earlier get the added detail the next time you open them.

![Course settings](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/settings-courses.png)

## Sound

**Play a chime with the ride's moments** switches milestone sounds on or off for this device.
**Play the chime** previews the sound. Setting your rider's **Voice** to **Off** also silences it.

**Wind sound** and **Bicycle sound** set the volumes every ride starts with. Set both to 0 if you
never want these sounds. To change them for one ride, use the course options or
**Settings → Ride** during the ride; the next ride starts from these defaults again. The video's
sound stays in the course options.

## About

Find your ORQWA version and licences under **About**. When reporting a problem, press **Copy**
and paste the version details into your [bug report](https://github.com/ORQWA/ORQWA/issues).

### Updates

ORQWA checks for updates when it starts and tells you outside a ride.

| Device | How to update |
|---|---|
| Windows | Choose **Update now** and allow the installer to make changes. ORQWA restarts afterwards |
| Android | Choose **Update now**, allow installation if asked, then open ORQWA again |
| Linux | Choose **Update now**. ORQWA replaces its folder with the new version and restarts |
| macOS | Choose **Open the release page**, download the new version and replace your copy |

Updates keep your rides and settings. If Android blocks installation, see
[Android setup](https://github.com/ORQWA/ORQWA/wiki/Getting-started#on-an-android-tablet).

On Linux, the update replaces the whole folder you extracted ORQWA into. Don't keep files of
your own in that folder: they are removed with the old version. If ORQWA only offers the
release page, its folder cannot be changed: move the folder somewhere you can write to, such
as your home folder, or download the new version from the release page. Versions released
before Linux updates existed open the release page: download the next version once by hand.

**What's new** opens release notes. **Later** postpones the reminder until the next start.
Turn off **Look for updates when ORQWA starts** to disable automatic checks on this computer,
or press **Check for updates** to check now.
