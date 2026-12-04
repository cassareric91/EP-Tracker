EP Tracker – stand-alone app (version 19)
===================================================

This is the EP Tracker as an app of its own. It works without the internet and
without Claude, keeps its data on each device, and keeps every device up to date through
one data file in your OneDrive:

    OneDrive - Malta Industrial Parks Ltd › EP Tracker SYNC › EP Tracker SYNC data.json

There is no Sync button. Every add, edit or delete is saved to that file straight away,
and the latest data is fetched when the app opens or you come back to it.

1. PUT IT ONLINE (needed for phones and for installing)
   Upload the files in this zip (index.html, sw.js, manifest.webmanifest, the icons and this
   README) to a GitHub repository with Pages turned on, or drag them onto Netlify Drop
   (app.netlify.com/drop). Upload the files themselves, not a folder: index.html must sit at
   the top of the site. The site holds no EP data; the data lives only on your devices and in
   OneDrive.

2. INSTALL
   - Windows or Mac (Chrome or Edge): open the site, then ⋮ › Install app (or the install
     icon in the address bar).
   - Android (Chrome): open the site, then ⋮ › Install app.
   - iPhone or iPad (Safari): open the site, tap Share, then Add to Home Screen.
   You can also just open EP-Tracker.html on a computer, without installing.

3. MOVE YOUR DATA IN (once, on the first device)
   In the online EP Tracker (SYNC) on claude.ai, choose ⋮ › Export all data. In the app,
   choose ⋮ › Import data… and pick that file.

4. TURN ON SYNC (once per device, from ⋮ › Cloud sync)
   Computers (Chrome or Edge, with the OneDrive app signed in):
   - First computer: Create the data point, and pick your OneDrive folder
     (OneDrive - Malta Industrial Parks Ltd). It starts from this computer's data.
   - Other computers: Connect to the data point, and pick the same OneDrive folder.
     Connect makes that computer show the shared data; Merge this computer in keeps both.
   - Tip: in OneDrive, right-click the EP Tracker SYNC folder › Always keep on this device.
   Phones, tablets and other browsers sign in to Microsoft instead. That needs a one-time
   app registration (portal.azure.com › Microsoft Entra ID › App registrations):
   - New registration, name EP Tracker.
   - Redirect URI: Single-page application (SPA), exactly the address of your site, for
     example https://yourname.github.io/ep-tracker-sync/  (the Cloud sync window shows it).
   - API permissions › Microsoft Graph › Delegated: Files.ReadWrite, offline_access, User.Read.
     On a work account IT may have to grant admin consent.
   - Paste the Application (client) ID into ⋮ › Cloud sync › Sign in with Microsoft.
   Microsoft keeps a phone signed in for about a day, so it asks you to sign in again now and then.

5. GOOD TO KNOW
   - After a browser restart, a computer asks once more for the OneDrive folder: the status
     at the bottom left says "Tap anywhere to resume sync". Tap, and choose "Allow on every
     visit" if offered.
   - When synced through the folder, ⋮ › Create backup saves the Excel files straight into
     OneDrive › Desktop › BACKUPS (pick the OneDrive folder itself when you set up sync).
     Otherwise they go to Downloads.
   - ⋮ › Import data… replaces everything, on every connected device. Export first.
   - ⋮ › Erase all data empties only the device you're on. It never touches the OneDrive file.
   - If the same record is changed on two devices at the same moment, the later change wins.
     Each To-Do job counts as its own record.

6. UPDATING
   Replace index.html and sw.js on the site with the new ones. Each device then shows an
   "Update available · Update now" button (and a dot on the ⋮ menu) the next time the app is
   opened or brought back to the screen while online. Tap it: the app saves and syncs, then
   restarts on the new version. You can also choose ⋮ › Check for updates at any time.
