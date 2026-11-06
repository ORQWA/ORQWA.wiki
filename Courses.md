# Courses

Open **Courses** to choose a route or import your own. A prepared 3D course works offline.
For rides along a real video, see [Video courses](https://github.com/ORQWA/ORQWA/wiki/Video-courses).

## The sample course

**Twann – Chasseral** comes with ORQWA: 20.4 km with 1,190 m of climbing in the Swiss Jura.
Open its card and press **Ride** to try it without importing anything.

## Import a course

1. Connect to the internet, then press **Import** on **Courses**.
2. Choose a GPX route, or a `.oqc` course file someone sent you.
3. Name the course and wait for preparation to finish.

A long course can take several minutes. **Cancel** stops preparation; importing the same
course again resumes it. A `.oqc` already contains the data needed to ride offline.

## Find a course

Use the controls beside **Your courses**:

- **Search** by name or country.
- **Filters** narrows the list by progress, type, terrain, length or country. Choose
  **Progress → In progress** to show only courses with a saved position for your rider.
  Select a filter to turn it on or off. Its chip below the toolbar removes it too;
  **Clear filters** shows all courses again without deleting your saved positions.
- **Sort** orders courses by name, length, climbing, estimated time, date added or last
  ridden. The arrow reverses the order.
- **Group** puts similar courses together.

![Filtering the course library](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/courses-filters.png)

Each card shows a map, distance, climbing and estimated riding time. Open it to see the
route and climbs, then choose your camera, difficulty, season, weather and time of day.
Press **Ride** when the course is ready.

Under **Race against**, choose your best ride, a pacer or a recorded activity. See
[Ghosts and pacers](https://github.com/ORQWA/ORQWA/wiki/Ghosts-and-pacers) for the choices.

The pencil beside the course name renames it or adds a video. The bin deletes the course;
your recorded rides are kept.

## Continue another day

You can ride a solo 3D or video course in several sessions:

1. During the ride, open **Settings** and press **Finish & save** before the finish.
2. In **Remember where you stopped?**, choose **Save point**. The question opens over the
   paused course, before your ride summary. **Not now** or closing keeps any earlier point.
3. Next time, open the course marked **In progress** and press **Continue ride**.

Use **Filters → Progress → In progress** to find your saved courses. This works for 3D and
video courses and combines with search and the other filters.

The course page shows your saved distance, the distance remaining and your position on the
elevation profile. **From start** begins at the start without removing your saved point.
**Reset progress** removes the point and its badge; your activities and FIT files are kept.

![Continuing a course](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/continuation/course-detail-en.png)

Each session starts stationary with its own time, distance and training figures and saves a
separate activity. Video playback and a chosen ghost begin at the saved course position.
A continued ride cannot set a whole-course speed record or time a climb started before your
entry; later climbs ridden in full and your power efforts still count.

Saving the course finish removes its point. Pausing or stopping pedalling does not save one;
simulated rides, workouts, group rides and discarded activities do not create one. Points
belong to your rider, and a changed route may require starting again.

## Share a course

Send the course's `.oqc` file by email, cloud storage or USB. The recipient opens it with
**Courses → Import**. For a video course, send the video too and keep both files together.

Find the files in your data folder's `courses` folder:

| System | Course folder |
|---|---|
| macOS | `~/Library/Application Support/ORQWA/courses` |
| Windows | `%APPDATA%\ORQWA\courses` |
| Linux | `~/.local/share/orqwa/courses` |
| Android | `Android/media/org.orqwa.bike/ORQWA/courses` |

If you downloaded [map detail](https://github.com/ORQWA/ORQWA/wiki/Settings#map-detail),
open the course before sending it to include that detail. Use the same ORQWA version on
both devices. Keep the course's map and terrain credits when sharing.

To keep your own devices up to date, see
[Syncing between devices](https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices).
