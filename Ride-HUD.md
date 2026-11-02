# Ride HUD

The figures on the left of the ride screen are yours to choose, per rider. Edit them in
**Rider settings → HUD**, or with **Settings → HUD** during a ride.

- **Drag** a figure into the HUD; a blue line shows where it lands. **+** adds it at the end.
- **Drag** figures within the HUD to reorder them, or back to the list to remove them.
- The **first** figure is shown large. Up to 13 figures in total.

The map, elevation, climb and group panels sit on the right during a ride. If the window
cannot fit them all, scroll that column; the riding controls stay available below it.

![The HUD editor in the ride settings, a figure being dragged into the HUD](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/hud-editor.jpg)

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
| Grade, Next 500 m | Gradient here, and averaged over the next 500 m |
| Intensity, TSS, Work | Intensity factor, training stress score, kilojoules |

**Time to go** assumes 75 % of your FTP at first and your average power once you have ridden a
while.

A thin bar left of each power and heart-rate figure below the large one shows the zone of that
figure's value, in the colours of your
[power and heart-rate zones](https://github.com/ORQWA/ORQWA/wiki/Riders#zones): Power 3 s by
the last 3 seconds, Avg power by the ride's average, W/kg and Power % FTP by your power right
now. The large figure has a coloured line instead: W/kg, % FTP and zone under power, % of your
maximum and zone under heart rate. Without an FTP or a maximum heart rate there is no bar.
