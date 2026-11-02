# Group Rides

Ride a 3D course or a structured workout with up to **eight riders**, including the host.
Everyone needs the same ORQWA build. Exchange fresh codes after updating.

![Create or join a ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/home-en.png)

## Who should create the ride

Friends connect to the organizer's computer, so its internet connection must accept them.
**Do not create a ride, or accept organizer duties, behind carrier-grade NAT (CGNAT)**,
where your provider shares one public IPv4 address among many customers: friends cannot
reach you from other homes. Mobile and hotspot connections almost always use it. You can
still join a ride from behind CGNAT; let a friend without it create the ride. A ride on
**Same home Wi-Fi** is not affected.

To check, open your router's status page and note its **internet (WAN) IPv4 address**. Then
open [test-ipv6.com](https://test-ipv6.com/), run by the non-profit APNIC Labs, and compare it
with the public IPv4 address shown there. You are behind CGNAT if the router's address lies
between `100.64.0.0` and `100.127.255.255`, or if the two differ and you have no second
router of your own. Some providers give you a public IPv4 address on request.

After you create a ride, ORQWA also warns under **Invite friends** when its own address
lookup suggests that friends at other homes probably cannot reach you; **How to check**
opens this section. A friend offered organizer duties sees the same warning before accepting.
No warning does not guarantee a connection: a firewall can still block it.

## Start a ride and invite friends

1. Open **Group Rides** and press **Create a ride**. Choose where everyone will ride in the
   popup, then press **Create ride**. **Separate homes** is for meeting friends online,
   even though each of you is riding at home. Use **Same home Wi-Fi** when everyone shares
   one Wi-Fi or router, or **Some together, some elsewhere** for a mixture.
2. Under **Invite friends**, press **Copy invitation** and send it privately to your friends.
3. Each friend sends you a join request. Press **Add a friend…**, paste their request and
   press **Add friend**. Requests expire after one minute; ask them to try again if needed.
4. Under **What are we riding?**, choose a **course**, a **workout**, or both. Check the
   course's map, elevation and distance, and the workout's power chart and duration.
   Press **Use this activity** to share your choice. Everyone gets a copy automatically.

![Choosing a course and workout](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/lobby-en.png)

Video courses are excluded. The workout picker contains structured workouts from your
library and plan. **Free ride · no workout** lets everyone pedal at their own pace on a course;
**No course · workout only** runs just the structured workout.

You can select the activity before or after others join. Changing it clears everyone's
readiness. The cross beside a friend's name removes them from the group.

### Choose how the group stays together

The organizer can change two settings before starting. Both are on initially:

- **Drafting** saves effort when you ride close behind another group rider.
- **Keep together** gently helps riders catch the organizer and slows riders who get ahead.
  Keep pedaling for the help to apply; it does not pedal for you.

Everyone sees the same settings. Changing either clears readiness, so everyone confirms
again; the downloaded activity stays ready. The settings lock when the countdown starts.
Turn both off for an unassisted ride.

If either setting is on, the summary labels the ride **Assisted group ride**. Your measured
power and workout targets stay your own, and the ride counts for training and power records.
It does not set course or climb speed records, even if you leave the group partway through.

## Join and get ready

1. Open **Group Rides**, press **Join a ride…**, paste the invitation and press **Continue**.
   Choose where the group is riding in the popup, then press **Join ride**. For invitations
   that include home-network connections, choose a home-network option explicitly.
   **Back** returns to the invitation without losing what you pasted.
2. Press **Copy join request**, send it privately to the organizer and keep the page open.
   They add your request to let you in. If the request expires, repeat with a fresh invitation.
3. The selected course and workout download automatically from the host. Stay in the lobby
   while preparation finishes: a spinner turns and a bar shows how far your world is built,
   and the previews show your received activity when it is ready. **Your group** shows how
   far everyone else has got, e.g. *Downloading · 40 %* or *Building the world · 70 %*,
   until they are ready. If the course is already in your **Courses**, for example because
   the organizer sent you its `.tqc` beforehand, ORQWA uses your copy, whatever you named
   it, and downloads nothing.
4. Press **Connect your trainer…** if needed, return to **Group Rides**, then press **I'm ready**.
   The host presses **Start group ride** once everyone is ready; the countdown lasts five seconds.

Received courses stay in **Courses**, and received workouts stay in **Workouts**, so a later
ride with them downloads nothing. A received course that has changed since, e.g. by taking
your region's map detail, stays as it is; the new download is saved next to it.
If a transfer fails, use **Retry download**; if the host's own selection fails, the host
selects it again. A failed download does not replace a library file.

Group download and voice errors use the same **Technical details** and **Dismiss** controls
as the rest of ORQWA, at the bottom right. Expand the details for the original device or
storage error. Dismissing the message does not leave the group or cancel a retry.
If a download and voice both fail, **Retry download** remains available independently of voice.

![Group errors with Technical details and Dismiss](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/errors-en.png)

### Join friends who are already riding

Use the same invitation and join-request steps. The organizer opens **Group Rides** during
the ride and presses **Add a friend…** to admit your request. The course and workout download
and prepare while everyone else keeps riding.

Connect your trainer, then press **Join ride now**. You enter near the organizer at their
current workout step, using your own FTP. Your time and recorded distance start from zero;
the skipped part is not added to your recording and cannot set course or climb speed records.
Entire climbs you ride after entry remain eligible when assistance is off.
If the organizer has paused their own ride or is not riding yet, wait for them to ride and
try again. A pause of the shared workout still lets you enter and pedal freely.

![Ready to join an ongoing ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/late-join-en.png)

Late entry follows the current group workout step, including when the organizer has paused
the workout for everyone. After an organizer change, ask the new organizer for a fresh invitation.

## Follow a shared workout

The organizer opens **Group Rides** during the ride to control the workout for everyone:

- **Pause workout for everyone** holds the current step and releases workout resistance.
  You can pedal freely and keep recording your own ride.
- **Resume workout for everyone** continues the shared step.
- **Next step for everyone** skips to the next part for the group, including while the
  workout is paused. The organizer's normal skip-step key or shifter action does the same.

![Shared workout controls](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/workout-timing-en.png)

Workout targets still use your own FTP and intensity. Press **I** / **L** for 5 % more or less
intensity, or use your assigned shifter controls; these changes affect only you.
The selected plan stays fixed while you are in the group; its replacement controls are hidden
in Ride settings. Open **Group Rides** for shared workout controls.

The ride's normal **Pause** button, key and shifter action remain your personal safety pause:
your recording and virtual rider stop, and your trainer is freed. Friends keep going.
When you resume, your workout follows the current group step; skipped time and distance are
not added to your recording.

Leaving the group lets your workout continue independently from the step reached; so does a
lost connection while it reconnects, and once back the workout follows the group's current
step again. If the shared workout was paused, it returns to independent timing.

## During the ride

### Let a friend organize

The current organizer can open **Group Rides**, press **Change organizer…** and choose a friend
who has prepared and joined the ride. That friend hears a chime and sees the request above the
ride's control bar, with any warning about reaching them, and chooses **Accept organizer
duties** or **Decline** right there; their ride goes on meanwhile. Accept only if you want to
control the shared workout and welcome new riders. The group connects automatically; nobody
needs to paste another join request for this change.

Accepting shares connection addresses within this group. Your existing connection settings
still apply: handing over does not enable local-network access or automatic discovery if
you had disabled them. Everyone must be able to connect directly to the new organizer:
do not accept from behind CGNAT ([Who should create the ride](https://github.com/ORQWA/ORQWA/wiki/Group-rides#who-should-create-the-ride)).
Keep riding while the change connects. Workout controls and new invitations wait briefly.
The current organizer or the chosen friend can press **Cancel organizer change** before
it finishes. If connecting fails or times out, the current organizer keeps the ride.

![The request to organize the ride, over the ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/handover-offer.jpg)

When the change finishes, **Organizer** moves to the new person's name. Your course position,
workout step, personal intensity and recording continue. Voice reconnects with the microphone
off; enable **Microphone on** again when you want to speak. Listening volume, device choices
and individual mutes stay yours. The new organizer can hear and forward group voice.
Ask the new organizer for a fresh invitation when inviting more friends; old invitations end.

If the organizer's connection is lost, ORQWA reconnects for up to five minutes while the
organizer's ORQWA stays open. Otherwise group networking and voice end while your local ride
continues. Choose a new organizer before leaving if you want the group to continue.

### See and leave your group

On a course, friends appear on the road as the rider they chose in their profile, with their
name, power and W/kg above them, and as colored dots on the map and elevation profile. The
**Group Rides** panel beside the map shows each rider's power and W/kg and how far ahead or
behind they are. It also appears during a workout without a course. A rider whose connection
stops disappears after a short gap; **No signal** in the participant list means their
position is no longer updating. Assistance from a missing rider stops too.
In a small window or a full group, scroll the right-hand panels to see every rider.

![Group riders and distance gaps](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/riders.jpg)

Press the **Group Rides** icon, two riders, in the control bar at the bottom left of the ride
view for the participant list, shared settings, voice controls and **Leave group**. The icon
shows while you are in a group. Leaving or losing the group does not finish, discard or save
your local ride; use the normal ride controls when you want to finish and save. Each rider
records only their own activity and heart rate.

The group sees your name, the rider you chose, your weight and your bike's, and while riding
your distance, speed, power and cadence. Your heart rate stays on your computer.

### If your connection drops

If your connection to the organizer is lost, ORQWA reconnects by itself for up to five
minutes, without new codes. **Group Rides** shows *Connection lost. Reconnecting…* with the
time left; press **Reconnect now** to try at once, for example when your Wi-Fi is back. Your
ride, recording and workout go on meanwhile, and your microphone turns off: enable
**Microphone on** again once reconnected. Friends see *Reconnecting…* beside your name.
Before the start, the organizer waits for you or removes you from the group.

Once back, you keep your place in the group and what you received stays ready; a download
the drop interrupted starts again. A shared workout continues at the group's current step.
**Leave group** gives your place up at once. After five minutes the group connection ends and
your local ride continues alone.

## Voice

Open **Voice chat** and enable **Join voice chat** to listen. Use headphones. Enable
**Microphone on** when you want to speak. Joining voice starts with the microphone **off**.
**Mute all sound** stops both
listening and microphone transmission; turning it off leaves the microphone muted.
**Mute** beside a friend silences them only on your computer. The slider sets voice volume.

When checking a new setup, first join voice on both computers with both microphones off.
Then turn **Microphone on** on one computer and speak while the other listens. Check the other
microphone separately before enabling both for conversation.

Open **Audio settings…** to choose a microphone or speakers, including during voice chat.
An active voice connection restarts automatically with the microphone off; enable
**Microphone on** again when you want to speak. Volume and individual rider mutes are kept.

Choose **Test microphone** in **Audio settings…**, then speak and watch the level bar and
**Voice detected** indicator. After the check, its result stays visible; **No voice detected**
means you should check the selected microphone and its input level in the system settings.
The indicator estimates speech activity, so other sounds can also trigger it. This
tests your selected microphone for ten seconds on your computer only: you will not hear your
own voice, and friends hear none of the test. **Stop microphone test** or closing the dialog
ends it early. Voice chat pauses during the test; if you had joined it, listening returns
afterwards with your microphone off. Turn **Microphone on** again when ready to speak.

Under **Speakers**, choose the output, adjust **Voice volume** and press **Test speakers**.
Listen for two short tones. The test stops after two seconds; **Stop speaker test** or closing
the dialog ends it earlier. It keeps the microphone off and needs no microphone permission.
Microphone and speaker tests run one at a time. Voice chat pauses during either test and
returns microphone-off if you had already joined. If you hear nothing, check the selected
output and the system's output volume too.

![Speaker check](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/speakers-test-en.png)

**Prevent speaker echo** is on by default. While a friend is speaking, your microphone sends
silence, including a brief pause afterwards, so their voice is not sent back through your
speakers. Steady background noise such as a fan does not count as speaking, so a noisy room
at one end does not keep anyone else quiet. Take turns speaking in this mode. When everyone uses headphones, turn it off for
simultaneous conversation. If you hear your own voice, ask the other riders to enable it or
use headphones; also check that your OS is not monitoring its own microphone.

![Local microphone test and speaker echo setting](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/audio-test-en.png)

The OS defaults work without choosing devices. If a device disconnects, choose an available
device and enable **Join voice chat** again if it stopped.
Bluetooth headphones can briefly change audio quality or go quiet when their microphone opens.
ORQWA rebuilds streams whose sample rate changes, keeping your voice settings. If this keeps
failing, choose the computer's microphone with the headphones as speakers, then join voice again.
Voice failure does not stop riding.

Brief audio dropouts should recover with current speech without leaving and rejoining voice.
Keep riding and check that both computers still show the participants. If a friend disappears
just after **Join voice chat**, leave the microphone off and check
**Technical details** on both computers before leaving the group. If you started ORQWA from
a terminal, also keep the **group networking failed** message. When reporting the problem,
include both computers' operating systems, ORQWA build IDs, selected devices and whether it
began while listening or after enabling **Microphone on**. A disconnected
organizer or friend is removed from your live participant list; your local ride can continue.

Windows or Android may require microphone permission. On Android, approve the request,
then try **Test microphone** or **Microphone on** again. If access was denied, allow it in the system's app permissions.
Speaker echo prevention pauses outgoing speech; it is not acoustic echo cancellation.
There is no automatic noise suppression in this version.

The host forwards voice and **can hear/access it**. Any admitted participant who enables voice
can listen. ORQWA does not record, transcribe, upload or include speech in FIT files.

### macOS microphone permission

In ORQWA, choose **Audio settings… → Test microphone**, or join voice and turn **Microphone on**.
The first attempt asks macOS for microphone access. Choose **Allow**, then try the microphone
action again when ready. Approving access does not automatically start a test or unmute you.
Listening to friends and **Test speakers** need no microphone permission.

ORQWA appears in **System Settings → Privacy & Security → Microphone** after it requests access.
If ORQWA is missing there, run the updated downloaded **ORQWA.app**, then choose **Test microphone**
to trigger the request. Opening Audio settings alone does not trigger it.
If you previously denied access, enable ORQWA in that macOS list and restart the app.
If macOS restricts access through a managed device policy, ask the device administrator.

![Microphone permission recovery in Audio settings](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/macos-microphone-en.png)

### Linux audio and headsets

Connect a Bluetooth headset in your desktop's Bluetooth settings first. In the desktop's
**Sound** settings, select it as the output and choose the microphone you want to use.
In ORQWA's **Audio settings…**, choose **Default speakers** and **Default microphone**, then
try **Test speakers** and **Test microphone** before enabling voice.

The device list may show **PipeWire** or **PulseAudio** routes and sound-card names instead
of the headset's name. Those desktop audio routes use the devices selected in your system's
Sound settings. If the headset works in other desktop apps, keep ORQWA on the defaults rather
than choosing a raw sound-card entry. Use the computer's microphone if enabling the headset's
microphone reduces playback quality or its microphone is unavailable in the selected profile.

Pair audio headsets through the desktop, not ORQWA's **Devices** tab, which finds trainers,
sensors and shifters. If that tab reports **no Bluetooth adapter found**, follow
[Linux Bluetooth troubleshooting](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#linux-bluetooth).

## Connection troubleshooting and privacy

The connection popup appears when creating a ride and after pasting an invitation. It explains
each choice before any group connection or address lookup starts. **Cancel** creates no ride;
**Back** when joining keeps the invitation so you can change your choice.

- **Separate homes** is the usual choice when meeting friends online. Each rider uses their
  own home internet connection; connections to home-network addresses stay disabled.
- **Same home Wi-Fi** is for everyone connected to one Wi-Fi or router. It allows home-network
  connections and needs no public internet address lookup. Both organizer and joining riders
  choose this for a ride together in one home.
- **Some together, some elsewhere** allows home-network and internet connections for a group
  with both kinds of riders.

![Choose how the group connects](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/connection-create-en.png)

Under **More connection options**, **Find my internet address automatically** helps friends
in other homes reach you. It contacts the listed public lookup services without sending
ride data or voice to them. Leave it on unless you know you can connect without that lookup.
It is not used for **Same home Wi-Fi**. Opening or cancelling the popup contacts no service.

Codes reveal names and connection addresses, so exchange them privately and admit only
people you intended to invite. Do not post codes publicly. A join request works only from
the computer that created it: someone who copies it still cannot take your place. Send the
invitation through a messenger you trust, so nobody can swap it for their own on the way.
No group account or third-party voice service is needed.

Allow ORQWA's incoming and outgoing **UDP** traffic in your firewall. Group content and voice
use the group connections, without an extra voice port. Public discovery uses the servers in
[When ORQWA needs the internet](https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet).
Switching discovery off avoids those servers. Merely opening the tab starts no networking.

Some home, guest, VPN and mobile networks cannot make a direct connection. There is no relay
fallback or automatic router forwarding. If nobody can join you, check whether you are behind
CGNAT ([Who should create the ride](https://github.com/ORQWA/ORQWA/wiki/Group-rides#who-should-create-the-ride))
and let a friend without it create the ride. Check both riders' network settings and firewall,
then try a different network. On one home network, both riders choose **Same home Wi-Fi**.
After admission failure, leave the lobby and start again with fresh codes.
