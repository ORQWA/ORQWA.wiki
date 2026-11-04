# Riders

Each rider has their own profile, zones, ride and workout HUDs, rides, accounts and
[devices](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#devices). Courses and
workouts are shared by everyone.

On the **Profile** tab, **Use** switches rider, the plus adds one, the pencil edits one and the
bin deletes a rider with all their rides. The chevron unfolds a card to show its zones and
[accounts](https://github.com/ORQWA/ORQWA/wiki/Uploading-rides).

![The Profile tab with a rider's card unfolded](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/profile.png)

## Profile

The pencil opens **Rider settings**, with the tabs **Profile**, **Zones** and **HUD**. The
unfolded card lists them all.

| Setting | What it does |
|---|---|
| Name | How the rider is listed, and the initial on their badge |
| Weight, bike weight | How hard climbs are and how fast you roll |
| FTP | Your power zones, W/kg and workouts |
| Max heart rate | Your heart-rate zones |
| Trainer difficulty | Share of the road's gradient you feel (0–100 %, default 50 %) |
| Units | Metric or imperial |
| Language | The computer's, or one you choose |
| Rider on the bike | Choose a female or male rider |
| Ride map | The minimap during rides: colored, or dark like the course cards |
| Voice | How ORQWA tells you of the [moments of a ride](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#moments): casual and cheering (the default), plain facts, or off |
| Rides planned per week | Optional: the [summary](https://github.com/ORQWA/ORQWA/wiki/Ride-history#quick-summary) counts your rides this week against it; 0 if you plan no number. ORQWA plans no training for you |
| Drivetrain | A single cog with [virtual gears](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#virtual-gears) (the default for new riders), or a cassette |
| Chainring, cog | With a single cog: the teeth of your chainring and of the cog on the trainer |
| Age, Sex | Optional inputs for [Calories](https://github.com/ORQWA/ORQWA/wiki/Ride-HUD#calories) when using heart rate without power. Age increases each New Year; 0 clears it. No birthday is needed. Independent of the rider on the bike |
| Calories | Fallback without power or usable heart rate: no estimate by default, or an explicitly assumed easy, moderate or hard effort for a rough estimate |
| Ride HUD, Workout HUD | Separate figures for rides and workouts, also in group rides and the overlay (see [Ride HUD](https://github.com/ORQWA/ORQWA/wiki/Ride-HUD)); choose the layout to edit on the HUD tab |

## Zones

Seven power zones from your FTP and five heart-rate zones from your maximum heart rate. Set the
top of each zone yourself, or press **Standard zones** to reset them. The HUD, history and
heart-rate workouts all follow your zones.

| Power zone | Up to | Heart-rate zone | Up to |
|---|---|---|---|
| 1 Recovery | 55 % FTP | 1 | 60 % max |
| 2 Endurance | 75 % | 2 | 70 % |
| 3 Tempo | 90 % | 3 | 80 % |
| 4 Threshold | 105 % | 4 | 90 % |
| 5 VO2max | 120 % | 5 | above |
| 6 Anaerobic | 150 % | | |
| 7 Neuromuscular | above | | |

![Rider settings: the zones](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/zones.png)

## During a ride

The ride settings' **Profile** tab has the same settings and zones, without the name and the
trainer difficulty rides start with (the ride's own is on the **Ride** tab). Pausing the ride
opens the settings. Every change is kept in your profile and the ride follows it at once:

- **Weight** and **bike weight**: how fast you climb and roll from here on.
- **Drivetrain**, **chainring** and **cog**: the [virtual gears](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#virtual-gears).
- **FTP**: the powers of a structured [workout](https://github.com/ORQWA/ORQWA/wiki/Workouts),
  from the step you are in; an FTP test keeps the FTP it started with.
- **Zones**: the HUD's colors and a heart-rate zone you hold.
- **Units**, **language**, **rider on the bike**, **ride map** and **voice**: the ride screen.
- **Calorie inputs** and **weight**: the calorie estimate for the ride so far.

![Optional calorie inputs in Rider settings](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/calories/profile-en.png)

![The ride settings' Profile tab](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/ride-profile.png)

## Where the data lives

Rider settings and rides are in `profiles/<rider>/` in ORQWA's data directory.
Back up that folder to keep a rider's data. A synced data directory lets riders and rides
follow you between computers and tablets; graphics settings and prepared worlds stay on each one.

See [Syncing between devices](https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices)
for setup with a file-sync client such as Nextcloud.

Want ORQWA in your language? See [Translating ORQWA](https://github.com/ORQWA/ORQWA/blob/main/docs/translating.md).

## Language and error details

Choose **Language** in your rider settings to change the interface and error explanations.

When something fails, a card with a red edge and a warning sign appears at the bottom right
and says what went wrong, counting any earlier errors under it. Expand **Technical details**
for the diagnostic to include in a bug report. Recent errors remain available after
notifications disappear; opening them does not pause the ride. **Dismiss** clears the list.
Group ride downloads, voice and Android installer errors appear there too.

![German error explanation and original diagnostic](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/error-details-de.png)
