# Group Rides

Ride a 3D course or a structured workout with up to **eight riders**, including the host.
Everyone needs the same ORQWA version; exchange fresh codes after updating.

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

After you create a ride, ORQWA warns under **Invite friends** if friends at other homes
probably cannot reach you; **How to check** opens this section. A friend asked to organize
sees the same warning before accepting. No warning does not guarantee a connection: a
firewall can still block it.

## Start a ride and invite friends

1. Open **Group Rides** and press **Create a ride**. Choose where everyone will ride in the
   popup, then press **Create ride**. **Separate homes** is for meeting friends online,
   even though each of you is riding at home. Use **Same home Wi-Fi** when everyone shares
   one Wi-Fi or router, or **Some together, some elsewhere** for a mixture. Your friends
   connect the way you choose, so they are not asked.
2. Under **Invite friends**, press **Copy** and send the invitation to your friends by chat,
   email or text message; ORQWA does not send it for you. One invitation is for everyone.
   **Show QR code** shows it for your phone's camera, to send it on from there.
3. Each friend sends you back a reply. Under **Your group**, paste it into the field of the
   empty seat, marked with a person and a small plus, and press **Add**. A whole message with the reply in it works too. The friend shows
   as **Connecting…** until they are in, and the next empty seat appears. A reply works for one
   minute; if it is too late, ask your friend for a new one.

   ![Inviting friends and adding their replies](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/invite-en.png)

4. Under **What are we riding?**, choose a **course**, a **workout**, or both. Check the
   course's map, elevation and distance, and the workout's power chart and duration. Your
   friends see the same preview while you choose, so you can talk it over before deciding.
   Press **Share with the group** to share your choice. Everyone gets a copy automatically.

![Choosing a course and workout](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/lobby-en.png)

Video courses are excluded. The workout picker contains structured workouts from your
library and plan. **Free ride · no workout** lets everyone pedal at their own pace on a course;
**No course · workout only** runs just the structured workout.

You can select the activity before or after others join. Changing it clears everyone's
readiness. The red bin beside a friend removes them from the group.

### Choose how the group stays together

The organizer can change two settings before starting. Both are on initially:

- **Drafting** saves effort when you ride close behind another group rider.
- **Keep together** gently helps riders catch the group and slows riders pulling ahead,
  including the organizer. Near the group you can ride without help or braking. Keep
  pedaling for it to apply; it does not pedal for you. Stopped or disconnected riders do
  not hold the group back, and changes in help or braking are gradual.

Everyone sees the same settings. Changing either clears readiness, so everyone confirms
again; the downloaded activity stays ready. The settings lock when the countdown starts.
Turn both off for an unassisted ride.

If either setting is on, the summary labels the ride **Assisted group ride**. Your measured
power and workout targets stay your own, and the ride counts for training and power records.
It does not set course or climb speed records, even if you leave the group partway through.

## Join and get ready

1. Open **Group Rides**, paste the invitation into the field under **Join friends** and press
   **Join**. ORQWA connects the way the organizer chose, and the next page names it, e.g.
   *Alex chose Same home Wi-Fi*.
2. Press **Copy** and send the reply to the organizer by chat, email or text message, or
   **Show QR code** to send it from your phone. Keep the page open: it counts down the minute
   the organizer has to add you. If they did not make it, press **New reply** and send that;
   the same invitation still works.

   ![Sending your reply and waiting to be added](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/joining-en.png)

3. While the organizer chooses, the left of the page says so, then **Course preview** and
   **Workout preview** show what they are looking at: the course's map, elevation and
   distance, and the workout's power chart and duration. Nothing downloads until they share it.
4. The shared course and workout download automatically from the host. Stay in the lobby
   while they are prepared: a bar shows how far your world is built, and the previews show
   your activity when it is ready. **Your group** shows how far everyone else has got, e.g.
   *Downloading · 40 %* or *Building the world · 70 %*. If the course is already in your
   **Courses**, for example because the organizer sent you its `.oqc` beforehand, ORQWA uses
   your copy, whatever you named it, and downloads nothing.
5. Press **Connect your trainer** under **Your group** if needed. Once your ride is prepared,
   press **I'm ready** beside your name. It turns into a green **Ready**, like your friends'
   once they are ready; pressing it again takes it back. The organizer presses **Start group
   ride** once every row says **Ready**. The countdown lasts five seconds.

![A friend sees what the organizer is choosing](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/preview-en.png)

Received courses stay in **Courses**, and received workouts in **Workouts**, so a later ride
with them downloads nothing. If you have changed a received course since, for example by
adding your region's map detail, a new download is saved next to it. If a transfer fails,
use **Retry download**; if the host's own selection fails, the host selects it again.

### Join friends who are already riding

Use the same invitation and reply. The organizer opens **Group Rides** during the ride and
pastes your reply into the empty seat. The course and workout download and prepare while
everyone else keeps riding.

Connect your trainer, then press **Join ride now**. You enter near the organizer at the
group's current workout step, using your own FTP. Your time and distance start from zero; the
part you missed is not added to your recording and cannot set course or climb speed records.
If the organizer has paused their own ride or is not riding yet, wait for them to ride and
try again.

![Ready to join an ongoing ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/late-join-en.png)

After an organizer change, ask the new organizer for a fresh invitation.

## Follow a shared workout

The organizer opens **Group Rides** during the ride to control the workout for everyone:

- **Pause workout for everyone** holds the current step and releases workout resistance.
  You can pedal freely and keep recording your own ride.
- **Resume workout for everyone** continues the shared step.
- **Next step for everyone** skips to the next part for the group, including while the
  workout is paused. The organizer's normal skip-step key or shifter action does the same.

![Shared workout and end course controls](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/workout-timing-en.png)

Workout targets still use your own FTP and intensity. Press **I** / **L** for 5 % more or less
intensity, or use your shifter controls; these changes affect only you. While you are in the
group, the workout cannot be swapped in Ride settings.

The ride's normal **Pause** stays your personal safety pause: your recording stops and your
trainer is freed while friends keep going. When you resume, your workout follows the group's
current step.

If you leave the group, your workout continues on its own from the step reached. If your
connection drops, it also continues on its own, and follows the group's step again once you
are back.

## During the ride

### Let a friend organize

The current organizer can open **Group Rides**, press **Change organizer…** and choose a friend
who has prepared and joined the ride. That friend hears a chime and sees the request above the
ride's control bar, with any warning about reaching them, and chooses **Accept organizer
duties** or **Decline**; their ride goes on meanwhile. Accept only if you want to control the
shared workout and welcome new riders, and not from behind CGNAT
([Who should create the ride](https://github.com/ORQWA/ORQWA/wiki/Group-rides#who-should-create-the-ride)):
everyone must be able to connect to the new organizer. Nobody needs new codes for the change.

Keep riding while the change connects. Either of you can press **Cancel organizer change**
before it finishes; if it fails, the current organizer keeps the ride.

![The request to organize the ride, over the ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/handover-offer.jpg)

When the change finishes, **Organizer** moves to the new person's name. Your course position,
workout step, intensity and recording continue. Voice reconnects with the microphone on or
off as it was. The new organizer can hear group voice.
Ask the new organizer for a fresh invitation when inviting more friends; old invitations end.

### A fallback organizer

While you ride, ORQWA keeps a friend ready to take over as organizer if the organizer's
connection is lost. The organizer's ORQWA asks the first friend who joined and can be reached
by everyone: from other homes, or anyone in a ride on **Same home Wi-Fi**. That friend hears
a chime and sees **Stand in as organizer** or **Decline** above the ride's control bar. You
are asked once per group; on **Decline** the next friend is asked. **Fallback organizer**
then shows beside that name in the participant list. The organizer can press **Choose
fallback organizer…** to ask someone else.

If the organizer stays unreachable for about a minute, or leaves, the fallback takes over and
everyone rides on together. Course position, workout step and recordings continue, and voice
reconnects with the microphone as it was. The new organizer asks for the next fallback right away.
If the old organizer's ORQWA is still open when their connection returns, they rejoin as a
rider. Without a fallback, ORQWA reconnects to the organizer for up to five minutes while the
organizer's ORQWA stays open; otherwise the group ends and your own ride continues.

### End a course and ride again

The organizer can press **End course for everyone** under **Ride organizer**, in the lobby
during countdown or in the **Group Rides** window during a ride. Everyone returns to the
**Group Rides** lobby, and each rider's recorded effort is saved in **History**. Ending a
countdown before anyone rides creates no recording.

The group also returns to the lobby when the organizer finishes their course or workout,
or uses **Finish & save**. A workout on a course still lets you ride on to the course's finish.
Finishing your own ride as a participant does not end your friends' rides.

Everyone stays connected, including voice chat with each microphone as it was. The organizer
chooses and shares another course, workout or both. Everyone presses **I'm ready** again,
then the organizer starts a fresh countdown. You can ride the same activity again too;
new invitations, replies and a new lobby are unnecessary.

### See and leave your group

On a course, friends appear on the road as the rider they chose in their profile, with their
name, power and W/kg above them, and as colored dots on the map and elevation profile. The
**Group Rides** panel beside the map shows each rider's power and W/kg and how far ahead or
behind they are, also during a workout without a course. **No signal** beside a name means
that rider's position is no longer updating. In a small window or a full group, scroll the
right-hand panels to see every rider.

![Group riders and distance gaps](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/riders.jpg)

Press the **Group Rides** icon, two riders, in the control bar at the bottom left of the ride
view to open the group's window: the riders, shared settings and organizer on the left, voice
and the shared workout on the right, and **Leave group** at the bottom. Leaving or
losing the group does not finish, discard or save your own ride; finish and save it with the
normal ride controls. Each rider records only their own activity.

![The group's window during a ride](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/window.jpg)

The group sees your name, the rider you chose, your weight and your bike's, and while riding
your distance, speed, power and cadence. Your heart rate stays on your computer.

### If your connection drops

If your connection to the organizer is lost, ORQWA reconnects by itself for up to five
minutes, without new codes. **Group Rides** shows *Connection lost. Reconnecting…* with the
time left; press **Reconnect now** to try at once, for example when your Wi-Fi is back. Your
ride, recording and workout go on meanwhile; your microphone stays on or off as it was, and
friends hear you again once reconnected. They see *Reconnecting…* beside your name.
Before the start, the organizer waits for you or removes you from the group.

Once back, you keep your place in the group, and anything already downloaded stays ready.
**Leave group** gives your place up at once. After five minutes the group connection ends and
your own ride continues alone.

## Voice

Press **Join voice chat** in the **Voice chat** card. ORQWA asks every time you join:

1. **How are you listening?** Choose **Headphones** when you wear them: everyone can talk at
   the same time. Choose **Speakers** when friends come out of speakers: while a friend
   speaks, and briefly after, your microphone sends silence so their voice does not come back
   to them, so take turns speaking.
2. Check your sound. **Play test sound** plays two short tones through the headphones or
   speakers chosen; the slider sets your friends' volume. To talk right away, set
   **Microphone** to **On**, speak and watch the level bar show **Voice detected**; nobody
   hears you yet. With **Off** you only listen, and can turn the microphone on later.
3. Press **Join voice**.

![How are you listening?](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/voice-join-en.png)

![Checking the sound before joining](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/voice-check-en.png)

In voice, the card sets the **Volume**; **Mute all** silences your friends and your
microphone. **Audio devices…** asks again how you are listening,
then lets you choose another microphone or speakers; voice restarts with your microphone on or
off as it was. **Leave voice** stops voice chat.

If you plug in headphones or connect earbuds while in voice, your friends follow to them, and
ORQWA asks again whether you listen on **Headphones** or **Speakers**: in the voice card, or
over the ride while the group's window is closed.

![Asked again after plugging in headphones](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/voice-moved-ride.jpg)

Beside each rider in the participant list, a button shows their voice. A friend's speaker
turns green while they speak; click it to mute them on your computer only, and it is struck
through in red. Your own microphone turns green while friends hear you and is struck through
in red while off; click it to turn your microphone on or off. During a ride, the microphone button in the control bar
does the same, and **Voice chat** in the ride's settings sets the volume beside the wind and
bicycle sounds.

![The voice card and voice buttons in the lobby](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/voice-en.png)

Speech goes through the organizer, who can hear it, as can every rider who joins voice chat.
ORQWA does not record, transcribe or upload speech, nor put it into FIT files.

### If voice fails

If the level bar stays still, check the selected microphone and its input level in the system
settings. If you hear no tones, check the selected output and the system volume. If you hear
your own voice, ask the others to choose **Speakers** or use headphones, and check that your
system is not playing back its own microphone.

If a device disconnects, choose an available one under **Audio devices…**, or join voice again
if it stopped. Voice failure does not stop riding. Bluetooth headphones can sound worse or go
quiet when their microphone opens; if that keeps happening, use the computer's microphone with
the headphones as speakers, then join voice again.

Short dropouts recover by themselves. If a friend disappears from the participant list just
after joining voice, keep the microphone off and open **Technical details** on both computers;
include them, both operating systems and ORQWA versions in a bug report.

Windows and Android may ask for microphone permission. On Android, approve the request, then
turn the microphone on again. If access was denied, allow it in the system's app permissions.

### macOS microphone permission

The first time you set **Microphone** to **On**, or turn your microphone on in voice, macOS
asks for microphone access. Choose **Allow**, then try again. Listening to friends and
**Play test sound** need no microphone permission.

If you denied access before, enable ORQWA under **System Settings → Privacy & Security →
Microphone** and restart ORQWA. If ORQWA is missing from that list, start the downloaded
**ORQWA.app** and turn the microphone on to ask again. On a managed Mac, ask its
administrator.

![Microphone permission recovery while joining voice](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/macos-microphone-en.png)

### Linux audio and headsets

Connect a Bluetooth headset in your desktop's Bluetooth settings first, then select it as
the output and microphone in the desktop's **Sound** settings. When joining voice in ORQWA,
choose **Default speakers** and **Default microphone**, then try **Play test sound** and the
microphone before pressing **Join voice**.

The device list may show **PipeWire** or **PulseAudio** entries and sound-card names instead
of the headset's name; if the headset works in other apps, keep ORQWA on the defaults. Use the
computer's microphone if the headset's microphone makes playback worse or is unavailable.

Pair headsets through the desktop, not ORQWA's **Devices** tab, which finds trainers, sensors
and shifters. If that tab reports **no Bluetooth adapter found**, follow
[Linux Bluetooth troubleshooting](https://github.com/ORQWA/ORQWA/wiki/Devices-and-riding#linux-bluetooth).

## Connection troubleshooting and privacy

When you create a ride, ORQWA asks where everyone is riding:

- **Separate homes**, the usual choice, for friends riding at their own homes.
- **Same home Wi-Fi** when everyone shares one Wi-Fi or router.
- **Some together, some elsewhere** for a mixture of both.

**Cancel** creates no ride. The invitation carries your choice, and everyone who joins
connects that way; friends are not asked. If a friend cannot connect because the choice was
wrong, leave the ride and create a new one.

![Choose how the group connects](https://raw.githubusercontent.com/ORQWA/ORQWA/main/docs/images/groups/connection-create-en.png)

Under **More connection options**, leave **Find my internet address automatically** on unless
you know friends can reach you without it: it helps friends at other homes connect. Friends
who join follow this choice too. It is not used with **Same home Wi-Fi**.

To use your own STUN servers instead of the public ones shown, enter up to four under
**STUN servers**, as `name` or `name:port` and separated by commas, then create the ride.
ORQWA keeps them for this computer and also asks them when you join a friend's ride. Enter at least two, or ORQWA cannot tell whether
friends can reach you. Empty the field to use the public servers again.

Codes reveal your name and connection addresses: exchange them privately, through a messenger
you trust, never publicly, and add only friends you invited. No account is needed.

Allow ORQWA's **UDP** traffic, incoming and outgoing, in your firewall; voice needs no extra
port. The address lookup contacts the servers listed in
[When ORQWA needs the internet](https://github.com/ORQWA/ORQWA/wiki/Getting-started#when-orqwa-needs-the-internet),
or the STUN servers you entered; turning it off avoids them.

Some home, guest, VPN and mobile networks cannot connect riders directly. If nobody can join
you, check whether you are behind CGNAT
([Who should create the ride](https://github.com/ORQWA/ORQWA/wiki/Group-rides#who-should-create-the-ride))
and let a friend without it create the ride. Otherwise check both riders' firewalls, then try a
different network; on one home network, the organizer chooses **Same home Wi-Fi**. If adding a
friend fails, leave the ride and start again with fresh codes.
