# Attendance Register

Free offline attendance app. No server, API key or subscription.

## Build the APK
1. Upload `index.html`, `icon-192.png` and the other files to a **Public** repository.
2. **Add file > Create new file**, name it `.github/workflows/apk.yml`, paste the contents of `apk.yml` and commit.
3. Open **Actions**, wait for the green tick, open the run and download **attendance-apk** under **Artifacts**.
4. Unzip it and install `attendance.apk`.

## How it works
- When opened, the app fills every missed day automatically (Present or weekly rest).
- Change leave, absent or holiday entries by hand in the Calendar.
- An auto "Present" is an assumed entry, not proof of presence.
- Data stays on your device. Take backups.
- Before installing a newer APK: download a backup, uninstall the old app, install, then restore.
