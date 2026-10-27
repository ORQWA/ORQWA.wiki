# Courses

For a 3D course, the `.tqc` file contains all route, terrain and map data needed to ride
**fully offline** on any device. Share or sync this file; no further downloads are needed.

For a video course, copy its video file too.

## The sample course

Your library starts with one course, **Twann – Chasseral**: 20.4 km and 1,190 m of climbing
from Twann on Lake Biel up to the Chasseral in the Swiss Jura. It comes with ORQWA, ready to
ride offline, so you can try a ride before importing your own routes.

Rename or delete it on its course page.

## Import a course

1. On the **Courses** tab, press **Import**, ideally online
   ([why](https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet)).
2. Choose a GPX file, or a `.tqc` file someone sent you.
3. Name the course. ORQWA downloads terrain and map data and adds it to your library.

Preparation can take several minutes for a long course; the page shows progress.
**Cancel** stops an import. Importing again later resumes where it stopped.

For videos, see [Video courses](https://github.com/ORQWA/ORQWA/wiki/Video-courses).

Choose **Season** beside **Weather** and **Time of day** in a 3D course's ride options.
You can change it during the ride too; the selection is remembered on this computer.

For cameras, sound and ride controls, see
[Devices and riding](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#during-a-ride).

## Find a course

The row beside **Your courses** helps in a large library:

- **Search** by course name or country.
- **Filters** opens a panel of chips for type (3D or video), terrain, length and country;
  country chips appear once your courses span two or more. Chips of one kind add up,
  different kinds narrow down. The chips that are on are listed under the row, and the button
  is highlighted: click a listed chip to turn it off. **Clear filters** turns them all off.
  Click outside the panel to close it.
- **Sort** by name, length, climbing, estimated time, date added or last ridden. The arrow
  reverses the order.
- **Group** by type, terrain, length or country.

![The filters panel open with Mountainous on](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/courses-filters.png)

| Terrain | Climbing per km |
|---|---|
| Flat | under 5 m |
| Rolling | 5–10 m |
| Hilly | 10–20 m |
| Mountainous | 20 m and more |

Each card shows the route on a map, its length, climbing, estimated time at 75 % of your FTP
and the countries it passes (hover for their names).

## Share a course

Course files are ordinary files: send them by mail, cloud or USB stick. The recipient opens the
`.tqc` with **Import**. You can also copy files straight into the library folder:

| System | Library folder |
|---|---|
| macOS | `~/Library/Application Support/ORQWA/courses` |
| Windows | `%APPDATA%\ORQWA\courses` |
| Linux | `~/.local/share/orqwa/courses` |

When you open a course after downloading [map detail](https://github.com/ORQWA/ORQWA/wiki/Settings#map-detail),
the detail is saved in the `.tqc` file. Share or sync that prepared file: it already includes
the downloaded detail, so another device can ride offline without downloading the Geofabrik
region again. Send the `.tqc`, rather than just the original GPX, to include that detail.

Keep a video course and its video file together in the same folder.

To keep the library up to date on your own computers, see
[Syncing between devices](https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices).

Courses carry their map credits (© OpenFreeMap © OpenMapTiles, data © OpenStreetMap
contributors; terrain by Mapterhorn and AWS Terrain Tiles); keep them when sharing. A course
saved by a newer ORQWA may not open in an older one.
