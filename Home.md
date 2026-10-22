<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/brand/orqwa-lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/brand/orqwa-lockup-light.svg" alt="ORQWA" width="220">
  </picture>
</p>

<p align="center"><strong>Make waves with watts, not payments</strong><br>
Open-source · Free · <a href="https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet">Offline-first</a> · Indoor cycling</p>

Welcome to **ORQWA**, a free, open-source indoor cycling app. Bring your bike and smart trainer,
pick a GPX route or ride video, and ride at your own pace. Your rides stay on your computer,
and prepared courses work offline.

This wiki helps you get set up, find your first course and make the most of your training.

<p align="center">
  <img src="https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/ride-lake.jpg" alt="Riding along the Bielersee in ORQWA's 3D world">
</p>

## Your first ride

1. **[Download ORQWA](https://github.com/ORQWA/ORQWA/releases)** for macOS, Windows, Linux or Android, then follow the [installation guide](https://github.com/ORQWA/ORQWA/wiki/Getting-started#install).
2. **[Connect your trainer](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#devices)** under *Devices*.
3. **[Set up your rider](https://github.com/ORQWA/ORQWA/wiki/Riders)**: weight, FTP, maximum heart rate.
4. **[Ride the sample course](https://github.com/ORQWA/ORQWA/wiki/Courses#the-sample-course)**, or [import a GPX route](https://github.com/ORQWA/ORQWA/wiki/Courses#import-a-course) or a [ride video](https://github.com/ORQWA/ORQWA/wiki/Video-courses), then press **Ride**.

## Why ORQWA?

<p align="center">
  <img src="https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/cycling-orca.png" alt="A sweaty orca cycling above an alpine lake, with the caption ORQWARD" width="420">
</p>

We know it sounds a little **orqward**. We originally called it **Torqa**, but we later found that that name was already taken by another cycling app. So we made it our own: **orca + torque + watt = ORQWA.**

## Guides

<table>
  <tr>
    <th width="33%">🚴 Ride</th>
    <th width="33%">💪 Train</th>
    <th width="33%">📈 After the ride</th>
  </tr>
  <tr valign="top">
    <td>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Getting-started">Getting started</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Courses">Courses</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Video-courses">Video courses</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding">Devices and riding</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#remote">Remote for phone or tablet</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Ghosts-and-pacers">Ghosts and pacers</a>
    </td>
    <td>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Workouts">Workouts and FTP tests</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Riders">Riders and zones</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Ride-HUD">Ride HUD</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Overlay">Overlay</a>
    </td>
    <td>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Ride-history#quick-summary">Finish summary</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Ride-history">Ride history</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Analysis">Analysis</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Uploading-rides">Uploading rides</a><br>
      <a href="https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices">Syncing between devices</a>
    </td>
  </tr>
</table>

Graphics, full screen, keeping courses ready to ride, ORQWA's version and its licences are in
the [settings](https://github.com/ORQWA/ORQWA/wiki/Settings), behind the cog at the top right.
Rendering is capped at [60 fps by default](https://github.com/ORQWA/ORQWA/wiki/Settings#graphics-and-full-screen)
to reduce power use; the graphics settings offer other limits and Unlimited.
Read about the [3D world, forests and ferns](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#the-3d-world).
Tune [tree density and distance separately in Graphics](https://github.com/ORQWA/ORQWA/wiki/Settings#trees-and-forests)
for this computer; distant trees automatically use simpler detail to reduce rendering cost.
See the [natural rocks and cliffs](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#rocks-and-cliffs)
from the road and overview camera.
Explore the [city ground, rounded sidewalks and curbs, benches and building surroundings](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#cities-and-streets).
Control your [music during a ride](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#music)
with **M**, **.** and **,**, and check the player setup for your system.
Adjust [wind and bicycle sound](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#wind-and-bicycle-sound)
before or during a 3D ride: gusting wind follows your speed, the chain your pedaling, and the
freewheel your coasting. Virtual shifts include the lever action and the chain transferring
and settling, following your pedaling.
Browse the [screenshot gallery](https://github.com/ORQWA/ORQWA/blob/main/docs/screenshots.md)
for current app screens, workouts, cities, woodland and mountain routes.

For testers: the [command-line tool](https://github.com/ORQWA/ORQWA/wiki/Command-line-tool) rides a trainer without the app.

Choose your [language and inspect error details](https://github.com/ORQWA/ORQWA/wiki/Riders#language-and-error-details)
in ORQWA; technical details remain available after notifications disappear.

[Project overview](https://github.com/ORQWA/ORQWA/blob/main/README.md) · [Development](https://github.com/ORQWA/ORQWA/blob/main/docs/development.md) · [Translating](https://github.com/ORQWA/ORQWA/blob/main/docs/translating.md)
