# Syncing between devices

Use a file-sync client such as Nextcloud to keep your rides, courses and rider settings on
multiple computers and Android tablets. ORQWA has no built-in sync service or data-folder picker.

## Find your data folder

Start ORQWA once on each computer. In Finder, use **Go → Go to Folder**; on Windows,
paste the path into File Explorer's address bar.

| System | Data folder |
|---|---|
| macOS | `~/Library/Application Support/ORQWA` |
| Windows | `%APPDATA%\ORQWA` |
| Linux | `~/.local/share/orqwa`, or `$XDG_DATA_HOME/orqwa` if set |
| Android | `Android/media/org.orqwa.bike/ORQWA` in the tablet's internal storage |

This folder contains `profiles/`, `courses/` and `settings.toml`.
If ORQWA still uses an old `Torqa` folder (`torqa` on Linux), use that folder instead.

## Set up sync with Nextcloud

Use the same ORQWA version on both computers.

1. Close ORQWA and back up both data folders somewhere outside the sync location.
2. Choose one computer's data as the starting copy. Preserve anything unique on the other
   computer before connecting it: copy missing rider folders, rides and courses into the
   starting copy without overwriting existing files. Keep ride FIT/JSON pairs and course
   videos together.
3. If you want account credentials to stay local, set the exclusions below on both computers
   **before the first sync**.
4. In Nextcloud's account settings, choose **Add Folder Sync Connection**. Select ORQWA's
   existing data folder and a dedicated remote folder, such as `ORQWA-data`. Let it upload.
5. On the second computer, put its backed-up data folder aside and create an empty folder at
   the original path. Connect it to the **same remote folder**. Do not create a nested
   `ORQWA/ORQWA` folder or overlapping sync connections.
6. Keep all files downloaded locally, then wait for sync to finish. Open ORQWA, select the
   copied rider and check history, courses and devices before riding.

On macOS, use classic folder sync to select the existing data folder. If needed, disable
[File Provider integration](https://docs.nextcloud.com/server/stable/user_manual/en/desktop/macosfileprovider.html#configuration)
in Nextcloud's account settings first.
See [Nextcloud's folder-sync settings](https://docs.nextcloud.com/server/stable/user_manual/en/desktop/usage.html#configuring-nextcloud-account-settings).
Other file-sync clients work if they can synchronize the same folders and keep files local.

## What to sync

Sync the whole data folder, or select these parts if your client supports it:

| Folder or file | Contains |
|---|---|
| `profiles/` | Riders, settings, history, HUD layouts, device assignments and connected accounts |
| `courses/` | Course files and their accompanying videos |
| `workouts/` | Imported workouts |
| `settings.toml` | Shared preferences, including the selected rider and course-library view |

Copy an existing rider's folder rather than creating a rider with the same name on each
computer. To sync only their rides, keep the matching `.fit` and `.json` files together in
`profiles/<rider>/rides/`.

Leave ORQWA's cache folder out of sync. Graphics, full screen, update preferences,
phone-remote setup and prepared worlds stay on each computer.

Map detail used by a course is saved in its `.tqc` file and travels with `courses/`.
You do not need to sync the Geofabrik downloads or download those regions again on another
device to ride the synced courses. On the device with the region downloaded,
[open the course first](https://github.com/ORQWA/ORQWA/wiki/Settings#map-detail) so its file
includes the detail, then let sync finish before riding it elsewhere.

### Keep account credentials local

`profiles/<rider>/accounts.toml` contains plaintext API keys and tokens. Syncing it sends
them to your sync service and the other computers.
To keep credentials local, exclude **`accounts.toml` and `accounts.toml.part`** on every
computer before syncing. In Nextcloud, use **General → Edit Ignored Files** and leave
the deletion checkbox unchecked. Then [connect accounts separately](https://github.com/ORQWA/ORQWA/wiki/Uploading-rides).
Exclusions do not remove copies already synced elsewhere.

## Everyday use

- Background sync can run while you ride. Wait for uploading and downloading to finish
  before using the data on another computer.
- After incoming rides arrive, leave **History** and reopen it. Restart ORQWA to load incoming
  rider settings or if another screen still shows old data.
- Avoid editing the same settings, ride or course on two computers before sync finishes.
  Deletions sync too; keep a separate backup.

## Missing data or conflicts

Check the sync client's status, the selected rider and that both computers use the same
remote folder. Confirm that the files have downloaded, then restart ORQWA if needed.

For conflict copies, pause sync and close ORQWA on both computers. Back up both versions,
choose which to keep, then resume sync. Preserve matching FIT/JSON pairs and keep different
rides under different filenames. ORQWA does not merge conflicting edits.

## Copy manually instead

Close ORQWA on both computers and back up the destination. Copy the data-folder contents by
USB or another transfer method, preserving existing data and the file groups above.
Open ORQWA and select the copied rider. Repeat the transfer for later changes.

## Android tablets

On Android, only sync apps allowed **All files access** reach ORQWA's data folder, such as
Syncthing or FolderSync. Nextcloud's Android app does not keep a folder in two-way sync; to sync
with a Nextcloud server, use FolderSync with your Nextcloud account.

1. Update ORQWA and open it once. It moves your riders, rides and courses into
   `Android/media/org.orqwa.bike/ORQWA`. Then close it from the recent apps.
2. Install the sync app and allow it **All files access** when it asks.
3. Set up sync as on a computer (steps 2–5 above): choose one starting copy; if it is not the
   tablet's, back up what is in the tablet's `ORQWA` folder and empty it. Connect the `ORQWA`
   folder to the **same remote folder** as the computers, syncing both ways.
4. Open ORQWA once the first sync has finished. From Android 16, a synced video course asks for
   **Photos and videos**: tap **Allow videos** and choose **Allow all**.

If there is no `ORQWA` folder after the update, ORQWA could not move its data, usually for lack
of room for a second copy. Free up storage and open ORQWA again.

Before uninstalling ORQWA, stop syncing its folder. Uninstalling deletes the folder, and the
sync app could pass that deletion on to your other devices.
