# Getting started

## Install

Download ORQWA from the [Releases page](https://github.com/ORQWA/ORQWA/releases).
No GitHub account is needed. Choose the file for your device; `<version>` is the release number.

| Device | Download and open |
|---|---|
| macOS with Apple silicon | `ORQWA-<version>-macos-arm64.zip`; unzip it and open ORQWA |
| Windows | `ORQWA-<version>-windows-x86_64.msi`; open it to install ORQWA |
| Linux (x86_64 or arm64) | `ORQWA-<version>-linux-<arch>.tar.gz`; extract it and open `ORQWA.<arch>` |
| Android tablet | `ORQWA-<version>-android-arm64.apk`; open it on the tablet |

On Linux, keep `ORQWA.<arch>` and `liborqwa_gd.so` together, in a folder you can write to so
ORQWA can [update itself](https://github.com/ORQWA/ORQWA/wiki/Settings#updates).
Linux requires glibc 2.35 or newer, such as Ubuntu 22.04+ or Debian 12+. Android requires a tablet running 64-bit Android 10 or newer.

On Windows, **Launch ORQWA** is checked when setup finishes. Click **Finish** to open the app.
Clear the box to keep ORQWA closed and open it later from the Start menu.

The Windows portable `.zip` also works: extract it and keep `ORQWA.exe` and `orqwa_gd.dll`
together. Installing, updating or uninstalling the Windows app keeps your rider data.

### Opening it the first time

macOS and Windows may block the download when you open it, including after an update:

- **macOS:** close the warning with **Done**. Open **System Settings → Privacy & Security**,
  find the message about ORQWA under **Security**, and choose **Open Anyway**. Confirm with
  your password or Touch ID, then choose **Open Anyway** again.
- **Windows:** on "Windows protected your PC", choose **More info → Run anyway**.
  If Smart App Control blocks it without that option, ORQWA can only run with Smart App
  Control turned off under **Windows Security → App & browser control**.

### On an Android tablet

When opening the download, allow your browser or file manager to **install unknown apps**,
then return and choose **Install**. If Play Protect warns, choose **More details → Install
anyway**. On a managed tablet, ask the administrator if installation is blocked.

If Android only says **App not installed**, the tablet may run 32-bit Android, which ORQWA
doesn't support. Some tablets with a 64-bit processor run it, such as the Galaxy Tab A 10.1
(2019, SM-T510).

If **Advanced Protection** blocks installation, turn it off under Android's **Security &
privacy** settings, install ORQWA, then turn it back on.

Allow these permissions when asked:

- **Nearby devices** to connect trainers and sensors. Before Android 12 this is called
  **Location**; ORQWA does not read your location.
- **Photos and videos** for synced course videos on Android 16 or newer: press
  **Allow videos** on the course page and choose **Allow all**.

Open a newer `.apk` to update manually, or use
[Update now](https://github.com/ORQWA/ORQWA/wiki/Settings#updates) in ORQWA.
Before uninstalling on Android, export rides you want to keep and stop any data syncing:
uninstalling deletes ORQWA's data on the tablet.

## Your first ride

1. Turn on Bluetooth. Wake your trainer by pedaling and close other apps connected to it.
2. Open **Devices**, press **Search** beside the trainer and wait for **Connected**.
   Connect your heart-rate strap or shifter the same way, if you use one.
3. Open **Profile** and press the pencil. Enter your weight, FTP and maximum heart rate.
   Under **Drivetrain**, choose **Cassette: shift on the bike** or **Single cog: virtual gears**
   to match your setup.
4. Open **Courses → Twann – Chasseral**. Wait until it is ready, then press **Ride**.
5. Pedal to ride. Press **P** or space to pause or resume. Use the gear button or **S** to open **Ride settings**.
6. In **Ride settings**, choose **Finish & save**, then **Done** on the summary. Find the saved ride on **History**.

To try ORQWA without hardware, enable **Fake trainer** under **Devices**.
See [Devices and riding](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding) for controls
and help with connections.

## The start page

| Tab | Use it to |
|---|---|
| **Courses** | Choose or import a route or video |
| **Workouts** | Start a workout or FTP test |
| **Group Rides** | Invite friends or join their ride |
| **History** | Review, export or upload a ride |
| **Analysis** | Follow your power and training over time |
| **Profile** | Choose a rider and change their settings, zones, accounts or HUD |
| **Devices** | Connect your trainer, sensors, shifter or phone remote |

The cog at the top right opens [App settings](https://github.com/ORQWA/ORQWA/wiki/Settings).
Use the arrow keys and **Enter** to navigate, or use the
[phone remote](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#remote).
**Esc** goes back; in full screen, it first returns to a window.

![The Courses tab](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/courses.png)

## A course page

Open a course card to see its map, climbs, estimated time and your best times. Choose your
ride options, then press **Ride** when preparation finishes. If it fails, the page shows an
error above the button.

After **Ride**, the ride starts once the 3D world around your start is built. The rest is
built while you ride. If you ride alone and catch up with it, for example on a fast descent
on a slow computer, the ride pauses, clock included, and goes on by itself once the world
ahead is there.

On Android, riding a course needs free storage for its 3D world, up to 25 MB per kilometre,
unless its world is kept ready to ride. If there is too little, the error says how much the
course needs. Free some up, for example under
[Kept worlds](https://github.com/ORQWA/ORQWA/wiki/Settings#courses), and press **Ride** again.

If Android reports that it could not store the 3D world, check that storage is available,
then return to the course gallery and open the course again. If this happens during a ride,
your ride pauses and stays paused. Use **Finish & save** in Ride settings to keep what you
have ridden before reopening the course. The error pauses only your ride. If you are the organizer,
**Finish & save** also ends the shared activity.

Android also checks the available memory before preparing a 3D ride. If there is too little,
the error shows the estimated additional need, what is available after a reserve for Android,
and that reserve, all in **GB**. Close other apps, reduce
[View distance](https://github.com/ORQWA/ORQWA/wiki/Settings#graphics-details), or choose a
smaller course, then return to the gallery and reopen the course. Kept courses still need
memory to ride. If memory runs short during preparation or riding, your ride pauses and stays
paused. Use **Finish & save** in Ride settings before reopening the course. If the memory
check itself fails, reopen ORQWA and try again.

The pencil beside the name renames the course or adds a video. The bin deletes it; your
recorded rides are kept. To start repeat rides faster, enable
[Keep courses ready to ride](https://github.com/ORQWA/ORQWA/wiki/Settings#courses).

![A course page](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/course.png)

## When ORQWA needs the internet

Solo riding, Bluetooth devices, saved workouts, history and analysis work offline.
Import and prepare courses while online before taking them elsewhere. The sample course and
imported `.oqc` files are ready for offline use.

An internet connection is used for:

- Downloading maps and terrain when you import routes, and filling in course-card maps.
- Preparing a video course for its first ride in 3D. The video itself can be ridden offline.
- Downloading regions when you enable **Download map detail**.
- Connecting accounts, uploading rides and fetching today's intervals.icu workouts.
- Checking for updates and downloading them.
- Group rides between homes, including voice chat. For one local network, choose **Same
  home Wi-Fi** when creating the group.

An offline GPX import can lack map detail. For the best result, import it online.
Map and terrain requests reveal the route's area. ORQWA has no account or tracking service
of its own.

<details>
<summary>Servers and firewall settings</summary>

These are the servers ORQWA contacts:

| Server | Used for |
|---|---|
| `tiles.openfreemap.org` | Maps |
| `tiles.mapterhorn.com` | Terrain heights |
| `s3.amazonaws.com` | Additional terrain heights |
| `intervals.icu` | Uploads and today's planned workouts, once connected |
| `www.strava.com` | Account login and uploads, once connected |
| `download.geofabrik.de` | Regions you add under **Settings → Courses** |
| `api.github.com` | Checking for a newer ORQWA version |
| `github.com`, `release-assets.githubusercontent.com` | Downloading updates; opening guides and release pages in your browser |
| `stun.l.google.com:19302`, `stun.cloudflare.com:3478` (UDP) | Finding your internet address for group rides and command-line network checks |
| Other riders' addresses (UDP, ports 1024–65535) | Direct group connections and voice chat |

For group rides, allow ORQWA's incoming and outgoing **UDP** traffic. **Same home Wi-Fi**
skips internet-address lookup. You can also turn it off or choose your own **STUN servers**
under **More connection options** when creating a ride.

The phone remote uses incoming connections on your local network at port **8571**, or the
port you choose. Allow that port if your firewall asks. It contacts no external server.

During Strava login, ORQWA briefly receives the browser's reply at `127.0.0.1`, on your own
computer only.

</details>
