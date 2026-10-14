# Riders

Each rider has their own profile, zones, HUD, rides and accounts. Courses and workouts are
shared by everyone.

On the **Profile** tab, **Use** switches rider, the plus adds one, the pencil edits one and the
bin deletes a rider with all their rides. The chevron unfolds a card to show its zones and
[accounts](https://github.com/bossm8/Torqa/wiki/Uploading-rides).

![The Profile tab with a rider's card unfolded](https://raw.githubusercontent.com/bossm8/Torqa/main/docs/images/app/profile.png)

## Profile

| Setting | What it does |
|---|---|
| Weight, bike weight | How hard climbs are and how fast you roll |
| FTP | Your power zones, W/kg and workouts |
| Maximum heart rate | Your heart-rate zones |
| Trainer difficulty | Share of the road's gradient you feel (0–100 %, default 50 %) |
| Units | Metric or imperial |
| Language | The computer's, or one you choose |
| Rider on the bike | A female or male rider in the 3D world |
| Ride map | The minimap during rides in colour, or black like the course cards |
| Drivetrain | A cassette, or a single cog with [virtual gears](https://github.com/bossm8/Torqa/wiki/Devices-and-riding#virtual-gears) |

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

![Rider settings: the zones](https://raw.githubusercontent.com/bossm8/Torqa/main/docs/images/app/zones.png)

## Where the data lives

Each rider has a folder `profiles/<rider>/` in the Torqa data directory: `profile.toml`, the
`rides/` and `accounts.toml`. The data directory may live in a synced folder.

Want Torqa in your language? See [Translating Torqa](https://github.com/bossm8/Torqa/blob/main/docs/translating.md).
