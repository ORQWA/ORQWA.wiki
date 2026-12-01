# Devices and riding

## Devices

1. Wake your trainer by pedaling. Put on your heart-rate strap if you use one.
2. Open **Devices**, press **Search** beside the trainer, sensor or shifter, and select it.
3. Wait for green **Connected** and check that readings appear.

ORQWA remembers your devices for each rider and reconnects them automatically. Choose **None**
to disconnect one. Battery levels appear when available.

If a device is **Not found** or **Failed**, wake it, close other apps connected to it and
search again. **Scan for all devices** searches every type; **Found … device(s)** shows the
results. To try a ride without hardware, enable **Fake trainer**.

![Connecting devices](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/devices.png)

### Tested devices

| Device | Used for |
|---|---|
| Wahoo KICKR CORE 2 | Trainer, power and cadence |
| Tacx NEO 2 Smart | Trainer, power and cadence |
| Elite Direto X | Trainer, power and cadence |
| Zwift Click (original) | Virtual shifting |
| Zwift Click v2 | Shifting and buttons; see the left-pod setup below |

Other compatible Bluetooth trainers and sensors may work too. Trainers connect through
Bluetooth FTMS or Tacx FE-C over Bluetooth. An ANT+ dongle is not needed.

### Power meter

Connect a Bluetooth power meter alongside your trainer to use its readings for speed, ride
figures, recording and analysis. If it disconnects, ORQWA uses the trainer's power until it
returns. Select the meter after searching.

In ERG workouts, the trainer uses its own power reading to control resistance. Your meter
may show a slightly different value.

### Cadence

Under **Cadence**, select **Automatic**, **Trainer**, **Power meter**, or a cadence sensor.
**Automatic** uses a connected cadence sensor first, then the power meter, then the trainer.
If the selected source stops sending readings, ORQWA uses another available source.

## Virtual gears

Under **Profile → Rider settings → Drivetrain**, choose:

- **Cassette: shift on the bike** for your bike's normal gears.
- **Single cog: virtual gears** for a single cog such as the Zwift Cog. Enter your real
  chainring and cog tooth counts, then use **↑** and **↓** to shift through 24 virtual gears.

You can change this during a ride under **Settings → Profile**. ERG workouts hold their
target power in any gear.

To assign a shifter's buttons, press the pencil beside it under **Devices**. Choose actions
for a press or hold, such as shifting, pausing, changing camera or adjusting workout intensity.
Assignments are saved for each rider and shifter type.

### Shimano Di2

1. In Shimano E-TUBE, assign the hood buttons to D-Fly channels.
2. Search for and select the shifter in ORQWA's **Devices** tab.
3. Press its pencil to assign each channel's press, hold or double press.

### Zwift Click

For the original Click, wake it and select it under **Devices**. **+** shifts up and **−**
shifts down. Close Zwift and Zwift Companion before connecting it to ORQWA.

For **Click v2**, wake both pods, then select **Zwift Click v2**. **+** and **−** shift by
default; all ten buttons can be assigned a press and hold action.

The v2 **left pod** needs unlocking through Zwift about every 24 hours to work reliably.
If **−** and the arrows stop working while the device still says **Connected**:

1. Close ORQWA and any command-line trainer test.
2. Open the Zwift app and log in. A free account is enough.
3. Connect your trainer and Click v2 on Zwift's connection screen. Leave them connected for
   10–30 seconds and try a button.
4. Quit Zwift, reopen ORQWA and reconnect the Click v2.

To use virtual shifting without Zwift, keep **+ → Shift up** and assign the right pod's
**B → Shift down** under the shifter's pencil. The right pod works without unlocking.

Zwift Play and Zwift Ride are not supported.

## During a ride

Your ride figures and workout targets are on the left. The map, elevation, active climb and
**Riders** are on the right, fitting without scrolling at 1280 × 720. The controls are at
the bottom left. The chevron hides or shows them. The small buttons just above them switch the
camera, move it round you to the left or right, and bring it nearer or take it further away.
In first person they turn your head instead.

![The riding screen](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/ride.jpg)

| Key | Action |
|---|---|
| **P** or space | Pause or resume |
| **C** | Change camera: chase, first person, drone |
| **Shift + ←** / **Shift + →** | Move the camera round you to the left / right, in eight steps; in first person, look left / right |
| **Shift + ↑** / **Shift + ↓** | Camera nearer / further away; in first person, look up / down |
| **S** | Ride settings |
| **O** | [Overlay](https://github.com/ORQWA/ORQWA/wiki/Overlay) |
| **↑** / **↓** | Shift virtual gears |
| **H** / **E** | Trainer difficulty 10 % harder / easier |
| **I** / **L** | Workout intensity 5 % higher / lower |
| **N** | Next workout step |
| **M** / **.** / **,** | Music play/pause, next, previous |
| **F11** or **Alt + Enter** | Full screen |
| **Esc** | Close a dialog or leave full screen |

Pausing releases trainer resistance, stops recording time and opens **Ride paused** right away.
Choose **Resume ride** to carry on or **Finish & save** to open the summary. Pressing **Esc**
closes the menu and keeps the ride paused. The **Paused** banner stays at the top. Use the
play button or **P** to resume, or open **Ride settings** to end the ride.

![Pause menu during a workout](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/ride-paused.png)

Open **Settings** from the pause menu, or use the gear button or **S** while riding.
Change the camera, difficulty, weather, season, workout or
[HUD](https://github.com/ORQWA/ORQWA/wiki/Ride-HUD). Changes apply as you make them.
Use the actions on the right to go back, save or abort. Choose **Back to ride** while riding
or **Back to pause menu** when paused.

Use **Profile** to change rider settings during a ride. Use **Devices → Reconnect devices**
to look for a missing trainer or sensor. **Finish & save** is available in the pause menu
and in Ride settings. If you stop a solo course early, ORQWA first asks whether you'd like to
[continue another day](https://github.com/ORQWA/ORQWA/wiki/Courses#continue-another-day).
To end without saving, choose **Discard ride…** from the pause menu or **Abort without saving**
in Ride settings, then confirm.

If you close ORQWA on a computer during a recording, it asks before quitting. Choose
**Cancel** to return to the ride, then use **Finish & save** from the pause menu to keep it.

**Trainer difficulty** controls how much of a climb you feel through the trainer. It starts
at 50 %. Your speed still follows the full gradient.

On the map, click **Close** to switch to the whole **Route**, and click again to follow your
position. For a pacer or a previous ride to race, see
[Ghosts and pacers](https://github.com/ORQWA/ORQWA/wiki/Ghosts-and-pacers).

### Wind and bicycle sound

Adjust **Wind sound** and **Bicycle sound** in the course options or under **S → Ride**.
Set a slider to **0 %** to mute it. In rainy weather, Wind sound also controls rain volume.
Video rides use the video's sound; workouts without a course have no riding sound.

### Moments

Milestones, records and completed workout efforts appear briefly at the top of the screen
with a chime. Choose **Voice** in your rider settings for cheering messages, plain facts or
**Off**. This changes the messages' style, not voice chat.

Turn the chime off under **Settings → Sound**. In the overlay, messages appear in its top bar.

![A climb record notification](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/ride-moment.png)

### Music

Start playback in your music app, then return to ORQWA and use **M**, **.** and **,**:

- **macOS:** use Spotify or Apple Music. Allow control when macOS asks. If permission was
  denied, enable it under **System Settings → Privacy & Security → Automation → ORQWA**.
  If both players are open, ORQWA controls Spotify.
- **Windows:** use a player or browser tab that responds to your keyboard's media keys.
- **Linux:** install `playerctl`, open a player such as Spotify or VLC and start a track.
- **Android:** use the music player's own controls.

<details>
<summary>Linux music setup and troubleshooting</summary>

Install `playerctl` with your distribution's package manager:

| Distribution | Command |
|---|---|
| Ubuntu, Debian, Mint | `sudo apt install playerctl` |
| Fedora | `sudo dnf install playerctl` |
| Arch, Manjaro | `sudo pacman -S playerctl` |

Keep the player and ORQWA in the same desktop session. Load a track and start it; next and
previous also need tracks in the playlist.

- **No such file or directory** mentioning `playerctl`: install it with the command above.
- **No players found:** open a compatible player in this desktop session and start playback.
- **No player could handle this command:** load a track or try another player.

</details>

## Remote

Use a phone or tablet as a remote, with nothing to install:

1. Under **Devices → Remote**, enable **Shift from a phone or tablet**.
2. Connect the phone to the **same Wi-Fi** as the computer.
3. Scan ORQWA's QR code with the phone's camera, or open the displayed address in its browser.
4. If your computer asks to allow incoming connections, allow ORQWA.

![Connecting a phone remote](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/devices-remote.png)

During a ride, use the remote's buttons to shift and control the ride. Press the pencil beside
**Remote** to assign or hide buttons for your rider. On a 3D ride, assign **Camera round to
the left**, **Camera round to the right**, **Camera nearer** or **Camera further away** to
move the camera from your phone. In first person, the round buttons turn your view in the
opposite direction. **Camera nearer** looks up and **Camera further away** looks down.

Between rides, use the arrows, **OK** and **Back** to choose and start a course or workout.

To end the ride, hold **Finish & save** for one second, until the red bar fills.

![The remote between rides and during a ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/app/remote-pages.png)

Bookmark the remote page to use it again. It keeps the screen awake; on iPhone or iPad, touch
the page once to enable this. If the screen still locks, turn off auto-lock for the ride.

The **Remote** row shows **Connected** when the page is open. Use **Code** to show its address
again. **New address** stops phones with the old link from controlling the ride; scan the new
code on the phones you want to keep using.

Keep the link private and use a trusted home network. Mobile data and guest Wi-Fi that keeps
devices apart cannot reach the computer. If ORQWA reports that its port is in use, change
**Port** beside the code; the default is **8571**.

## Linux Bluetooth

If **Search** reports **no Bluetooth adapter found**, check that Bluetooth is enabled in
your desktop settings and airplane mode is off. If you use a USB adapter, check that it is
plugged in.

If Bluetooth works in the desktop but not in ORQWA, include your distribution, ORQWA version
and [Technical details](https://github.com/ORQWA/ORQWA/wiki/Riders#language-and-error-details)
in a bug report.

<details>
<summary>Further Linux checks</summary>

In a terminal, `bluetoothctl list` shows detected adapters, `rfkill list` shows blocked radios,
and `systemctl status bluetooth` checks the Bluetooth service. Include these results in the
report if possible. A virtual machine or container also needs access to the adapter.

</details>

Pair audio headsets in your desktop settings. In ORQWA, choose them under
[Group Rides audio settings](https://github.com/ORQWA/ORQWA/wiki/Group-rides#linux-audio-and-headsets).

## Trying courses with the fake trainer

Enable **Fake trainer** under **Devices** to try courses and workouts without hardware.
Use **+** / **−** or the bottom bar to change speed, and click the map or elevation profile
to jump along the course. After a jump, the ride waits, clock included, while ORQWA prepares
the 3D scene around the new place, then goes on by itself. Sped-up or jumped rides do not count
towards records.
