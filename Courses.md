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

## World files

A world file (`.oqx`) is a complete 3D world built for ORQWA, with one or more routes through
it. It looks exactly as it was made and needs no internet once it is ready to ride. ORQWA opens
only world files from ORQWA's makers; it refuses any other or changed file.

1. Press **Import** on **Courses** and choose the `.oqx` file.
2. Open the card marked **World** and select a route. The card shows the combined figures
   for all routes. The route list shows the distance, ascent and estimated time of each ride.
3. Press **Ride** on the route page. Use its back arrow to choose a different route in the world.

![Choose a route from a world](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/worlds/route-list-en.png)

A world brings its own light, so **Time of day**, **Weather** and **Season** are not offered on
its routes. The course page shows the world's licence. Its routes keep the names their author
gave them. To ride one with friends, see [Group rides](https://github.com/ORQWA/ORQWA/wiki/Group-rides#ride-a-world-together).
Importing a newer version of the same world replaces the older one and keeps your recorded
rides. To remove the world and all its routes,
press the bin beside the world's name on its route list and confirm.

### A world in several pieces

A large world may come as several files ending in `.oqxpart`, for example
`five-passes.1of3.oqxpart`, `five-passes.2of3.oqxpart` and `five-passes.3of3.oqxpart`. Download
all of them.

1. Press **Import** on **Courses**.
2. Select all the pieces at once: hold **Ctrl** (**⌘** on a Mac) and click each one, or on
   Android press and hold the first, then tap the others.
3. ORQWA joins them into the world and checks it, then opens it as above.

If ORQWA says pieces are missing, import again and select all of them. If it says a piece does
not fit the others, download that piece again. You can delete the pieces once the world is
imported.

### Paid worlds

Some worlds are sold on ORQWA's shop. With the world you receive a licence key: 25 letters and
digits in groups of five. Free worlds open without one.

1. Import the world's `.oqx` file like any other world file. ORQWA asks for its licence key.
2. Paste or type the key and press **Unlock**. The key opens all the world's routes.
3. Choose a route and press **Ride**.

If you pressed **Later**, open the world: its page says **World locked** and asks for the key.

ORQWA checks the key without the internet and remembers it on this computer, also for newer
versions of the world. The world's page then shows a green **Licensed** pill beside **World**.
There is no activation and no limit on your own devices: import the file and
enter the key on each, or sync the world and the key with your other devices
([what to sync](https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices#what-to-sync)).

To use another key, click **Licensed** on the world's page: it shows the end of your current key.
Enter the new key and press **Unlock**; your current key stays until the new one opens the
world. If a key was withdrawn,
the world is locked again and asks for another key.

If ORQWA says the key is not one of this world's, check that you imported the world you bought
and copy the key again from your purchase. The world's licence, shown on its course page, is for
your own use: please don't share the file or the key. In a group ride, every rider needs a key
of their own.

## Find a course

Use the controls beside **Your courses**:

- **Search** by name or country.
- **Filters** narrows the list by progress, type, terrain, length or country. Choose
  **Type → World** to show world cards, or **3D** or **Video** for those courses.
  Choose **Progress → In progress** to show only courses with a saved position for your rider.
  Select a filter to turn it on or off. Its chip below the toolbar removes it too;
  **Clear filters** shows all courses again without deleting your saved positions.
- **Sort** orders courses by name, length, climbing, estimated time, date added or last
  ridden. The arrow reverses the order.
- **Group** puts similar courses together.

![Filtering the course library](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/courses-filters.png)

Each 3D or video course card shows a map, distance, climbing and estimated riding time. Open it to see the
route and climbs, then choose your camera, difficulty, season, weather and time of day.
Press **Ride** when the course is ready.

You can visit another tab and return to **Courses** to find the same course and ride options,
even while it is loading. To choose a different course, press the back arrow beside its name,
press Escape or Back on the remote, or click **Courses** again while that tab is already open.

Under **Race against**, choose your best ride, a pacer or a recorded activity. See
[Ghosts and pacers](https://github.com/ORQWA/ORQWA/wiki/Ghosts-and-pacers) for the choices.

The pencil beside a 3D or video course name renames it or adds a video. The bin deletes the
course and keeps your recorded rides.

## Segments

Mark a sprint, climb or any stretch you want to time. Segments belong to the selected rider
and course. You can create and ride them offline.

1. Open the course and wait for the route to load.
2. Under **Segments**, press **Add segment** and enter a name.
3. Set **From** and **To**, or drag across the elevation profile. You can also click the start
   and end in order. Drag either end to adjust it, or drag the middle to move the whole stretch.
4. Press **Save**. The segment appears in light blue on the elevation profile and map.

![Two segments on a course](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/course-segments.png)

To use a GPX track, press **From GPX…** and choose the file. The track must follow the course
in the riding direction. Check the name and endpoints ORQWA fills in, then press **Save**.

Each segment shows its length, where it starts and your best time. Use the pencil to rename
it or change its endpoints. Use the bin to remove it. Times from earlier rides stay in
[Ride history](https://github.com/ORQWA/ORQWA/wiki/Ride-history) after you move or remove a segment.

## Ride a course the other way

On a course's page, set **Direction** in the ride options to **Reverse** to ride it from its
finish to its start, or to **Forward** to ride it the way it was made. This works for imported
courses and world routes; video courses always ride along their video. The map, elevation
profile and climbing figures turn round with it, and the course keeps its name.

Each direction has its own climbing figures, best times, segments and saved place. The course
file doesn't change. When you open the course again later, its page shows it forward, unless it
is still the course you last had open in reverse. A course ridden the other way gets its 3D
world built for each ride, even if you keep worlds. To add a video to a course, choose
**Forward** first.

## Continue another day

Save your place in a solo 3D or video course and ride the rest another day:

1. Before the finish, open **Ride settings** with the gear button and choose **Finish & save**.
2. When asked **Continue another day?**, choose **Yes** to save your place.
3. Next time, open the course marked **In progress** and press **Continue ride**.

**No** or closing the question keeps any earlier saved place. Find saved courses with
**Filters → Progress → In progress**.

The map and elevation profile show where you'll pick up. **From start** keeps your saved
place; **Reset progress** removes it without deleting your activities.

![Continuing a course](https://raw.githubusercontent.com/ORQWA/ORQWA/80e2dbfa97f95545425319d6d1cf3ace9cbb33fe/docs/images/continuation/course-detail-en.png)

Each session is a separate activity, with your video and ghost starting at the same place.
Only climbs and routes ridden from their start count towards time records; power efforts
still count.

Your place stays saved until you finish the course or reset it. Pauses, group rides,
workouts and discarded or simulated rides leave it unchanged. If the route changes,
you may need to start again.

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
