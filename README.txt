PROGRESS OS — QUICK START

WHAT'S INCLUDED
- Responsive dashboard for Android and desktop browsers
- Add, edit, complete and delete tasks
- Categories and priority levels
- Optional due dates and reminder lead times
- Daily completion, pending count, streak and weekly activity
- Browser notifications and local JSON export
- Offline app shell after first successful load
- Tasks stored locally in this browser/device

RUN LOCALLY
1. Extract this ZIP.
2. Open a terminal in the extracted folder.
3. Run: python -m http.server 8000
4. Open http://localhost:8000

INSTALL ON ANDROID
1. Host the extracted folder on an HTTPS static host (for example GitHub Pages).
2. Open the HTTPS URL in Chrome on Android.
3. Use browser menu > Install app / Add to Home screen.
4. Open the installed app and tap Enable notifications.

INSTALL ON DESKTOP
Open the HTTPS URL in Chrome or Edge and use the install icon in the address bar/menu.

IMPORTANT NOTIFICATION LIMITATION
This is a local-first Progressive Web App. Reminders are checked while the app is open.
A normal browser page cannot guarantee exact scheduled notifications after the app/browser
has been fully closed. Reliable closed-app push reminders require a push server or native
Android scheduling integration. Notifications also require browser permission and generally
a secure HTTPS origin (localhost is allowed for development).

DATA
Tasks are saved in localStorage on the current browser profile. They do not sync between
devices. Use Export data to back up your tasks. Clearing browser site data may erase them.
