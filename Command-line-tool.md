# Command-line tool

`orqwa-cli` finds and rides smart trainers without the app — handy for testing trainers and
sensors.

## Install

Download the `orqwa-cli` archive for your system from
[Releases](https://github.com/ORQWA/ORQWA/releases) and unpack it. Between
releases, use a successful [CI run on main](https://github.com/ORQWA/ORQWA/actions/workflows/ci.yml?query=branch%3Amain)
(sign in to download workflow artifacts). Release archives carry their version
(`orqwa-cli-0.5.2-linux-x86_64.tar.gz`); the CI run's are named without it:

| System | Download | Notes |
|---|---|---|
| macOS | `orqwa-cli-<version>-macos-arm64.tar.gz` | Unsigned: run `xattr -d com.apple.quarantine orqwa-cli`, and allow your terminal Bluetooth access |
| Windows | `orqwa-cli-<version>-windows-x86_64.zip` | Run `.\orqwa-cli.exe` in PowerShell; Bluetooth must be on |
| Linux | `orqwa-cli-<version>-linux-<arch>.tar.gz` | glibc 2.35+ and the ALSA runtime (`libasound.so.2`); the `bluetooth` service running, adapter on (`bluetoothctl power on`) |

## Check group-ride networking

Run discovery explicitly; ordinary rides do not contact these servers:

```sh
./orqwa-cli net-check
./orqwa-cli net-check --lan --no-stun
./orqwa-cli net-check --loopback
./orqwa-cli net-check --interface en0
```

The first command asks Google and Cloudflare's public STUN services what UDP address they see.
`--no-stun` skips those requests, `--lan` permits private addresses for riders on one local
network, and `--loopback` checks only this computer without contacting STUN. Use an OS interface
name with `--interface` to choose a network instead of the default one; only that interface's
addresses are considered. No command configures router port forwarding.

Discovery reports what those servers observed; it cannot guarantee that another rider can
connect. A firewall or restrictive NAT may prevent a direct connection. The sockets close when
the command exits. See [internet and firewall details](https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet).

To test a connection with another person, one runs:

```sh
./orqwa-cli net-ping host
```

Send the printed invite through a private channel where you know the recipient. That person
runs `./orqwa-cli net-ping join 'orqwa:…'` with the entire invite in quotes and sends the
printed reply back privately. Paste the reply into the host's terminal and press Enter.
The joiner must finish connecting within one minute of starting; otherwise create a fresh
reply. A successful check prints ten ping times. Type `q` and Enter at the host to close it.

Both people add `--lan --no-stun` when on the same local network, or `--loopback` when
testing in two terminals on one computer. The discovery flags above work with `net-ping`
too. Permit outbound and return UDP traffic to the other person's advertised addresses;
there is no relay fallback and some routers cannot connect directly.

Invites reveal the host name, course label and advertised addresses, and replies the
joiner's addresses: do not post either code publicly or include them in logs or bug reports.
A reply works only from the computer that created it, so a copied reply admits nobody else. Only paste replies from people you intend to admit. After sixteen reply attempts,
including expired replies, restart the host for a fresh invite. Ctrl+C also closes either
command. This checks networking only; it does not start a trainer or record a ride.

## Find devices

```sh
./orqwa-cli scan               # 5 s scan for trainers, sensors and shifters
./orqwa-cli scan --seconds 10
```

Wake the trainer by pedalling and disconnect other apps (Zwift, Wahoo): only one app can control
it. Heart-rate straps usually only show up while worn.

## Ride

```sh
./orqwa-cli ride                       # strongest trainer found
./orqwa-cli ride --trainer kickr --hr  # trainer by name, plus a heart-rate strap
./orqwa-cli ride --fake                # simulated trainer, no hardware
```

Readings print every second. Type a command and press Enter:

| Command | Effect |
|---|---|
| `g 5` | Simulate a 5 % grade |
| `p 200` | Hold 200 W (ERG) |
| `r 30` | Resistance at 30 % |
| `q` | Quit (or Ctrl+C) |

<details>
<summary>All ride options</summary>

| Option | Meaning |
|---|---|
| `--trainer kickr` | Trainer by name (any part, any case) |
| `--hr [name]` | Also connect a heart-rate strap |
| `--fake` | Simulated trainer with a simulated heart rate |
| `--fake-power 200`, `--fake-cadence 90` | What the simulated rider pedals |
| `--controller [name]` | Also connect a shifter: a Shimano Di2 or a Zwift Click (original or v2) |
| `--up-channel 1`, `--down-channel 2` | The buttons that shift up and down: Di2 channels, or a Click's + (1) and − (2); a Click v2's Y, Z, A, B are 3–6, its arrows 7–10 |
| `--scan-seconds 5` | How long to scan |

</details>

## Ride a route

```sh
./orqwa-cli route my-ride.gpx                  # length, climbing, map
./orqwa-cli ride --route my-ride.gpx --hr      # the trainer follows the gradient
./orqwa-cli ride --route my-ride.gpx --fake --time-scale 50   # quick test ride
```

The route is prepared as in the app; map and terrain data are cached, so routes work offline
afterwards. The ride is saved as a FIT file.

<details>
<summary>All route options</summary>

| Option | Meaning |
|---|---|
| `--difficulty 50` | Share of the gradient you feel on the trainer |
| `--descent coast\|flat` | Coast downhill, or ride descents like flat roads |
| `--mass 83` | Rider plus bike in kg |
| `--output ride.fit` | Where to save the ride |
| `--offline` | Use cached data only |
| `--time-scale 50` | Faster simulated time (with `--fake`) |
| `--gears 50x14` | Virtual gears on a single cog; `u` / `d` and Enter shift |
| `--world` | (`route` only) also build the 3D world and report its size |

</details>

## Ride with others

The CLI can ride with up to seven other people. Everyone needs exactly the same GPX file
locally and their own trainer. Pass the file separately before starting; the command does
not send it to the others.

The host runs the following; as in the app, the host must not be behind carrier-grade NAT
([how to check](https://github.com/ORQWA/ORQWA/wiki/Group-rides#who-should-create-the-ride)):

```sh
./orqwa-cli ride-together --route shared.gpx --name Anna
```

Send the printed invite privately to each intended rider. Each joiner runs this with the
whole invite in quotes, then sends their printed reply privately to the host:

```sh
./orqwa-cli ride-together --route shared.gpx --name Ben --join 'orqwa:…'
```

The host pastes each reply and presses Enter. Wait for every rider's **joined** message,
then type `go` and Enter for a shared ten-second countdown. The host can change it with
`--countdown 5` (1–60 seconds). Joining must finish within one minute of creating the reply;
if it expires, rerun the join command for a fresh reply. Nobody can join after the countdown
begins. After sixteen replies, including failed/expired attempts, restart the host and send
a fresh invite.

During the ride, the terminal shows the others' gaps: positive means ahead of you. You keep
your own trainer settings, difficulty and physics. There is no drafting. The group exchanges
names, rider-plus-bike mass, rider weight, elapsed time, distance, speed, power and cadence;
heart rate stays local. Others see a CLI rider as the default rider. The host sees joiners' addresses; the other riders receive no peer-address list.
Keep the codes private and out of bug reports and logs.

Type `q` and Enter, or Ctrl+C, to leave and save your own FIT activity. `--output mine.fit`
chooses its path. Losing a rider or the host leaves your local ride running; if the host
disappears while you are still waiting, type `go` to start alone. Each rider saves only their
own activity.

Use `--difficulty 50` for the share of the road gradient you feel (0–100 percent) and
`--mass 83` for your rider-plus-bike mass (20–300 kg), and `--weight 75` for your own weight
without the bike (20 kg up to that mass), from which the others see your W/kg. Trainer, sensor and shifter selection
works as under **Ride** above. `--offline` prevents route-preparation downloads; it does not
disable peer networking or STUN. The discovery flags and firewall advice under
**Check group-ride networking** apply here too. There is no automatic router forwarding or
relay fallback. A failed direct connection may require LAN mode, public IPv6 or another
network.

For a local trial, use two terminals with the same GPX and add `--loopback --fake --offline`
to both commands. For a ride on one local network, both riders use `--lan --no-stun`.
The app also offers [Group Rides and voice](https://github.com/ORQWA/ORQWA/wiki/Group-rides),
with automatic course/workout downloads. This CLI workflow still uses a shared local GPX.

## Voice chat

Add `--voice` to the group command on each computer that wants to listen:

```sh
./orqwa-cli ride-together --route shared.gpx --name Anna --voice
./orqwa-cli ride-together --route shared.gpx --name Ben --voice --join 'orqwa:…'
```

Wait for **Voice ready; microphone muted**. **Use headphones:** speaker echo cancellation
and automatic background-noise removal are not available. Voice works while waiting in the
lobby as well as during the ride. Type commands and press Enter:

| Command | Effect |
|---|---|
| `mic on` | Open the microphone and transmit to the group |
| `mic off` | Stop microphone transmission and close capture |
| `deafen` | Silence all group speech and mute your microphone |
| `undeafen` | Listen again; the microphone stays muted |
| `mute 2` / `unmute 2` | Silence/restore that rider locally; voice rider IDs print when people join |
| `volume 0.5` | Set voice volume from 0 to 1; default 0.6 |
| `q` or Ctrl+C | Leave, close voice and save your own activity |

The microphone starts **off**, including when `--voice` is present. It opens only after
`mic on`, which may ask for OS microphone permission. Check the terminal/CLI's microphone
access in macOS or Windows privacy settings if it fails. Ordinary rides and group commands
without `--voice` do not open audio devices.

To choose a headset or microphone, run `./orqwa-cli voice-devices`, copy the appropriate
device ID, then add `--voice-input 'ID'` and/or `--voice-output 'ID'`. Otherwise the OS default
devices are used. If a device disconnects or voice stops, the local ride keeps running.
Check the chosen device and permissions before the next group session. If the CLI cannot
start on Linux because `libasound.so.2` is missing, install your distribution's ALSA runtime.

Voice goes through the ride host over the existing encrypted connections. It contacts no
voice service and needs no extra firewall ports or router forwarding. The host forwards
speech even without enabling local listening. **The host can access forwarded speech, and
any admitted rider who opts into voice can listen.** Share invites only with intended riders.
ORQWA does not record, transcribe, upload or put voice into FIT activities.

Voice ends if the host leaves; the local ride continues. Speech may break up under congestion:
try headphones, a stable network and less competing traffic, especially on the host's upload.
Everyone needs the same build. After updating from an older group build, create fresh invite
and reply codes.

## Ride a workout

```sh
./orqwa-cli ride --power 200 --hr                         # hold 200 W
./orqwa-cli ride --hr-zone 3 --hr --max-hr 190 --ftp 250  # hold heart-rate zone 3
./orqwa-cli ride --workout my.zwo --ftp 250             # a structured workout
```

`./orqwa-cli workout builtins` lists the built-in workouts. Other options: `--hr-target 140`,
`--min-power`, `--max-power` and `--workout file.zwo` (ZWO, ERG, MRC or FIT).

## Check virtual gears

```sh
./orqwa-cli gear-check --trainer kickr --gears 50x14
```

Rides a flat road in virtual gears and shows each second whether the trainer brakes as the gear
asks. `u` / `d` shift, a number jumps to that gear, `g 4` sets a 4 % road, `q` quits.

To check a shifter without a trainer, let `--fake` stand in for it; the gear changes as you
press the shifter's buttons, and each device prints its battery level (`battery 80 %`) when
it connects and whenever it changes:

```sh
RUST_LOG=orqwa_devices=debug ./orqwa-cli gear-check --fake --controller "Zwift Click v2"
```

<details>
<summary>Reading the output</summary>

```text
gear 24 5.50  sent +0.0 % Crr 0.0062 Cw 0.72 |  420 W  91 rpm  41.0 km/h | felt 3.57 (real 3.57) | expect 1114 W, ungeared 327 W | virtual 49.3 km/h = 4.29
```

| Part | Meaning |
|---|---|
| `gear 24 5.50` | Virtual gear and its ratio |
| `sent …` | Gradient, rolling resistance and wind sent to the trainer |
| `felt … (real …)` | The ratio the trainer turns in; should match the real gear |
| `expect … W` | What the trainer should brake at |
| `ungeared … W` | What it would brake without the gear |

If the power stays near `ungeared`, the trainer ignores rolling resistance and wind, so gears
only work on gradients.

</details>

## Check a video

```sh
./orqwa-cli video my-ride.mp4
```

Tells you whether a [video course](https://github.com/ORQWA/ORQWA/wiki/Video-courses) keeps up
on this computer.

## Sample rides

```sh
./orqwa-cli sample-rides --weeks 8
```

Fills the active rider's history with made-up rides, e.g. to try the
[Analysis](https://github.com/ORQWA/ORQWA/wiki/Analysis) tab. Delete them afterwards.

Set `RUST_LOG=debug` for protocol details. If the trainer drops out, the CLI reconnects by
itself.
