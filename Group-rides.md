# Group rides

Ride a 3D course or a structured workout with up to **eight riders**, including the host.
Everyone needs the same ORQWA version; exchange fresh codes after updating.

![The group lobby](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/lobby-en.png)

The private code is shortened in this picture.

## Create a lobby

1. Open **Group rides**. Leave **Use public address discovery (STUN)** on for a ride with
   friends at other homes. If everyone is on the same home network, enable **Allow local
   network peers**; you can then switch public discovery off.
2. Press **Create lobby**, then **Copy private code**, and send it privately to each friend.
3. Each friend sends you a reply code. Paste it into the reply field and press **Admit rider**
   within one minute of them creating it; if it expires, exchange fresh codes.
4. Choose a **course**, a **workout**, or both, then press **Select activity**. Video courses
   are excluded. The workout picker contains structured workouts from your library and plan.

You can select the activity before or after others join. Changing it clears everyone's
readiness. **Remove** disconnects a friend who is not coming, so they do not hold up the start.

## Join and get ready

1. Paste the host's invitation into **Group rides**, choose the network options as the host
   did and press **Join lobby**.
2. Copy your private reply and send it privately to the host. Wait to be admitted.
3. The selected course and workout download automatically from the host. Stay in the lobby
   while they download and the course is prepared. You can visit **Devices** meanwhile.
4. Connect your trainer under **Devices**, return to **Group rides**, then press **Ready**.
   The host presses **Start group ride** once everyone is ready; the countdown lasts five seconds.

Received courses stay in **Courses**, and received workouts in **Workouts**, so a later ride
with them downloads nothing. If a transfer fails, use **Retry download**; if the host's own
selection fails, the host selects it again.

Join before the countdown: joining during a ride is not available yet. The host stays the host
for the whole ride. Everyone starts the workout together, each with their own FTP and
intensity; pausing and skipping steps stay personal.

## During the ride

Press **Group rides** in the ride view for the participant list, distance gaps, voice controls
and **Leave group**. Leaving or losing the group does not finish, discard or save your local
ride; use the normal ride controls when you want to finish and save. Each rider records only
their own activity and heart rate.

## Voice

Use headphones: ORQWA does not cancel speaker echo or remove background noise. Enable
**Voice chat** to listen, then enable **Microphone** when you want to speak; voice starts with
the microphone **off**. **Deafen** stops both listening and your microphone; turning it off
leaves the microphone muted. **Mute locally** silences one participant only on your computer.
The slider sets voice volume.

To change devices, switch voice off, press **Refresh audio devices**, choose the microphone
and speakers, then enable voice again. The system's default devices work without choosing.
If a device disconnects, turn voice off and choose an available device before enabling it again.
Voice failure does not stop riding.

macOS, Windows or Android may ask for microphone permission. On Android, approve the request,
then enable **Microphone** again. If access was denied, allow it in the system's app permissions.

Speech goes through the host, who can hear it, as can every rider who turns voice chat on.
ORQWA does not record, transcribe or upload speech, nor put it into FIT files.

## Connection troubleshooting and privacy

Codes reveal your name and connection addresses and let people in: exchange them privately,
do not post them publicly, and admit only friends you invited. No account is needed.

Allow ORQWA's **UDP** traffic, incoming and outgoing, in your firewall; voice needs no extra
port. Public discovery contacts the servers listed in
[When ORQWA needs the internet](https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet);
switching it off avoids them.

Some home, guest, VPN and mobile networks cannot connect riders directly. Check both riders'
network settings and firewall, then try a different network. On one home network, both riders
enable **Allow local network peers**. If admitting fails, leave the lobby and start again with
fresh codes.
