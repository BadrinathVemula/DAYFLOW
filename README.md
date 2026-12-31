# DAYFLOW — Android-first personal productivity app
# Live at :https://badrinathvemula.github.io/DAYFLOW/

## Included
- Dashboard with today's tasks, upcoming events, habits and yearly check-in summary.
- To-do manager with due dates, priority, categories, search and filters.
- Monthly calendar with editable events.
- Plans with milestones, progress, archive and target dates.
- Daily habit tracker with check-ins and a 14-day visual history.
- Completed activities timeline.
- 365/366-day yearly tracker.
- IndexedDB local persistence, JSON export and merge-style restore.
- Responsive dark UI, mobile bottom navigation, modal forms and subtle animations.

## Run it on Android
### Easiest route (recommended)
1. Put all files (including the three `icon-*.png` files) in the same folder on a static HTTPS host (for example, a private GitHub Pages deployment or another static host).
2. Open the HTTPS URL in Chrome on Android.
3. Use Chrome menu → **Add to Home screen** / **Install app**.
4. Open DAYFLOW from the home screen. It stores records in that browser profile on that device.

### If generating through Claude
Upload/extract this project or paste `index.html` and `app.js` into Claude and ask it to preserve all functionality. Keep the files in one folder. Do not run the app inside a transient preview if you need reliable long-term storage; install/open it from a stable HTTPS origin.

## Data and backup
- Data is stored in IndexedDB in the browser's site storage.
- Use Settings & backup → Export backup regularly. Store the JSON somewhere safe.
- Restore merges rows by ID; matching IDs are replaced and unrelated local rows are retained.
- Clearing Chrome site data, uninstalling/resetting the browser or factory-resetting the phone can erase local data.
- This app does not send data to a server.

## Validation checklist
1. Add a task with today's date; confirm it appears on Home and Tasks.
2. Complete the task; confirm it moves to Completed and survives a refresh.
3. Add an event on a future date; navigate to that month and edit/delete it.
4. Create a plan with three milestones; check one and confirm progress changes.
5. Add a habit; check it in and confirm the check-in remains after refresh.
6. Toggle a day in the 365-day tracker; confirm yearly percentage changes.
7. Export a JSON backup, clear test data, restore the backup and confirm records return.
8. Test portrait and landscape widths, and verify navigation, forms and buttons are usable.

## Known scope notes
- The daily habit streak is represented by check-in history and visual day marks; the Track page shows current and best streaks.
- The yearly tracker uses a separate daily check-in marker, independent of habits/tasks.
- Notifications, recurring tasks, cloud sync, encryption/password lock and multi-device sync are not included in this first release.

## Changes in 1.1
- Fixed: all Add buttons crashed the form and did nothing.
- Fixed: duplicate or stale Completed entries, UTC completion dates, milestone ticks lost or mixed up on edit, habit history counting deleted habits, malformed backups breaking screens, partial restores.
- Added: archived plan restore, overdue tasks on Home, Android back button, install button, app icons, offline cache updates.
- When you change any file later, bump `CACHE` in `sw.js` so installed phones pick it up (close and reopen the app).
- Export a backup before replacing the files on your host, and keep the same URL so your data stays.
