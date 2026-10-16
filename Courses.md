# Courses

A course is a GPX route prepared once into a single `.tqc` file with its terrain and map data.
After that it rides **fully offline**, on any computer.

## Import a course

1. On the **Courses** tab, press **Import**, ideally online
   ([why](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Getting-started#when-torqa-needs-the-internet)).
2. Choose a GPX file, or a `.tqc` file someone sent you.
3. Name the course. Torqa downloads terrain and map data and adds it to your library.

Torqa snaps the track onto the real roads (OpenStreetMap) and takes heights from a terrain
model, so GPS noise and shortcuts through tunnels disappear. **Cancel** stops a slow import;
importing again later resumes where it stopped.

For videos, see [Video courses](https://github.com/Torqa-Indoor-Cycling/Torqa/wiki/Video-courses).

## Find a course

The bar above the cards helps in a large library:

- **Search** by course name or country.
- **Sort** by name, length, climbing, estimated time, date added or last ridden. The arrow
  reverses the order.
- **Group** by type, terrain, length or country.
- **Filter chips** for type (3D or video), terrain, length and country. **Clear filters** resets
  them.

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
| macOS | `~/Library/Application Support/Torqa/courses` |
| Windows | `%APPDATA%\Torqa\courses` |
| Linux | `~/.local/share/torqa/courses` |

Keep a video course and its video file together in the same folder.

Courses carry their map credits (© OpenFreeMap © OpenMapTiles, data © OpenStreetMap
contributors; terrain by Mapterhorn and AWS Terrain Tiles); keep them when sharing. A course
saved by a newer Torqa may not open in an older one.
