# Workouts

On the **Workouts** tab the trainer holds a power for you (ERG mode) instead of following the
road.

| Workout | The trainer… |
|---|---|
| **Constant power** | holds the power you set, e.g. 200 W |
| **Heart-rate zone** / **Heart rate** | sets the power so your heart rate stays in a zone or at a bpm |
| **Structured workout** | follows steps of set power, built in or imported |
| **FTP test** | finds your FTP |

![The Workouts tab](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/workouts/tab.png)

Ride it **on its own** (a flat road with a live chart) or **on a course** in its 3D world.
Tick **Start as overlay** to ride with just your HUD on top of a video
([Overlay](https://github.com/ORQWA/ORQWA/wiki/Overlay)). Change the workout during the ride
under **Settings → Workout**.

Workouts use your **Workout HUD**, including on a course, in a group and in the overlay.
Choose its figures separately from your ride HUD under
[Rider settings → HUD](https://github.com/ORQWA/ORQWA/wiki/Ride-HUD).

## Structured workouts

Five come built in: Recovery 30, Endurance 60, Sweet spot 3 × 10, Threshold 2 × 15 and
VO2max 5 × 3. **Import…** adds workout files:

| File | From |
|---|---|
| `.zwo` | Zwift, whatsonzwift.com, many coaches |
| `.erg`, `.mrc` | TrainerRoad, Golden Cheetah |
| `.fit` | Garmin Connect, TrainingPeaks, intervals.icu |

![A structured workout on the Workouts tab](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/workouts/structured-tab.png)

### Planned for today on intervals.icu

With an intervals.icu account connected
([Uploading rides](https://github.com/ORQWA/ORQWA/wiki/Uploading-rides#connecting-intervalsicu)),
the tab shows today's structured workouts under **Planned for today**.
Press **Choose**, then **Start** to ride one. This section needs internet;
workouts already in your library work offline.

![Today's planned workouts from intervals.icu on the Workouts tab](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/workouts/planned.png)

### Make your own

**New workout…** opens the editor (**Edit a copy…** for a built-in or planned one, which
saves your copy in the library). Each step is **Steady**, **Ramp** or **Free ride**, with a
duration (`1:30`), power in % of FTP and an optional cadence and message. **Intervals** adds a repeated block at once, e.g.
5 × 1:00 at 120 % / 1:00 at 50 %.

![The workout editor on a copy of Threshold 2 × 15](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/workouts/editor.png)

### Harder, easier, or on to the next step

Press **I** / **L** for 5 % more or less intensity and **N** for the next step. With a
[Shimano Di2 or Zwift Click](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#virtual-gears)
shifter, its buttons can do the same: **Workout intensity +5 %** / **−5 %** and **Workout: skip step**.
Intensity scales every power of a structured or constant-power workout, from 50 to 150 %.
In a [group ride](https://github.com/ORQWA/ORQWA/wiki/Group-rides#follow-a-shared-workout),
the organizer's skip acts for everyone; other riders cannot skip the shared step. Intensity
stays personal. Use **Group Rides** for the organizer's shared workout pause/resume controls.
The ride's normal **Pause** remains local and resumes at the current group step.

Skipping goes straight to the next step; skipping the last one ends the workout. FTP tests and
heart-rate holds keep their powers and steps.

## FTP test

| Test | How it goes | Your FTP | Takes |
|---|---|---|---|
| **Ramp test** | Power rises every minute until you give up | 75 % of your best minute | 15–25 min |
| **20-minute test** | Warm-up, then 20 minutes all out | 95 % of the 20 minutes | 59 min |
| **2 × 8-minute test** | Warm-up, two 8-minute efforts | 90 % of their average | 51 min |

Choose **View details** on the finish summary to see the FTP found, with a button to use it.
During the all-out parts of the
20-minute and 2 × 8 tests the trainer rides like a flat road: you set the pace with your gears.
The ramp test ends by itself when your cadence stays below 50 rpm for 10 s. It suits beginners.

![The ramp test on the Workouts tab](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/workouts/ftp-test.png)

## Holding a heart rate

Set your target heart rate or zone and the **lowest power** and **highest power** allowed.
ORQWA starts at the lowest power and adjusts gradually. Allow 5–10 minutes to reach the target.

![Holding zone 3 on its own: the heart rate settles on the dashed target line](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/workouts/heart-rate-hold.png)

A heart-rate workout needs a strap, or the fake trainer's simulated heart rate.
