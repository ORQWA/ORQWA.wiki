# Syncing between devices

Use a file-sync app, such as Nextcloud, to keep rides, courses and rider settings on your
computers and Android tablets. Use the same ORQWA version on each device.

## Find your data folder

Open ORQWA once on each device to create its folder. On macOS, open Finder's **Go → Go to
Folder** and paste the path. On Windows, paste it into File Explorer's address bar.

| Device | Data folder |
|---|---|
| macOS | `~/Library/Application Support/ORQWA` |
| Windows | `%APPDATA%\ORQWA` |
| Linux | `~/.local/share/orqwa` |
| Android | `Android/media/org.orqwa.bike/ORQWA` in internal storage |

If you set a custom `XDG_DATA_HOME` on Linux, use its `orqwa` folder.

## Set up sync with Nextcloud

1. Close ORQWA on both computers. Back up both data folders outside the sync location.
2. Choose one computer as the starting copy. Copy any unique rider folders, rides and courses
   from the other into it, without overwriting existing files. Keep each ride's matching
   `.fit` and `.json` files together, and courses with their videos.
3. Set up the [account exclusions below](https://github.com/ORQWA/ORQWA/wiki/Syncing-between-devices#keep-account-credentials-local)
   now if you want account sign-ins to stay separate.
4. In Nextcloud, choose **Add Folder Sync Connection**. Select the starting computer's ORQWA
   data folder and a dedicated remote folder, such as `ORQWA-data`. Wait for upload to finish.
5. On the second computer, move its backed-up data folder aside and create an empty folder
   at the original path. Sync it with the **same remote folder**.
6. Keep all files downloaded locally. Once sync finishes, open ORQWA, select the copied
   rider and check your history and courses.

Select the ORQWA folder itself: avoid a nested `ORQWA/ORQWA` folder or overlapping syncs.

On macOS, Nextcloud needs classic folder sync to select this location. If necessary, disable
[File Provider integration](https://docs.nextcloud.com/server/stable/user_manual/en/desktop/macosfileprovider.html#configuration)
in Nextcloud first. See its
[folder-sync guide](https://docs.nextcloud.com/server/stable/user_manual/en/desktop/usage.html#configuring-nextcloud-account-settings)
for help. Other sync apps work if they can sync these folders and keep files available offline.

## What to sync

Sync the whole data folder, or choose these parts:

| Folder or file | Contains |
|---|---|
| `profiles/` | Riders, settings, devices, ride history, course continuation points and connected accounts |
| `courses/` | Courses and their videos |
| `worlds/` | Imported world files |
| `licence-keys.json` | Licence keys you entered for paid worlds |
| `workouts/` | Imported workouts |
| `settings.toml` | Shared preferences |

Copy your existing rider; creating another rider with the same name does not share their
history. Graphics, full screen, update preferences, phone-remote setup and saved worlds stay
on each computer. Leave the cache folder out of sync.

After downloading map detail, open the course before syncing so the shared course file
includes it.

### Keep account credentials local

The account files contain sign-in keys. To keep them off your sync service and other devices,
exclude **`accounts.toml` and `accounts.toml.part`** on every computer **before the first sync**.

In Nextcloud, use **General → Edit Ignored Files** and leave the deletion checkbox unchecked.
Then [connect accounts](https://github.com/ORQWA/ORQWA/wiki/Uploading-rides) separately on each
computer. Exclusions do not remove copies already synced elsewhere.

## Everyday use

- Wait for sync to finish before using your data on another device. It can run while you ride.
- Reopen **History** to see newly received rides. Restart ORQWA for incoming rider settings
  or if a screen still shows old data.
- Avoid changing the same settings or course on two devices before sync finishes.
- Deletions sync too. Keep a separate backup.

## Missing data or conflicts

Check the sync app has finished, both devices use the same remote folder, and the correct
rider is selected. Make sure files are downloaded locally, then restart ORQWA.

If the sync app creates conflict copies, pause syncing and close ORQWA on both devices.
Back up both versions, choose the copy to keep, then resume. Keep matching `.fit` and `.json`
ride files together. Conflicting edits need to be resolved manually.

## Copy manually instead

Close ORQWA on both devices and back up the destination. Copy the data-folder contents by
USB or another method, preserving existing files. Open ORQWA and select the copied rider.
Repeat the transfer when you want later changes.

## Android tablets

Use a sync app with **All files access**. To sync with a Nextcloud server, use FolderSync
with your Nextcloud account.

1. Update ORQWA and open it once, then close it from recent apps.
2. Install the sync app and allow **All files access**.
3. Choose your starting copy and back up the tablet's data. If the computer is the starting
   copy, empty the tablet's ORQWA folder only after backing it up.
4. Connect `Android/media/org.orqwa.bike/ORQWA` to the same remote folder as your computers,
   syncing both ways.
5. Wait for the first sync to finish, then open ORQWA.
6. On Android 16 or newer, press **Allow videos** on a synced video course and choose **Allow all**.

If the ORQWA folder is missing after updating, free storage and open ORQWA again.
Before uninstalling, stop syncing: Android deletes ORQWA's data folder, and that deletion
could otherwise reach your other devices.
