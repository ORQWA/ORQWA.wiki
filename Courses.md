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
2. Each of its routes appears as its own course. Open one and press **Ride**.

A world brings its own light, so **Time of day**, **Weather** and **Season** are not offered on
its routes. The course page shows the world's licence. Its routes keep the names their author
gave them and cannot be chosen for group rides. Importing a newer version of the same world
replaces the older one; your activities on its routes are kept. Deleting one of its courses
deletes the whole world with all its routes.

### Paid worlds

A paid world is locked until you activate it with the licence key from your purchase. Until
then it shows in **Courses** with its picture, length and climbing, and its page asks for the
key.

1. Open one of its courses.
2. Enter the licence key and press **Activate**. This needs the internet once.
3. Ride. On this device, the world now opens offline for good, including newer versions of it.

One licence works on up to **5 devices**. Each computer, tablet or phone you activate on counts
as one; activating the same device again, such as after reinstalling ORQWA, does not count
again. The course page shows who the world is licensed to.

To use a licence on another device when all 5 are in use, open a paid world's page on a device
you no longer need and press **Release this device**. This releases the device from **all**
paid worlds on it: they lock there, and each of their licences has one device free again.
Releasing needs the internet, and a licence can release only a few devices a year, to move to
a new device rather than to share it; if one has reached that limit, ORQWA says so and the
device stays as it was. For a device you lost or wiped, release it from your account on the
shop where you bought the world.

You can sync world files with your other devices like any course. An activation stays on the
device it was made on: it is never synced, and it does not work when copied to another device.
Activate each device separately. A new computer set up from a backup of the old one counts as a
new device: activate the world there, and release the old computer if you no longer use it.

If activating fails:

- **This licence key does not unlock this world**: check the key, and that it is for this
  world.
- **This licence is active on all the devices it allows**: release a device you no longer use,
  then activate again.
- **Another computer uses this device's activation**: two computers share one device identity,
  which happens with cloned computers. Release the other one there, or from your shop account.
- **This device's id could not be read**: ORQWA could not read the identifier your operating
  system gives this computer, which activations are tied to. On Linux, check that
  `/etc/machine-id` exists. On Android, restart ORQWA.

## Find a course

Use the controls beside **Your courses**:

- **Search** by name or country.
- **Filters** narrows the list by progress, type, terrain, length or country. Choose
  **Type → World** to show routes from world files, or **3D** or **Video** for those courses.
  Choose **Progress → In progress** to show only courses with a saved position for your rider.
  Select a filter to turn it on or off. Its chip below the toolbar removes it too;
  **Clear filters** shows all courses again without deleting your saved positions.
- **Sort** orders courses by name, length, climbing, estimated time, date added or last
  ridden. The arrow reverses the order.
- **Group** puts similar courses together.

![Filtering the course library](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/courses-filters.png)

Each card shows a map, distance, climbing and estimated riding time. Open it to see the
route and climbs, then choose your camera, difficulty, season, weather and time of day.
Press **Ride** when the course is ready.

You can visit another tab and return to **Courses** to find the same course and ride options,
even while it is loading. To choose a different course, press the back arrow beside its name,
press Escape or Back on the remote, or click **Courses** again while that tab is already open.

Under **Race against**, choose your best ride, a pacer or a recorded activity. See
[Ghosts and pacers](https://github.com/ORQWA/ORQWA/wiki/Ghosts-and-pacers) for the choices.

The pencil beside the course name renames it or adds a video. The bin deletes the course;
your recorded rides are kept.

## Continue another day

Save your place in a solo 3D or video course and ride the rest another day:

1. During the ride, open **Settings** and press **Finish & save** before the finish.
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
