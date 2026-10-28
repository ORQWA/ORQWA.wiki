# Group rides

Ride a 3D course or a structured workout with up to **eight riders**, including the host.
Everyone needs the same ORQWA build. Exchange fresh codes after updating.

![The group lobby](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/lobby-en.png)

The private code is shortened in this picture.

## Create a lobby

1. Open **Group rides**. Leave **Use public address discovery (STUN)** on for an internet
   ride. On the same home network, enable **Allow local network peers**; you can switch
   public discovery off when everyone is on that network.
2. Press **Create lobby**, then **Copy private code**. Send the invitation through a private
   channel to each intended participant.
3. Each participant sends you a reply code. Paste one into the host's reply field and press
   **Admit rider**. They must complete admission within one minute of generating their reply;
   if it expires, exchange fresh codes.
4. Choose a **course**, a **workout**, or both, then press **Select activity**. Video courses
   are excluded. The workout picker contains structured workouts from your library and plan.

You can select the activity before or after others join. Changing it clears everyone's
readiness. **Remove** disconnects an unavailable participant so they do not hold up the start.

## Join and get ready

1. Paste the host's invitation into **Group rides**, choose the appropriate network options
   and press **Join lobby**.
2. Copy your private reply and send it to the host. Wait for admission.
3. The selected course and workout download automatically from the host. Stay in the lobby
   while the download and local course preparation finish. You can visit **Devices** meanwhile.
4. Connect your trainer under **Devices**, return to **Group rides**, then press **Ready**.
   The host presses **Start group ride** once everyone is ready; the countdown lasts five seconds.

Received courses stay in **Courses**, and received workouts stay in **Workouts** for later
rides. Identical content is reused. If a transfer fails, use **Retry download**; if the host's
own selection fails, the host selects it again. A failed download does not replace a library file.

Join before the countdown: joining during a ride is not available yet. The host remains the
host for this ride. Everyone starts the workout together, using their own FTP and intensity;
pause/resume and step skips currently remain personal.

## During the ride

Press **Group rides** in the ride view for the participant list, distance gaps, voice controls
and **Leave group**. Leaving or losing the group does not finish, discard or save your local
ride; use the normal ride controls when you want to finish and save. Each rider records only
their own activity and heart rate.

## Voice

Use headphones. Enable **Voice chat** to listen, then explicitly enable **Microphone** when
you want to speak. Enabling voice starts with the microphone **off**. **Deafen** stops both
listening and microphone transmission; turning it off leaves the microphone muted.
**Mute locally** silences one participant only on your computer. The slider sets voice volume.

To change devices, switch voice off, press **Refresh audio devices**, choose the microphone
and speakers, then enable voice again. The OS defaults work without refreshing the list.
If a device disconnects, turn voice off and choose an available device before enabling it again.
Voice failure does not stop riding.

macOS, Windows or Android may require microphone permission. On Android, approve the request,
then enable **Microphone** again. If access was denied, allow it in the system's app permissions.
There is no echo cancellation or automatic noise suppression in this version.

The host forwards voice and **can hear/access it**. Any admitted participant who enables voice
can listen. ORQWA does not record, transcribe, upload or include speech in FIT files.

## Connection troubleshooting and privacy

Codes reveal connection addresses; replies contain secret admission credentials. Exchange
them privately and admit only people you intended to invite. Do not post codes publicly.
No group account or third-party voice service is needed.

Allow ORQWA's incoming and outgoing **UDP** traffic in your firewall. Group content and voice
use the group connections, without an extra voice port. Public discovery uses the servers in
[When ORQWA needs the internet](https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet).
Switching discovery off avoids those servers. Merely opening the tab starts no networking.

Some home, guest, VPN and mobile networks cannot make a direct connection. There is no relay
fallback or automatic router forwarding. Check both riders' network settings and firewall,
then try a different network. On one LAN, both riders need to allow local network peers.
After admission failure, leave the lobby and start again with fresh codes.
