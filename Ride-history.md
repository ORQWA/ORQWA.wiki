# Ride history

## Quick summary

Reaching the finish opens a **Ride summary** dialog over the ride automatically.
The bottom control bar no longer has a finish flag; the summary opens itself.
**Finish & save** opens the same dialog when you finish early or end a workout.
It shows time, distance and climbing, plus average power, heart rate and cadence where recorded,
in your chosen units.
Any power PRs appear beneath those figures as **★ Best 5 s: 250 W**, for example: the best
average watts over that duration. The same records appear in the full details. If the ride
has no power PRs, the quick summary leaves that section out.

![The quick summary dialog](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/summary-quick.png)

Use the pencil to name the ride. **Done** keeps it, returns home and starts any automatic
uploads you configured. **Discard ride** asks for confirmation before deleting it.
Closing the dialog with Escape or its close button returns home with the saved ride kept,
without starting automatic uploads. Aborting a ride without saving shows no summary.

## Full details

Choose **View details** for charts, records, export and manual uploads, then keep the ride with
**Done** or **Discard ride**. Kept rides are also on the **History** tab.

![A ride's summary](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/summary.png)

Each ride shows:

- **Figures**: time, distance, climbing, speed, power (average, normalized, maximum),
  intensity, TSS, work, heart rate and cadence.
- **Chart** of power, heart rate and cadence over the elevation. Click a name in its legend,
  such as **POWER**, to hide that line; click it again to bring it back.
- **Time in zones** for power and heart rate.
- **Power curve**: the ride's best power for every duration, over your all-time best. A ★ marks
  a new best over 5 s, 1, 5, 20 or 60 minutes.

![A ride's power curve over the rider's best, below the zones](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/summary-curve.png)

Beside the title:

| Button | Action |
|---|---|
| Pencil | Rename the ride |
| Up arrow (**Upload**) | Send it to [intervals.icu or Strava](https://github.com/ORQWA/ORQWA/wiki/Uploading-rides) |
| Down arrow (**Export FIT file**) | Save a copy, e.g. to import into Garmin Connect |
| Bin (**Delete ride**) | Delete the ride |

Rides are saved as FIT files in `profiles/<rider>/rides/`. FIT files you copy in there appear in
the history too.

## Climbs and records

ORQWA finds the climbs on every route and rates them by length × gradient:

| Category | From | Example |
|---|---|---|
| Climb | 3 000 | 1 km at 3 % |
| Cat 4 | 8 000 | 2 km at 4 % |
| Cat 3 | 16 000 | |
| Cat 2 | 32 000 | |
| Cat 1 | 64 000 | |
| HC | 80 000 | Alpe d'Huez |

While riding, a panel shows the climb's category, distance to the top and your time against
your best. At each summit and at the finish you see whether it is a **personal record** (★).
Records count per rider and per course.

## Where the rides live

Each ride is a FIT file with a small JSON file beside it, under `profiles/<rider>/rides/` in
the data directory. To list hundreds of rides without opening each file, ORQWA keeps an index
of them in its cache folder; it follows the files by itself and can be deleted at any time.

To keep your history on another computer, sync the FIT files **and** their JSON summaries.
See [Syncing between devices](https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices)
for folder paths, a direct Nextcloud setup and how to keep the rider's settings with the rides.

