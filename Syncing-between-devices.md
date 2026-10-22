# Syncing between devices

Your ride history, courses and rider settings can follow you between computers. Use an
external file-sync tool to synchronize ORQWA's **data folder** on each computer with the
same remote folder. ORQWA has no sync service or account of its own, and no data-folder
picker in the app. A sync client that lets you choose an existing local folder can use
ORQWA's folder directly; you do not need to move it into your usual cloud folder.

**You can leave ORQWA running while the sync client works, including during a ride.** Close
it when manually copying or moving its files during setup. Before using incoming data on
another computer, wait for both computers' sync clients to finish. Files arrive separately,
and an open screen or the rider settings already in use may still show their earlier values.

## Find the data folder

Start ORQWA once on each computer so its folder exists. In Finder, use **Go → Go to Folder**;
on Windows, paste the path into File Explorer's address bar.

| System | Data folder |
|---|---|
| macOS | `~/Library/Application Support/ORQWA` |
| Windows | `%APPDATA%\ORQWA` |
| Linux | `~/.local/share/orqwa`, or `$XDG_DATA_HOME/orqwa` when `XDG_DATA_HOME` is set |

These are the folders containing `profiles/`, `courses/` and `settings.toml`, not the app's
installation folder. An update from Torqa normally moves its data here; if that move failed,
ORQWA keeps using the old `Torqa` folder (`torqa` on Linux). Use the folder the app still uses.

## What follows you

The simplest setup synchronizes the whole data folder. You can also choose only the parts
you need if your sync tool supports exclusions.

| Data | Files inside the data folder | What to keep together |
|---|---|---|
| Ride history, records and analysis | `profiles/<rider>/rides/*.fit` and the matching `.json` files | Copy both files with their original names. The JSON keeps the ride's name, course, climb times and upload links as well as analysis data. A FIT alone can rebuild a summary, but cannot restore everything the JSON knew. |
| Rider settings | `profiles/<rider>/profile.toml` | Weight, FTP, zones, units, language, rider appearance, drivetrain, map style and default trainer difficulty. Keep the same rider folder on both computers. |
| HUD and overlay | `profiles/<rider>/hud.toml` and `overlay.toml` | The HUD layout and overlay position and size follow the rider. A different screen may need an adjustment. |
| Devices and controls | `profiles/<rider>/devices.toml` | Remembered devices, cadence source and button assignments. Different Bluetooth identifiers or different equipment may require selecting devices again. |
| Connected accounts | `profiles/<rider>/accounts.toml` | Upload connections, credentials and automatic-upload choices; see below if you prefer to keep these local. |
| Course library | `courses/` | Keep each `.tqc` and its accompanying video together. A video is not embedded in the course file and may take much longer to sync. |
| Imported workouts | `workouts/` | Workouts added to the library follow the data folder too. Built-in workouts already ship with each installation. |
| Shared preferences | `settings.toml` | The selected rider, ride-bar state and Courses view are shared too; these are not per-computer choices. |

`<rider>` means the existing folder name, not necessarily the rider's current display name.
Copy the profile rather than creating another rider with the same name on each computer:
ORQWA does not match or merge riders by name. If syncing only history, the destination still
needs a profile, and the rides must be in that rider's `rides/` folder.

### Keep account credentials local if preferred

`accounts.toml` contains **plaintext credentials**, including API keys and tokens. Syncing the
whole data folder sends these to your chosen sync service and the other computers. To keep
them local, exclude both `accounts.toml` and its temporary file `accounts.toml.part` on every
computer **before the first sync**, then connect your accounts separately through
[Uploading rides](https://github.com/ORQWA/ORQWA/wiki/Uploading-rides). In Nextcloud, add those
names under **Edit Ignored Files**, leaving the option allowing deletion unchecked.

An exclusion does not remove copies already uploaded to the server or downloaded elsewhere.
If the credentials have already synced, handle those copies separately.

## Set up folder sync

1. Use the same ORQWA version on both computers. Choose the computer whose profiles and
   history will be the starting point.
2. Close ORQWA while preparing the folders. Back up each computer's entire data folder
   **outside** the location you will sync.
3. Preserve any data that exists only on the second computer before enabling sync. For the
   same rider, copy missing FIT/JSON pairs into the starting profile's `rides/` folder. Keep
   additional riders' whole profile folders under distinct folder names, and copy missing
   courses with their videos. Do not overwrite different files with the same name: keep
   the backups and choose which version to retain first.
4. Set any exclusions, such as account credentials. Configure the sync tool to connect the
   starting computer's existing data folder to a dedicated remote folder, and let it finish
   uploading.
5. On the second computer, keep the backup and prepare the intended local contents before
   connecting to that **same remote folder**. If there is nothing local to keep, put the old
   data folder aside and create an empty one at its original path. Do not nest a second
   `ORQWA` folder inside it.
6. Wait until the second computer has downloaded all files, then open ORQWA. Select the
   copied rider and check the history, courses and rider settings. Check the devices before
   riding; the trainer beside this computer may be different.

Keep the synced files available locally so rides and prepared courses remain usable offline.

### Nextcloud example

Use the **Nextcloud desktop client** with classic folder synchronization. Its
[sync settings](https://docs.nextcloud.com/server/stable/user_manual/en/desktop/usage.html#configuring-nextcloud-account-settings)
provide **Add Folder Sync Connection**:

1. On the starting computer, open Nextcloud's settings, select your account and choose
   **Add Folder Sync Connection**.
2. Select ORQWA's existing local data folder from the table above. For the remote folder,
   choose a dedicated folder such as `ORQWA-data`. Let the upload finish.
3. On the second computer, add a connection from its local ORQWA data folder to the same
   remote `ORQWA-data` folder. The local paths may differ between operating systems.
4. Use classic sync with full local downloads rather than online-only placeholders. Wait
   until both clients report that synchronization is complete before using incoming data.

The data stays where ORQWA already expects it. You do not need a symbolic link inside the
main Nextcloud folder. Avoid overlapping sync connections; if the chosen remote folder is
already covered by another connection, adjust that setup first. On macOS, use classic folder
sync rather than a File Provider setup that controls its own local location.

## Everyday use

- Leave the sync client running while you ride. After keeping a ride, let the first computer
  finish uploading and the next computer finish downloading before opening that ride there.
  Its FIT and JSON files can arrive at different times.
- Avoid changing the same rider settings, renaming the same ride or editing the same course
  on two computers before synchronization catches up. Files are saved individually; there
  is no automatic merge of competing edits.
- After incoming files finish syncing, switch away from **History** and back to reload its
  list. Incoming rider settings and some other views do not update automatically; restart
  ORQWA if they still show old values, before editing them again.
- Offline riding still works. Reconnect and finish syncing before continuing on another
  computer. Keep both installations on the same version: an older version may discard
  metadata it does not understand, or be unable to open a newer course.
- Deleting a ride, rider or course also deletes its synced files on the other computers.
  Sync is not a backup; keep a separate backup if you want to recover older or deleted data.

### If something is missing or conflicted

Check the sync client's status and errors first. Confirm that the files are downloaded,
that both clients use the same remote folder, and that the correct rider is selected. A ride
belongs under `profiles/<rider>/rides/`; keep its matching JSON beside the FIT.

If the client creates conflict copies, pause syncing and close ORQWA on both computers while
you resolve them. Back up both versions before choosing which to keep. For rides, preserve
the matching FIT/JSON pairs; keep different rides under different base filenames. Do not
delete a conflict copy until you have checked which data it contains. ORQWA does not merge
conflict copies for you. Resume syncing and let it complete before reopening the app.

## What stays on each computer

Keep ORQWA's **cache folder out of the sync connection**. It holds the computer's graphics
options, full-screen choice, update-check preference, phone-remote setup and
[Keep courses ready to ride](https://github.com/ORQWA/ORQWA/wiki/Settings#courses) choice in
`computer.toml`. It also holds the rebuildable `history.sqlite` index, downloaded caches and
kept course worlds. Each computer builds its own index and worlds from the synced data.

| System | Cache folder — leave local |
|---|---|
| macOS | `~/Library/Caches/orqwa` |
| Windows | `%LOCALAPPDATA%\orqwa` |
| Linux | `~/.cache/orqwa`, or `$XDG_CACHE_HOME/orqwa` when `XDG_CACHE_HOME` is set |

## Copy manually instead

Without an automatic sync client, close ORQWA on both computers, back up the destination,
and copy the desired data-folder contents by USB stick or another file-transfer method.
Use the table above to keep profiles, ride pairs and course videos together. Merge missing
files rather than replacing a folder containing other rides. Reopen ORQWA and select the
copied rider. Manual copies do not propagate later changes or deletions.

## Android tablets

ORQWA stores its Android data in the app's private storage. An ordinary Nextcloud or other
folder-sync app cannot access it, and ORQWA currently has no way to choose a shared sync
folder. The desktop setup above therefore does not provide Android synchronization.

You can [export a FIT file from the history](https://github.com/ORQWA/ORQWA/wiki/Ride-history)
on the tablet and transfer it to a computer, then copy it into that computer's rider
`rides/` folder. This transfers the recording, not the full JSON metadata, rider settings or
course library. Updating the APK keeps app data; uninstalling the app removes it.
