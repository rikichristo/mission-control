# Mission Control

Riki's personal job board: a Today list, strands for every area (VCASO, Rodin, House, Everyday, New Ideas), jobs with checklists, deadlines, revisions and sign-off, updates with photos, search and a full activity log.

- **Works offline.** The app is cached on each device and every change is saved locally first, then synced when there's a connection.
- **Syncs everywhere.** Data lives in the `mc_docs` table and `mc-files` bucket of the vcaso-performance Supabase project, locked to your login by row-level security. You sign in with a Mission Control username (stored as username@mc.rikichristo.com); the login is created once in the Supabase dashboard (Authentication → Users → Add user, auto-confirm). Last edit wins when the same job is changed on two devices.
- **Install it:** iPhone/iPad: open in Safari, Share → Add to Home Screen. Mac/PC: open in Chrome or Edge and click the install icon in the address bar.

Shipping an update: change the files, bump `VERSION` in `sw.js`, push. Devices pick it up on their next launch.
