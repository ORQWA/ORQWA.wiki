# Ride HUD

Each rider has separate layouts for rides and workouts. In **Rider settings → HUD**, choose
**Ride HUD** or **Workout HUD**, arrange your figures and press **Save**. You can switch between
them while editing without losing either draft.

ORQWA selects the layout automatically: a ride without a workout uses **Ride HUD**; a workout
uses **Workout HUD**, including FTP tests and workouts on a course. This also applies to group
rides: a shared workout uses your workout HUD, and a group course ride without one uses your
ride HUD. The overlay follows the same choice.

During a session, **Settings → HUD** shows which layout you are editing and saves changes
immediately, leaving the other layout alone. When updating from a version with one HUD,
both layouts start with your existing figures.

![Choosing the workout HUD in rider settings](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/hud-layouts/workout-en.png)

- **Drag** a figure into the HUD; a blue line shows where it lands. **+** adds it at the end.
- **Drag** figures within the HUD to reorder them, or back to the list to remove them.
- The **first** figure is shown large. Up to 13 figures in total.

In a small window, scroll the HUD preview or the available figures to reach the rest.

During a ride, the right-hand panels show the map, full-course elevation, active climb and
**Riders**, in that order. The map and profile adjust to the window so the climb and all
seven friends fit without scrolling at 1280 × 720. Workout targets sit below your figures
on the left. A large set of HUD figures uses extra columns when needed to fit above the controls.

![The HUD editor in a small window, with both columns scrolled down](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/calories/hud-full-small-en.png)

## Figures

| Figure | Meaning |
|---|---|
| Power, Power 3 s, Power 10 s | Instant power, or averaged over 3 or 10 s; from your [power meter](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#power-meter) if you have one |
| Avg power, Normalized power | Over the ride so far |
| W/kg, Power % FTP, Power zone | Power relative to your weight and FTP |
| Heart rate, Heart rate % max, Heart-rate zone | From your heart-rate strap |
| Cadence | Pedal revolutions per minute, from the [source you chose](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#cadence) |
| Gear | The [virtual gear](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#virtual-gears) (1–24) |
| Speed, Avg speed | Virtual speed |
| Distance, To go | Ridden so far, and left to the finish |
| Time, Time to go | Since the start (without pauses), and estimated to the finish |
| Elevation, Climbed, Ascent to go | Altitude, climbing done and still ahead |
| VAM | Average ascent speed over the ride so far, in m/h (ft/h in imperial) |
| Grade, Next 500 m | Gradient here, and averaged over the next 500 m |
| Intensity, TSS, Work | Intensity factor, training stress score, kilojoules |
| Calories | Estimated calories used during the ride, in kcal |

**Time to go** assumes 75 % of your FTP at first and your average power once you have ridden a
while.

## Calories

Add **Calories** from the available figures in **Rider settings → HUD**, or **Settings → HUD**
during a ride. You can keep **Work** beside it: Work shows mechanical work, Calories estimates
energy used by your body. Calories always uses kcal, whether you choose metric or imperial.

- With power from a trainer or power meter, no extra setup is needed.
- Without power, connect heart rate and enter **Age** and **Sex**
  in your rider's **Profile** settings. Both are optional; age 0 means not set, and the
  heart-rate estimate is for adults. The sex choice is independent of your rider on the bike.
  Age increases automatically each New Year using an approximate birth year; you do not
  need to give a birthday. Enter a different age to correct it, or 0 to clear it.
- Without either, **Calories** in your **Profile** settings defaults to **No estimate**.
  You may choose **Easy effort**, **Moderate effort** or **Hard effort** for a rough estimate
  from your weight and recorded riding time. This counts time even without pedalling:
  pause when you stop.

Point at these settings' labels or controls for an explanation of how they affect calories.

![Age advances automatically each New Year](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/calories/age-en.png)

Point at Calories to see what the estimate used. Power takes priority for each second, then
usable heart rate, then your assumed effort. Zero watts contributes zero rather than using
heart rate instead. If there is not enough information, the figure shows `--`; if only part
of the ride could be estimated, its tooltip says so. Paused time adds nothing.

Changing your calorie inputs or weight updates the estimate for the ride so far. This is
an approximation, not a daily calorie total, and can differ from your watch or another app.

![Calories and Work in the HUD editor](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/calories/hud-en.png)

A thin bar left of each power and heart-rate figure below the large one shows the zone of that
figure's value, in the colours of your
[power and heart-rate zones](https://github.com/ORQWA/ORQWA/wiki/Riders#zones): Power 3 s by
the last 3 seconds, Avg power by the ride's average, W/kg and Power % FTP by your power right
now. The large figure has a coloured line instead: W/kg, % FTP and zone under power, % of your
maximum and zone under heart rate. Without an FTP or a maximum heart rate there is no bar.
